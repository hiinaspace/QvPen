# QvPen Technical Architecture

This document provides a technical overview of the QvPen system architecture, focusing on network synchronization and line renderer management - the most novel aspects of this implementation.

## Overview

QvPen is a VRChat world prefab system that allows players to draw synchronized ink strokes in 3D space. The system handles multiple concurrent pens, real-time synchronization across networked clients, and efficient line renderer pooling, all within the constraints of VRChat's Udon networking.

**Current Version:** v3.3.13

## System Architecture

### Component Hierarchy

```
QvPen_Manager (Global)
├── Manages all pens by ID (DataDictionary)
├── Maintains ink registry per pen
└── Handles pen calling (Tab+Q)

QvPen_PenManager (Per Pen Instance)
├── QvPen_Pen (Drawing Logic)
│   ├── TrailRenderer (Active drawing)
│   ├── LineRenderer Prefab (Completed strokes)
│   └── Pointer (Eraser mode)
└── QvPen_LateSync (Synchronization)
    ├── InkPoolSynced (Late-synced strokes)
    └── InkPoolNotSynced (Local-only strokes)

QvPen_EraserManager (Per Eraser Instance)
└── QvPen_Eraser (Erasing Logic)
```

### Key Files

- **QvPen_Manager.cs**: Global singleton managing all pens and ink instances
- **QvPen_PenManager.cs**: Per-pen coordinator with manual sync mode
- **QvPen_Pen.cs**: Core drawing logic (NoVariableSync mode)
- **QvPen_LateSync.cs**: Late-joining player synchronization
- **QvPen_EraserManager.cs**: Eraser coordination with manual sync
- **QvPen_Eraser.cs**: Erasing logic (NoVariableSync mode)

## Network Synchronization Architecture

The synchronization system is the most sophisticated part of QvPen, working around VRChat's networking constraints while maintaining real-time responsiveness.

### Sync Mode Strategy

The system uses a clever combination of Udon sync modes:

- **QvPen_PenManager/EraserManager**: `BehaviourSyncMode.Manual`
  - Provides explicit control over serialization timing
  - Syncs via `[UdonSynced] Vector3[]` arrays
  - Uses `RequestSerialization()` for controlled network sends

- **QvPen_Pen/Eraser**: `BehaviourSyncMode.NoVariableSync`
  - No automatic syncing, delegates to managers
  - Reduces network overhead
  - Allows local state management

### Real-Time Stroke Synchronization

**File:** `QvPen_PenManager.cs:277-363`

#### Data Flow

1. **Local Drawing** (`QvPen_Pen.cs:881-904`)
   ```
   User draws → TrailRenderer accumulates points → OnPickupUseUp triggers FinishDrawing()
   ```

2. **Data Packing** (`QvPen_Pen.cs:906-935`)
   ```
   PackData() creates Vector3[] with:
   [0..N-1]: Position data (reversed from TrailRenderer)
   [N..N+4]: Footer with metadata
   ```

3. **Synchronization** (`QvPen_PenManager.cs:331-356`)
   ```
   _SendData() → syncedData setter → RequestSendPackage() → RequestSerialization()
   ↓
   OnPreSerialization() → Network send
   ↓
   OnDeserialization() (on remote clients) → syncedData setter → _UnpackData()
   ```

4. **Stroke Recreation** (`QvPen_Pen.cs:1061-1120`)
   ```
   CreateInkInstance() instantiates LineRenderer → Sets positions → Creates collider
   ```

#### Sync Buffer Management

**Critical Code:** `QvPen_PenManager.cs:321-362`

```csharp
private bool isInUseSyncBuffer = false;
private void RequestSendPackage()
{
    if (VRCPlayerApi.GetPlayerCount() > 1 && Networking.IsOwner(gameObject) && !isInUseSyncBuffer)
    {
        isInUseSyncBuffer = true;
        RequestSerialization();
    }
}
```

