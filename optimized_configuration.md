# Optimized Configuration Guide for RTX 4080 Super + i7-14700K

## Complete BIOS Configuration

### CPU Configuration
```
Advanced > CPU Configuration
├── Intel Hyper-Threading: Enabled
├── Active P-Cores: All
├── Active E-Cores: All (Re-enabled for proper scheduling)
├── Intel Speed Shift: Enabled
├── Intel SpeedStep: Enabled
├── C-States: Disabled (for gaming stability)
├── Intel Turbo Boost Max 3.0: Enabled
└── TVB Voltage Optimization: Disabled
```

### Power Management
```
Advanced > CPU Power Management
├── CPU Load-line Calibration: Level 5 (Medium)
├── Long Duration Power Limit (PL1): 253W
├── Short Duration Power Limit (PL2): 253W
├── Power Limit Tau: 56 seconds
├── CPU Current Limit: 400A
├── VRM Switching Frequency: 500 kHz
└── CPU Power Phase Control: Extreme
```

### Memory Configuration
```
Advanced > Memory Configuration
├── XMP Profile: Profile 1 (or highest stable)
├── Memory Frequency: DDR5-6000 (optimal for Intel)
├── Command Rate: 1T (if stable, else 2T)
├── Gear Mode: Gear 2 (for DDR5-6000+)
└── Memory Training: Auto (Disabled after stable)
```

### PCIe Configuration
```
Advanced > PCIe/PCI Configuration
├── PCIe Slot 1 (GPU): Gen4 x16
├── PCIe Slot 2: Disabled (CRITICAL for your setup)
├── Above 4G Decoding: Enabled
├── Resizable BAR: Enabled
├── PCIe Speed: Gen4 (not Auto)
└── PCIe ASPM: Disabled
```

### Thermal Configuration
```
Advanced > Thermal
├── CPU Fan Profile: Performance
├── System Fan Profile: Performance
├── CPU Temperature Alert: 90°C
└── Thermal Throttling: 100°C
```

## NVIDIA Control Panel Settings

### Global Settings
```
Manage 3D Settings > Global Settings:
├── Anisotropic filtering: Application-controlled
├── Antialiasing - FXAA: Off
├── Antialiasing - Mode: Application-controlled
├── Background Application Max Frame Rate: Off
├── CUDA - GPUs: RTX 4080 Super only
├── DSR - Factors: Off
├── Low Latency Mode: On (not Ultra)
├── Max Frame Rate: Off
├── Multi-Frame Sampled AA: Off
├── OpenGL rendering GPU: RTX 4080 Super
├── Power management mode: Prefer maximum performance
├── Preferred refresh rate: Highest available
├── Shader Cache Size: Unlimited
├── Texture filtering - Quality: High performance
├── Threaded optimization: On
├── Triple buffering: Off
├── Vertical sync: Off
└── Virtual Reality pre-rendered frames: 1
```

### Program Settings for "The Finals"
```
Program Settings > The Finals:
├── Anisotropic filtering: 8x
├── Antialiasing - Mode: Off
├── CUDA - GPUs: RTX 4080 Super
├── Low Latency Mode: Off (counterintuitively better)
├── Max Frame Rate: Off
├── Monitor Technology: G-SYNC (if applicable)
├── Multi-Frame Sampled AA: Off
├── Power management: Prefer maximum performance
├── Preferred refresh rate: Application-controlled
├── Texture filtering - Negative LOD bias: Allow
├── Texture filtering - Quality: Performance
├── Threaded optimization: On
├── Triple buffering: Off
└── Vertical sync: Fast (if tearing occurs, else Off)
```

## Windows 11 Optimization Settings

### Registry Optimizations
Save as `optimize_gaming.reg`:
```registry
Windows Registry Editor Version 5.00

; Disable Hardware-Accelerated GPU Scheduling
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers]
"HwSchMode"=dword:00000001

; Disable Variable Refresh Rate
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers]
"DisableVRR"=dword:00000001

; Gaming Performance
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile]
"NetworkThrottlingIndex"=dword:ffffffff
"SystemResponsiveness"=dword:00000000
"AlwaysOn"=dword:00000001

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games]
"GPU Priority"=dword:00000008
"Priority"=dword:00000006
"Scheduling Category"="High"
"SFIO Priority"="High"
"Background Only"="False"
"Affinity"=dword:00000000

; Disable FSO and Game Bar
[HKEY_CURRENT_USER\System\GameConfigStore]
"GameDVR_Enabled"=dword:00000000
"GameDVR_FSEBehavior"=dword:00000002
"GameDVR_FSEBehaviorMode"=dword:00000002

; Disable Nagle's Algorithm
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces]
"TcpAckFrequency"=dword:00000001
"TCPNoDelay"=dword:00000001

; Priority Control
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\PriorityControl]
"Win32PrioritySeparation"=dword:00000026

; Disable Windows Defender Real-time for specific folder
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Defender\Exclusions\Paths]
"C:\\Program Files\\Steam\\steamapps\\common\\THE FINALS"=dword:00000000
```

### Power Plan Settings
```powershell
# Create Ultimate Performance power plan
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61

# Set as active
powercfg /setactive e9a42b02-d5df-448d-aa00-03f14749eb61

# Configure processor settings
powercfg -setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMIN 100
powercfg -setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX 100
powercfg -setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PERFEPP 0

# Disable USB selective suspend
powercfg -setacvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0

# Apply changes
powercfg -setactive SCHEME_CURRENT
```

