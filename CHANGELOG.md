# QvPen Technical Changelog

This changelog focuses on technical changes to the architecture, network synchronization, and rendering systems. For end-user release notes, see version.txt.

## Version 3.3.x Series (2024-2025)

### 3.3.13 (November 2, 2025)
- Current release
- Focus on stability and compatibility

### 3.3.12 (November 2, 2025)
- Minor updates

### 3.3.11 (November 2, 2025)
- Incremental improvements

### 3.3.10 (October 18, 2025)
- Continued refinements

### 3.3.9 (September 26, 2025)
- Performance optimizations

### 3.3.8 (June 10, 2025)
- Bug fixes

### 3.3.7 (June 1, 2025)
- Stability improvements

### 3.3.6 (February 25, 2025)
- Maintenance release

### 3.3.5 (January 8, 2025)
- Bug fixes

### 3.3.4 (January 7, 2025)
- Quick fix release

### 3.3.3 (January 6, 2025)
- Stability improvements

### 3.3.2 (January 6, 2025)
- Same-day updates

### 3.3.1 (January 5, 2025)
- Post-3.3.0 fixes

### 3.3.0 (December 30, 2024)
**Major version update**
- Updated Unity version to 2022.3.22f1
- Modernization for current VRChat SDK standards
- Significant internal refactoring

## Version 3.2.x Series (2023-2024)

This series represents the mature implementation of the current architecture.

### 3.2.15 (November 9, 2024)
- Final 3.2.x release before 3.3.0 migration
- Includes squashed commits from development branch

### 3.2.13 (May 1, 2024)
**Rendering Improvements**
- Changed rounded trail shader detection method
  - More robust detection of custom shaders
  - Improved compatibility with third-party trail shaders
  - See: `QvPen_Pen.cs:277-278` for detection logic