The `isInUseSyncBuffer` flag prevents multiple simultaneous serialization requests, which would cause network spam. This flag is:
- Set to `true` when serialization is requested
- Reset to `false` in `OnPostSerialization()`
- Checked before new serialization requests

**OnPostSerialization Handling** (`QvPen_PenManager.cs:348-356`):
```csharp
public override void OnPostSerialization(SerializationResult result)
{
    isInUseSyncBuffer = false;

    if (result.success)
        pen._UnpackData(_syncedData, QvPen_Pen_Mode.Any);
    else
        pen._EraseAbandonedInk(_syncedData);  // Cleanup failed strokes
}
```

If serialization fails (network error), the stroke is immediately erased to maintain consistency.

### Late-Join Synchronization

**File:** `QvPen_LateSync.cs`

This is one of the most interesting parts of the system. When a player joins late, they need to receive all existing ink strokes.

#### Challenge

VRChat's Udon has strict limits on synced variable sizes. A single `Vector3[]` can only hold ~100 vector3s reliably. With potentially hundreds or thousands of strokes in a world, a different approach is needed.

#### Solution: Batch Streaming

**Process Flow** (`QvPen_LateSync.cs:29-238`):

1. **Trigger** (`OnPlayerJoined` or `OnOwnershipTransferred`)
   ```csharp
   if (VRCPlayerApi.GetPlayerCount() > 1 && Networking.IsOwner(gameObject))
       StartSync();
   ```

2. **Begin Signal** (`QvPen_LateSync.cs:51-57`)
   ```csharp
   syncedData = new Vector3[] { pen.penIdVector, beginSignal };
   ```
   Sends a special signal: `(2.7182818e8f, 1f, 6.2831853e4f)` (e and τ constants!)

3. **Batch Processing** (`QvPen_LateSync.cs:120-238`)
   ```
   OnPostSerialization (after successful send):
   ├── Iterate through InkPoolSynced LineRenderers
   ├── Pack multiple strokes into single Vector3[] (max ~80 positions)
   ├── Include length metadata to separate strokes
   └── Send via RequestSerialization()
   ```

4. **Multi-Stroke Packet Format**:
   ```
   [0]: Pen ID
   [1]: (stroke_count, total_length, 0)
   [2..n]: Length vectors encoding individual stroke sizes
   [n+1..end]: Concatenated stroke data
   ```

5. **End Signal**
   ```csharp
   syncedData = new Vector3[] { pen.penIdVector, endSignal };
   ```
   Sends: `(2.7182818e8f, 0f, 6.2831853e4f)`

6. **Client Reception** (`QvPen_LateSync.cs:245-298`)
   - Receives begin signal → Sets `currentSyncState = Started`
   - Receives data packets → Unpacks and creates strokes
   - Receives end signal → Sets `currentSyncState = Finished`

#### Retry Logic

**Code:** `QvPen_LateSync.cs:117-128`

```csharp
private const int maxRetryCount = 3;
private int retryCount = 0;

public override void OnPostSerialization(SerializationResult result)
{
    if (!result.success)
    {
        if (retryCount++ < maxRetryCount)
            SendCustomEventDelayedSeconds(nameof(_RequestSendPackage), 1.84f);
    }
}
```

Failed packets are retried up to 3 times with a 1.84-second delay (chosen to avoid VRChat rate limiting).

### Data Protocol

#### Footer Structure

**Defined in:** `QvPen_Pen.cs:323-346`

Every synced data packet includes a footer with metadata:

```
Footer Element Index (from end):
[0] DATA_INFO:    (playerID, mode, footerSize)
[1] PEN_ID:       Encoded as Vector3 via Int32ToVector3()
[2] INK_ID:       Unique stroke identifier
[3] OWNER_ID:     Player ID as euler angles (for filtering)
[4] INK_INFO:     (meshLayer, colliderLayer, enabledLateSync)
```

#### Mode Enumeration