### Process Priority Configuration
Save as `gaming_priority.bat`:
```batch
@echo off
:: Run as Administrator

:: Set game to High priority
wmic process where name="TheFinals-Win64-Shipping.exe" CALL setpriority "high priority"

:: Set potential interfering processes to low
wmic process where name="SearchIndexer.exe" CALL setpriority "idle"
wmic process where name="MsMpEng.exe" CALL setpriority "below normal"
wmic process where name="SgrmBroker.exe" CALL setpriority "idle"

:: Set CPU affinity for the game (P-cores only, 0-15)
PowerShell -Command "$p = Get-Process 'TheFinals*' -ErrorAction SilentlyContinue; if($p) {$p.ProcessorAffinity=0xFFFF}"
```

### Network Optimization
```batch
:: Optimize network for gaming
netsh int tcp set global autotuninglevel=normal
netsh int tcp set global chimney=disabled
netsh int tcp set global rss=enabled
netsh int tcp set global timestamps=disabled
netsh int tcp set global initialRto=2000
netsh int tcp set global nonsackttresiliency=disabled
netsh int tcp set supplemental template=custom icw=10
netsh int tcp set global ecncapability=disabled

:: Disable network throttling
netsh int tcp set global netdma=enabled
netsh interface tcp set heuristics disabled

:: QoS packet scheduler
netsh int tcp set global packetcoalescingfilter=disabled
```

## In-Game Settings for "The Finals"

### Video Settings
```
Display:
├── Display Mode: Fullscreen Exclusive
├── Resolution: 2560x1440 (native)
├── V-Sync: Off
├── Frame Rate Limit: Off (or 3 FPS below refresh)
└── NVIDIA Reflex Low Latency: Off

Graphics Quality:
├── Overall Quality: Custom
├── View Distance: Epic (important for gameplay)
├── Shadows: Low
├── Global Illumination: Low
├── Reflections: Low
├── Post Processing: Low
├── Textures: High (VRAM not an issue)
├── Effects: Low
├── Foliage: Low
├── Anti-Aliasing: TAA Medium
└── Motion Blur: Off

Advanced:
├── DLSS: Quality (not Performance)
├── DLSS Frame Generation: Off (causes issues)
├── Ray Tracing: Off
├── DirectX Version: DirectX 11 (add -dx11 to launch)
└── Shader Precompilation: On
```

### Launch Options
Steam Launch Options:
```
-dx11 -high -USEALLAVAILABLECORES -malloc=system -NOTEXTURESTREAMING
```

## CPU Affinity Optimization Script

Save as `optimize_affinity.ps1`:
```powershell
# The Finals CPU Affinity Optimizer
# Run this after game launches

function Set-GameAffinity {
    $gameName = "TheFinals-Win64-Shipping"
    $game = Get-Process $gameName -ErrorAction SilentlyContinue

    if ($game) {
        # P-cores only (0-15 for i7-14700K)
        $game.ProcessorAffinity = 0xFFFF
        Write-Host "Set $gameName to P-cores only" -ForegroundColor Green

        # Set priority
        $game.PriorityClass = [System.Diagnostics.ProcessPriorityClass]::High
        Write-Host "Set priority to High" -ForegroundColor Green
    } else {
        Write-Host "Game not found. Waiting..." -ForegroundColor Yellow
    }
}

# Monitor and apply
while($true) {
    Set-GameAffinity
    Start-Sleep -Seconds 30
}
```

## Validation Checklist

After applying configuration:

### BIOS Validation
- [ ] CPU running at expected frequency (5.6 GHz boost)
- [ ] Memory at rated speed (DDR5-6000+)
- [ ] PCIe Slot 2 disabled
- [ ] Resizable BAR enabled
- [ ] Power limits at 253W

### Windows Validation
- [ ] HAGS disabled in Settings
- [ ] Game Mode disabled
- [ ] Ultimate Performance power plan active
- [ ] Windows Defender exclusion added
- [ ] Network optimizations applied

### NVIDIA Validation
- [ ] Driver clean installed
- [ ] Power Management: Maximum Performance
- [ ] Shader Cache: Unlimited
- [ ] Low Latency Mode: On (global), Off (game)
- [ ] GPU-Z shows x16 @ Gen4

### In-Game Validation
- [ ] DirectX 11 mode active (check logs)
- [ ] DLSS Quality (not Performance)
- [ ] Frame Generation OFF
- [ ] Reflex OFF
- [ ] Settings mostly LOW except Textures/View Distance

## Expected Performance Results

With this optimized configuration:
- **Practice Range**: 240+ FPS (maintained)
- **Multiplayer**: 180-200+ FPS (up from ~100)
- **1% Lows**: >140 FPS
- **GPU Utilization**: >95%
- **GPU Power**: >95% TDP
- **Frame Time Consistency**: <5ms variance

## Monitoring Commands

Quick performance check:
```powershell
# Run during gameplay
nvidia-smi dmon -s pucvmet -d 1
```

Detailed logging:
```batch
:: Start logging before game
FrameViewSDK.exe -app "TheFinals.exe" -duration 300 -output "optimized_results.csv"
```

## Troubleshooting

If performance doesn't improve:
1. Verify PCIe x16 in GPU-Z
2. Check Event Viewer for throttling
3. Monitor DPC latency with LatencyMon
4. Ensure no background updates
5. Verify game files integrity
6. Consider DDU and fresh driver install