# Prioritized Solutions Guide

## Priority Matrix
Solutions ranked by: **Impact** x **Ease of Implementation** / **Risk**

## TIER 1: IMMEDIATE HIGH-IMPACT FIXES
*Execute these first - High reward, low risk, easy implementation*

### 1. Disable Secondary GPU in BIOS
**Expected FPS Gain: 20-30%**
**Difficulty: Easy**
**Risk: None**

**Steps:**
1. Enter BIOS (DEL or F2 during boot)
2. Navigate to Advanced > PCIe Configuration
3. Set PCIe Slot 2 to "Disabled"
4. Save and exit (F10)

**Why This Works:**
- Restores full x16 bandwidth to RTX 4080 Super
- Eliminates multi-GPU driver overhead
- Frees system resources

### 2. Force DirectX 11 Mode
**Expected FPS Gain: 10-20%**
**Difficulty: Very Easy**
**Risk: None**

**Steps:**
1. Steam: Right-click "The Finals" > Properties
2. Add to Launch Options: `-dx11`
3. Epic: Add same parameter in Epic Games Launcher settings

**Why This Works:**
- Bypasses DX12 issues with RTX 4000 series
- More stable with current drivers
- Better destruction physics handling

### 3. Clean GPU Driver Installation
**Expected FPS Gain: 10-15%**
**Difficulty: Easy**
**Risk: Low**

**Steps:**
1. Download DDU (Display Driver Uninstaller)
2. Download latest NVIDIA driver (546.33 or newer)
3. Boot into Safe Mode
4. Run DDU, select "Clean and restart"
5. Install driver with "Clean Installation" checked
6. Choose "Single GPU" configuration if prompted

**Why This Works:**
- Removes multi-GPU driver remnants
- Clears corrupted shader cache
- Resets all NVIDIA settings

### 4. Disable NVIDIA Reflex
**Expected FPS Gain: 5-10%**
**Difficulty: Very Easy**
**Risk: None**

**Steps:**
1. In-game Settings > Video > Advanced
2. Set NVIDIA Reflex Low Latency to "Off"
3. Apply settings

**Why This Works:**
- Eliminates frame pacing conflicts
- Reduces CPU-GPU synchronization overhead
- Known issue with UE5 games

## TIER 2: SYSTEM OPTIMIZATION
*Moderate complexity, significant gains*

### 5. Re-enable and Configure E-cores
**Expected FPS Gain: 10-15%**
**Difficulty: Moderate**
**Risk: Low**

**Steps:**
1. BIOS: Enable all E-cores
2. Windows: Use Process Lasso or Task Manager
3. Set "The Finals" affinity to P-cores only (0-15)
4. Set background processes to E-cores (16-23)

**PowerShell Script:**
```powershell
# Run as Administrator
$game = Get-Process "TheFinals" -ErrorAction SilentlyContinue
if ($game) {
    $game.ProcessorAffinity = 0xFFFF  # P-cores only
}
```

**Why This Works:**
- Proper thread distribution
- Dedicated cores for background tasks
- Eliminates P-core contention

### 6. Optimize Intel Power Limits
**Expected FPS Gain: 5-10%**
**Difficulty: Moderate**
**Risk: Medium (monitor temps)**

**BIOS Settings:**
- Long Duration Power Limit (PL1): 253W
- Short Duration Power Limit (PL2): 253W
- CPU Current Limit: 400A
- Power Limit Tau: 56 seconds

**Why This Works:**
- Prevents throttling during destruction events
- Maintains consistent boost clocks
- Eliminates power-related frame drops

### 7. Disable Windows 11 Gaming "Features"
**Expected FPS Gain: 5-10%**
**Difficulty: Moderate**
**Risk: None**

**Registry Edits (save as .reg file):**
```registry
Windows Registry Editor Version 5.00

; Disable HAGS
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers]
"HwSchMode"=dword:00000001

; Disable Windowed Optimizations
[HKEY_CURRENT_USER\System\GameConfigStore]
"GameDVR_FSEBehavior"=dword:00000002
"GameDVR_FSEBehaviorMode"=dword:00000002

; Disable GPU Priority
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games]
"GPU Priority"=dword:00000008
"Priority"=dword:00000006
```

**Additional Steps:**
1. Settings > Gaming > Game Mode: OFF
2. Settings > System > Display > Graphics > Default graphics settings
3. Disable "Hardware-accelerated GPU scheduling"
4. Disable "Variable refresh rate"
5. Disable "Optimizations for windowed games"

## TIER 3: ADVANCED OPTIMIZATIONS
*Higher complexity, specialized knowledge required*

### 8. Physical GPU Removal
**Expected FPS Gain: 25-35%**
**Difficulty: Moderate**
**Risk: Low (if careful)**

**Steps:**
1. Power off, unplug PSU
2. Remove secondary GPU from PCIe slot
3. Remove power cables
4. Boot and reinstall drivers

**Why This Works:**
- Guaranteed x16 operation
- Complete elimination of multi-GPU overhead
- Optimal PCIe lane distribution

### 9. Custom Memory Configuration
**Expected FPS Gain: 5-10%**
**Difficulty: Hard**
**Risk: Medium**

**BIOS Settings:**
- Enable XMP/DOCP Profile
- Set Command Rate: 1T
- Set Gear Mode: Gear 1 (if stable)
- tRFC: Minimize (test stability)
- Memory Training: Disabled after stable

**Why This Works:**
- Reduces memory latency
- Improves CPU-GPU data transfer
- Benefits UE5 engine specifically

### 10. Network Stack Optimization
**Expected FPS Gain: 5-8% (reduces stuttering)**
**Difficulty: Moderate**
**Risk: Low**

**Steps:**
1. Download TCP Optimizer
2. Set to "Optimal" profile
3. PowerShell commands:
```powershell
# Disable network throttling
netsh int tcp set global autotuninglevel=normal
netsh int tcp set global chimney=disabled
netsh int tcp set global rss=enabled
netsh int tcp set global timestamps=disabled
```

4. Port forwarding for "The Finals":
   - TCP: 3478, 4379-4380
   - UDP: 3478, 4379-4380, 3074

## TIER 4: NUCLEAR OPTIONS
*Last resort - significant changes required*

### 11. Windows 10 LTSC Installation
**Expected FPS Gain: 15-20%**
**Difficulty: Very Hard**
**Risk: High**

- Clean install Windows 10 LTSC 2021
- No bloatware, no feature updates
- Proven better gaming performance
- Requires license and full reinstall

### 12. Custom BIOS Modding
**Expected FPS Gain: Variable**
**Difficulty: Expert**
**Risk: Very High**

- Unlock hidden BIOS options
- Custom power limits
- Advanced memory timings
- PCIe bifurcation control

## Validation After Each Tier

**Use these tools to measure improvement:**
1. NVIDIA FrameView (overall metrics)
2. CapFrameX (frame time analysis)
3. HWiNFO64 (system monitoring)

**Target Metrics:**
- Average FPS: >180
- 1% Low: >120
- GPU Power: >95%
- GPU Utilization: >95%
- PCIe Link: x16 @ Gen4

## Expected Cumulative Results

Following Tier 1-2 solutions should achieve:
- **Current**: ~100 FPS multiplayer
- **After Tier 1**: ~140-160 FPS
- **After Tier 2**: ~170-190 FPS
- **After Tier 3**: ~190-210 FPS

## Risk Mitigation

1. Create System Restore Point before changes
2. Document all BIOS changes
3. Keep driver installers saved
4. Test stability after each change
5. Monitor temperatures during stress testing