**Code:** `QvPen_Pen.cs:1395-1402`

```csharp
public enum QvPen_Pen_Mode
{
    None,
    Any,
    Draw,           // Create new stroke
    Erase,          // Remove specific stroke
    EraseUserInk    // Remove all strokes from player
}
```

#### ID Encoding

**Challenge:** VRChat/Udon doesn't support custom serializable types. IDs must be transmitted as primitive types.

**Solution:** Pack int32 IDs into Vector3 components

**Code:** `QvPen_Pen.cs:1297-1301`

```csharp
public static Vector3 Int32ToVector3(int v)
    => new Vector3((v >> 24) & 0x00ff, (v >> 12) & 0x0fff, v & 0x0fff);

public static int Vector3ToInt32(Vector3 v)
    => ((int)v.x & 0x00ff) << 24 | ((int)v.y & 0x0fff) << 12 | ((int)v.z & 0x0fff);
```

Player IDs are encoded as Euler angles for storage in Transform components:

**Code:** `QvPen_Pen.cs:1306-1320`

```csharp
public static Vector3 GetPlayerIdVector(int playerId)
{
    const int PIDB = 360;
    const float PIDD = PIDB / 90f;
    var x = playerId;
    var y = x / PIDB;
    var z = y / PIDB;
    return new Vector3(x % PIDB, y % PIDB, z % PIDB) / PIDD;
}
```

This allows player IDs to be stored in Transform.localEulerAngles, avoiding extra components.

#### Metadata Storage in Transform

**Code:** `QvPen_Pen.cs:1356-1373`

Each ink stroke GameObject has metadata stored in its second child's transform:
- `localPosition`: Pen ID
- `localScale`: Ink ID
- `localEulerAngles`: Owner Player ID

This clever trick avoids needing custom components and keeps metadata with the stroke GameObject.

## Line Renderer Management

### Ink Lifecycle

1. **Drawing Phase** (`QvPen_Pen.cs:881-884`)
   - TrailRenderer follows pen tip
   - Accumulates positions in real-time
   - Provides immediate visual feedback

2. **Finalization** (`QvPen_Pen.cs:886-904`)
   - Extract positions from TrailRenderer
   - Reverse array (TrailRenderer outputs newest-first)
   - Generate unique ink ID from PenManager
   - Pack data with footer metadata
   - Send to network

3. **Instantiation** (`QvPen_Pen.cs:1061-1120`)
   - Instantiate LineRenderer prefab
   - Apply position data
   - Set layers (mesh and collider separately)
   - Create baked mesh collider for erasing
   - Parent to appropriate pool (Synced/NotSynced)

4. **Collider Creation** (`QvPen_Pen.cs:1122-1139`)
   ```csharp
   var tmpWidthMultiplier = lineRenderer.widthMultiplier;
   lineRenderer.widthMultiplier = inkWidth;
   lineRenderer.BakeMesh(mesh);
   lineRenderer.widthMultiplier = tmpWidthMultiplier;
   ```
   LineRenderer's `BakeMesh()` creates a volumetric mesh that matches the visual width, enabling precise collision detection for erasing.

### Pooling Strategy

**Two-Pool System** (`QvPen_Pen.cs:37-39`):

- **InkPoolSynced**: Strokes that participate in late-sync
  - Sent to late-joining players
  - Permanent until manually cleared

- **InkPoolNotSynced**: Local-only strokes
  - Not transmitted to late joiners
  - Can be used for non-persistent drawings
  - Controlled by `enabledLateSync` setting

All pools are parented under a single root (`QvPen_Objects`) shared across all pen instances for organization.

### Ink Registry

**Code:** `QvPen_Manager.cs:19-28`

```csharp
private readonly DataDictionary penDict = new DataDictionary();
private readonly DataDictionary inkDictMap = new DataDictionary();

public void Register(int penId, QvPen_Pen pen)
{
    penDict[penId] = pen;
    inkDictMap[penId] = new DataDictionary();
}
```