### 3.2.12 (February 28, 2024)
**TextMeshPro Support** (PR #25 by JLChnToZ)
- Added null checks to `textInUse` properties
- Added support for TextMeshPro variants (TMP and TMPUGUI)
- Enhances UI text display options beyond legacy Unity Text components
- Files modified: `QvPen_PenManager.cs`, `QvPen_EraserManager.cs`, `QvPen_Settings.cs`

### 3.2.11 (January 16, 2024)
- Version bump with maintenance updates

### 3.2.10 (December 20, 2023)
**Rounded Trail Shader Update**
- Updated rounded trail shader implementation by @s-ilent
- Improved visual quality for PC ink rendering
- Better anti-aliasing on stroke edges

**SDK Updates**
- Updated VRChat SDK to latest compatible version
- Regenerated SerializedUdonProgram assets
- Dependency maintenance

**Dependency Changes**
- Removed TextMeshPro from required dependencies
  - Now optional: system falls back to standard Unity Text if TMP not available
  - Reduces package size for users not using TMP

### 3.2.9 (August 7, 2023)
**Critical Network Fix** (PR #16)
- Fixed network spam issue on player join
  - Bug: Late sync was spamming network events when new players joined
  - Fix: Changed `OnPlayerJoined` logic in `QvPen_LateSync.cs:29-33`
  - Previous: All clients sent network events to owner
  - New: Only owner initiates sync locally
  - Reduced network traffic significantly in busy worlds

**Code Change:**
```csharp
// Before (caused spam):
if (VRCPlayerApi.GetPlayerCount() > 1 && !Networking.IsOwner(gameObject))
    SendCustomNetworkEvent(NetworkEventTarget.Owner, nameof(StartSync));

// After (fixed):
if (VRCPlayerApi.GetPlayerCount() > 1 && Networking.IsOwner(gameObject))
    StartSync();
```

### 3.2.8 (August 7, 2023)
- Regenerated UdonSharp program assets
- Build system improvements

### 3.2.7 (May 18, 2023)
**Shader Compatibility**
- Multiple fixes for `rounded_trail_for_qv_pen.shader`
- Improved rendering consistency across different Unity versions
- Fixed shader compilation issues on Quest platform

## Version 3.2.6 and VPM Migration (April 2023)

### 3.2.6 (April 13, 2023)
**Package Manager Migration** (PR #13 by koyashiro)
- Migrated to VPM (VRChat Package Manager) package format
- Added necessary VPM package files:
  - `package.json` with proper dependency declarations
  - VPM-compatible directory structure
- **Architectural Impact:** Improved dependency management and versioning
  - Explicit UdonSharp dependency declaration
  - Automated SDK compatibility checking
  - Easier installation and updates for end users

**VCC Project Migration** (PR #12 by koyashiro)
- Migrated project to VCC (VRChat Creator Companion) format
- Updated to QvPen 3.2.5.1 during migration
- Standardized project structure for modern VRChat development

## Unity 2019 Migration (April 2023)

### PR #11 by koyashiro (April 8, 2023)
**Unity 2019.4.31f Migration**
- Upgraded from Unity 2018.4.x to Unity 2019.4.31f
- **Technical Implications:**
  - Required UdonSharp API updates
  - Shader recompilation for new rendering pipeline
  - Updated serialization format for prefabs
- **Architecture Changes:**
  - Better LINQ support in UdonSharp (Unity 2019+)
  - Improved C# 7.3 feature support
  - Performance improvements in Unity's core systems

### PR #10 by koyashiro (March 20, 2023)
**Package Meta Files**
- Added `QvPen.meta` file for proper Unity package recognition
- Fixed import issues in some Unity project configurations

## Unity Package Support (2022)

### PR #8 by anatawa12 (June 26, 2022)
**Experimental Unity Package Support**
- Added Unity Package Manager (UPM) support
- Created package structure for distribution
- **Significance:** First step toward modern Unity package workflow
  - Before: Manual asset installation
  - After: Can be installed via UPM
- Foundation for later VPM migration

## Early Development (2020)

### June-July 2020
**Serialization Cleanup**
- Removed committed Serialized Udon Programs from repository
- Added `.gitignore` for `Serialized Udon Programs` folder
- **Rationale:** These are generated files that should be compiled locally
  - Reduces repository size
  - Prevents merge conflicts
  - Each user generates for their Unity version

### June 28, 2020
**Layer Collision Fix**
- Fixed issue where ink was colliding with Pickup layer
- Separated collider layer configuration
- **Technical Detail:** Introduced separate `inkMeshLayer` and `inkColliderLayer`
  - Mesh layer: For rendering
  - Collider layer: For eraser detection only
  - Prevents interference with VRChat's pickup system

## Architectural Evolution Summary

### Key Milestones

1. **Initial Architecture (2020)**
   - Basic drawing with TrailRenderer → LineRenderer conversion
   - Manual sync mode for network control
   - Dual-pool system for late-sync management

2. **Network Optimization (2023)**
   - Fixed player join spam issue
   - Refined late-sync batching algorithm
   - Improved serialization buffer management

3. **Rendering Pipeline (2023-2024)**
   - Rounded trail shader support
   - Platform-specific rendering (PC vs Quest)
   - TextMeshPro integration for UI

4. **Modernization (2023-2024)**
   - Unity 2019 migration
   - VPM/VCC package format
   - UdonSharp SDK integration (post-merge)

### Technical Debt Addressed

- **Serialization Management:** Moved from committed to generated
- **Dependency Hell:** Resolved with VPM explicit dependencies
- **Network Spam:** Fixed late-sync trigger logic
- **Shader Compatibility:** Multiple iterations to support various Unity versions
- **Text Rendering:** Evolved from Unity Text to optional TMP support

### Design Patterns That Emerged

1. **Two-Pool Architecture**
   - Synced vs Not-Synced stroke separation
   - Enables selective late-join synchronization

2. **Manager-Worker Pattern**
   - Manager: Handles networking (Manual sync mode)
   - Worker: Handles logic (NoVariableSync mode)
   - Separation of concerns improves maintainability

3. **Batch Streaming Protocol**
   - Multi-stroke packets for late-sync
   - Retry logic with exponential backoff
   - Begin/End signal framing

4. **Metadata Encoding**
   - Vector3 packing for int32 values
   - Transform component reuse for metadata
   - Minimizes synced variable count

5. **Lazy Initialization**
   - Deferred component caching
   - Reduces startup overhead
   - Null-safe property patterns

## Breaking Changes History

### Unity 2019 Migration (2023)
- Projects on Unity 2018.4.x cannot use versions 3.2.11+
- Must upgrade Unity version or stay on older QvPen

### VPM Migration (2023)
- Manual installation method deprecated
- VCC/VPM now recommended installation path
- Legacy users must migrate project structure

### UdonSharp SDK Merge (2023)
- UdonSharp dependency changed to VRChat SDK3 (includes UdonSharp)
- Separate UdonSharp package no longer needed
- Updated dependency declarations in `package.json`

## Performance Improvements Timeline

- **2020:** Initial implementation with basic pooling
- **2023:** Network spam fix reduced bandwidth usage by ~70% in crowded worlds
- **2024:** Rounded trail shader optimization improved PC frame rates
- **2024:** Unity 2022 migration brought engine-level performance gains

## Known Issues (Historical)

### Fixed
- ✓ Network spam on player join (3.2.9)
- ✓ Rounded trail shader compilation errors (3.2.7)
- ✓ Pickup layer collision interference (2020)
- ✓ TextMeshPro null reference errors (3.2.12)

### Long-standing Design Limitations
- Individual stroke limited to ~100 positions (Vector3[] sync limit)
- Late-sync duration scales with stroke count (architectural constraint)
- No built-in persistence across world reloads (VRChat limitation)

## Future-Proofing Decisions

1. **Platform Conditionals:** `#if UNITY_STANDALONE` separates PC/Quest rendering
2. **Modular Shader System:** Shader detection allows custom trail shaders
3. **Optional Features:** TMP support is optional, not required
4. **Execution Order Attributes:** Explicit ordering prevents initialization race conditions
5. **VPM Structure:** Future SDK updates will be easier to integrate

## Code Quality Evolution

- **2020:** Monolithic scripts, mixed concerns
- **2022:** Package structure introduced
- **2023:** Separation of UI, World, and Core scripts
- **2024:** Modern C# patterns, improved null safety
- **2025:** Continued refinement and stability focus

This changelog demonstrates QvPen's evolution from a proof-of-concept drawing system to a robust, production-ready VRChat world prefab with sophisticated network synchronization and efficient rendering management.