The global manager maintains:
- `penDict`: Map of pen ID → Pen instance
- `inkDictMap`: Map of pen ID → Dictionary of ink ID → GameObject

This enables:
- Fast ink lookup for erasing
- Duplicate stroke prevention
- Cross-pen operations (clear all, erase by player)

### Memory Management

**Ink Removal** (`QvPen_Manager.cs:131-155`):

```csharp
public bool RemoveInk(int penId, int inkId)
{
    // ... validation ...

    Destroy(ink.GetComponentInChildren<MeshCollider>(true).sharedMesh);
    Destroy(ink);

    inkDict.Remove(inkId);
}
```

**Important:** The baked mesh is explicitly destroyed before the GameObject to prevent memory leaks. Unity doesn't automatically clean up dynamically generated meshes.

## Drawing Modes

### Pen Mode

**States:** `QvPen_Pen_State` (`QvPen_Pen.cs:1387-1393`)
- `PenIdle`: Not drawing, pen tip visible
- `PenUsing`: Actively drawing

**Interaction:**
- Press Use: Start drawing
- Release Use: Finish stroke and sync
- Double-click: Switch to eraser mode (if enabled)
- Desktop Tab Mode: Screen-space drawing

### Eraser Mode

**States:**
- `EraserIdle`: Eraser mode active, not erasing
- `EraserUsing`: Actively erasing strokes

**Collision Detection** (`QvPen_Pen.cs:524-558` and `QvPen_Eraser.cs:214-248`):

```csharp
var count = Physics.OverlapSphereNonAlloc(pointer.position, pointerRadius,
    results4, inkColliderLayerMask, QueryTriggerInteraction.Ignore);
```

Uses `OverlapSphereNonAlloc` in `PostLateUpdate()` to:
- Avoid per-frame allocations
- Check against ink collider layer
- Send erase commands for hit strokes

### Undo System

**Code:** `QvPen_Pen.cs:1029-1057`

```csharp
private readonly DataList localInkHistory = new DataList();

private void AddLocalInkHistory(int inkId)
{
    if (localInkHistory.Count > 1024)
        localInkHistory.RemoveAt(0);
    localInkHistory.Add(inkId);
}
```

Maintains a local history (max 1024 strokes) of drawn inks. Undo removes the most recent stroke that still exists.

## Performance Optimizations

### 1. Lazy Initialization

Most cached components use lazy initialization patterns:
```csharp
private VRCPickup _pickup;
private VRCPickup pickup => _pickup ? _pickup : (_pickup = (VRCPickup)GetComponent(typeof(VRCPickup)));
```

### 2. Non-Allocating Physics

```csharp
private readonly Collider[] results4 = new Collider[4];
// ... later ...
Physics.OverlapSphereNonAlloc(position, radius, results4, ...);
```

Uses pre-allocated arrays to avoid GC pressure.

### 3. Batch Sync for Late Joiners

Instead of syncing each stroke individually, QvPen_LateSync batches multiple strokes per network packet (up to ~80 positions), dramatically reducing network round-trips.

### 4. Conditional Sync Buffer

The `isInUseSyncBuffer` flag prevents redundant `RequestSerialization()` calls while a serialization is pending.

### 5. Platform-Specific Rendering

**Code:** `QvPen_Pen.cs:266-307`

```csharp
#if UNITY_STANDALONE
    var material = penManager.pcInkMaterial;
    // ... rounded trail shader handling ...
#else
    var material = penManager.questInkMaterial;
    // ... simpler rendering ...
#endif
```

PC uses optional rounded trail shaders for higher quality, Quest uses simpler rendering.

### 6. Two-Layer Collider System

**Code:** `QvPen_PenManager.cs:28-32`

```csharp
// Layer 0 : Default
// Layer 9 : Player
public int inkMeshLayer = 0;
public int inkColliderLayer = 9;
```

Separates visual mesh layer from collision layer:
- Visual on Layer 0 (Default): Rendered normally
- Collider on Layer 9 (Player): Only checked by eraser pointer
- Reduces collision check overhead

## Surface Tracing Mode

**Code:** `QvPen_Pen.cs:560-607`

Optional mode that snaps the pen tip to nearby surfaces:

1. **Trigger Detection** (`OnTriggerEnter`):
   - Filters by layer mask
   - Checks distance < 0.05 units
   - Validates collider is convex or not a MeshCollider

2. **Position Tracking** (`LateUpdate`):
   ```csharp
   var closestPoint = surftraceTarget.ClosestPoint(inkPositionPosition);
   inkPositionChild.position = Vector3.MoveTowards(closestPoint, inkPositionPosition, inkWidth / 1.999f);
   ```
   Offsets slightly from surface to prevent z-fighting

3. **Exit Condition**:
   - Distance > 1.0 units from surface

## Desktop Screen Mode

**Code:** `QvPen_Pen.cs:370-451`

Desktop users (non-VR) can enter a special screen-space drawing mode:

- **Activation:** Hold Tab key
- **Drawing:** Mouse movement controls pen position in screen space
- **Sensitivity:** Arrow keys adjust sensitivity
- **Clear:** Tab + Delete clears all strokes
- **Respawn:** Tab + Home respawns pen

Screen space is calculated relative to head position:
```csharp
center = headRot * Vector3.forward * Vector3.Dot(headRot * Vector3.forward, transform.position - headPos);
scalar = ratio * Vector3.Dot(headRot * Vector3.forward, center);
center += headPos;
```

This creates a virtual drawing plane in front of the player's view.

## Pen Calling System

**Code:** `QvPen_Manager.cs:31-111`

Desktop feature to summon a pen in front of the player:

- **Hotkey:** Tab + Q
- **Logic:**
  1. Check if both hands are free
  2. Attempt to call last used pen if available
  3. Otherwise, randomly select an unused pen
  4. Take ownership and teleport to head position + 0.5m forward

## Key Implementation Details

### Network Settled Check

**Code:** `QvPen_PenManager.cs:293-295`

```csharp
private bool _isNetworkSettled = false;
private bool isNetworkSettled
    => _isNetworkSettled || (_isNetworkSettled = Networking.IsNetworkSettled);
```

Prevents syncing before VRChat networking is fully initialized (during world load).

### Ownership Patterns

- **Drawing:** Owner of pen GameObject performs all drawing operations
- **Late Sync:** Owner of QvPen_LateSync GameObject streams existing strokes
- **Ownership Transfer:** Triggers delayed sync to avoid spamming new owner

### Execution Order

Carefully controlled via `[DefaultExecutionOrder]`:
- QvPen_Pen: 10
- QvPen_Eraser: 11
- QvPen_PenManager: 20
- QvPen_EraserManager: 20

Ensures pens are initialized before managers try to interact with them.

## Limitations and Constraints

1. **Stroke Limit:** No hard limit, but performance degrades with thousands of strokes
2. **Packet Size:** Individual strokes limited to ~100 positions due to Vector3[] sync limits
3. **Late Sync Duration:** Large drawings can take 30+ seconds to fully sync to late joiners
4. **Network Rate Limiting:** VRChat limits serialization frequency (hence the 1.84s retry delay)
5. **Undo Depth:** Limited to last 1024 local strokes

## Summary

QvPen demonstrates sophisticated workarounds for VRChat's Udon networking constraints:

- **Manual sync mode** for explicit control over serialization timing
- **Batch streaming** for late-join synchronization
- **Vector3 encoding** for metadata transmission
- **Transform-based storage** for associating data with GameObjects
- **Two-pool architecture** for selective late-sync participation
- **Collider baking** for precise erase detection

The system achieves real-time drawing synchronization while maintaining consistency across all clients, handling late joiners, and efficiently managing potentially hundreds of ink strokes.
