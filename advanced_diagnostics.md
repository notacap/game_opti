# Advanced Diagnostics Guide for "The Finals" Performance Analysis

## Diagnostic Toolkit Setup

### Essential Tools Installation

#### 1. NVIDIA FrameView (Primary Analysis)
**Download:** https://www.nvidia.com/en-us/geforce/technologies/frameview/
**Purpose:** Comprehensive frame time and system metrics

**Setup:**
```batch
# Run FrameView with The Finals
FrameViewSDK.exe -app "TheFinals.exe" -duration 600 -output results.csv
```

#### 2. Intel PresentMon (Presentation Pipeline)
**Download:** https://github.com/GameTechDev/PresentMon
**Purpose:** Analyze rendering pipeline bottlenecks

**Configuration:**
```json
{
  "capture_all": true,
  "exclude_dropped": false,
  "scroll_toggle": true,
  "capture_delay": 5,
  "metric_period": 100
}
```

#### 3. CapFrameX (Frame Time Analysis)
**Download:** https://www.capframex.com/
**Purpose:** Advanced frame pacing and percentile analysis

**Key Metrics to Monitor:**
- P1 (1% Low)
- P0.2 (0.2% Low)
- Frame time consistency
- Stuttering percentage

#### 4. GPU-Z Sensors
**Download:** https://www.techpowerup.com/gpuz/
**Purpose:** Real-time GPU telemetry

**Critical Sensors:**
- GPU Load (%)
- Memory Controller Load (%)
- PerfCap Reason
- PCIe Bandwidth (%)
- Power Consumption (% of TDP)

## Diagnostic Procedures

### Test 1: Baseline Performance Profile

**Objective:** Establish current performance characteristics

**Steps:**
1. Launch "The Finals" in Practice Range
2. Start FrameView recording (5 minutes)
3. Note these metrics:
   - Average FPS
   - 1% and 0.1% lows
   - GPU Power Draw (W and %)
   - GPU Temperature
   - CPU Package Power

4. Repeat in Multiplayer match
5. Compare metrics between modes

**Expected Results (Healthy System):**
- GPU Power: >95% of TDP in both modes
- GPU Utilization: >95% in both modes
- Frame time variance: <5ms

**Your Current Issue Indicators:**
- GPU Power: ~75% in multiplayer (vs 95% in Practice)
- Large frame time spikes during destruction
- PCIe bandwidth saturation

### Test 2: PCIe Bandwidth Analysis

**Objective:** Confirm x8 vs x16 impact

**Method A - GPU-Z:**
1. Open GPU-Z > Sensors tab
2. Run "The Finals" multiplayer
3. Monitor "PCI-Express Bandwidth"
4. Look for saturation (>90% consistently)

**Method B - NVIDIA SMI:**
```batch
# Run in Administrator Command Prompt
nvidia-smi dmon -s pucvmet -d 1 > gpu_metrics.txt
```

**Key Indicators:**
- txb/rxb (PCIe traffic) hitting limits
- Consistent bandwidth >12 GB/s indicates x8 bottleneck

### Test 3: CPU-GPU Synchronization Analysis

**Objective:** Identify render thread bottlenecks

**In-Game Console Commands:**
```
# Press ~ to open console
stat fps
stat unit
stat unitgraph
stat gpu
stat game
stat streaming
```

**Analysis Points:**
- Game thread vs Render thread times
- GPU time should be highest
- If Game/Render > GPU = CPU bottleneck
- Draw calls count (should be <5000)

### Test 4: Network Impact Testing

**Objective:** Isolate network-related performance drops

**Controlled Test:**
1. Use Windows Performance Monitor
2. Add counters:
   - Network Interface > Bytes Total/sec
   - Processor > % Processor Time (per core)
   - GPU Engine > Utilization Percentage

3. Create custom Data Collector Set:
```xml
<DataCollectorSet>
  <PerformanceCounter>
    <Counter>\GPU Engine(*)\Utilization Percentage</Counter>
    <Counter>\Network Interface(*)\Bytes Total/sec</Counter>
    <Counter>\Processor(_Total)\% Processor Time</Counter>
    <SampleInterval>PT1S</SampleInterval>
  </PerformanceCounter>
</DataCollectorSet>
```

4. Correlate network spikes with FPS drops

### Test 5: Driver Overhead Analysis

**Objective:** Measure driver call overhead

**Using Windows Performance Toolkit:**
1. Install Windows ADK
2. Run WPA (Windows Performance Analyzer)
3. Capture trace:
```batch
wpr -start GPU.wprp -start CPU.wprp
# Run game for 60 seconds
wpr -stop GameTrace.etl
```

4. Analyze in WPA:
   - DPC/ISR times
   - Kernel GPU time
   - User-mode driver time

**Warning Signs:**
- DPC latency >1000μs
- Kernel time >10% of frame time
- Excessive nvlddmkm.sys CPU usage

### Test 6: Memory Bandwidth Testing

**Objective:** Identify memory bottlenecks

**AIDA64 Cache & Memory Benchmark:**
1. Close all applications
2. Run AIDA64 memory benchmark
3. Expected values for DDR5:
   - Read: >70 GB/s
   - Write: >65 GB/s
   - Latency: <70ns

**In-Game Memory Pressure:**
```powershell
# PowerShell monitoring script
while($true) {
    $game = Get-Process "TheFinals" -ErrorAction SilentlyContinue
    if($game) {
        $ws = [math]::Round($game.WorkingSet64/1GB, 2)
        $commit = [math]::Round($game.VirtualMemorySize64/1GB, 2)
        Write-Host "$(Get-Date -Format 'HH:mm:ss') - Working Set: ${ws}GB, Commit: ${commit}GB"
    }
    Start-Sleep -Seconds 1
}
```

### Test 7: Thermal Analysis

**Objective:** Rule out thermal throttling

**HWiNFO64 Logging:**
1. Configure sensors:
   - CPU Package Temperature
   - CPU Package Power
   - CPU Core Clocks (all cores)
   - GPU Temperature
   - GPU Hot Spot Temperature
   - GPU Memory Junction Temperature

2. Log to CSV during gaming session
3. Analyze for:
   - CPU thermal throttling (>90°C)
   - GPU thermal throttling (>83°C)
   - Power limit throttling

### Test 8: Frame Time Consistency

**Objective:** Identify stuttering patterns

**CapFrameX Analysis:**
1. Record 5-minute gameplay session
2. Analyze frame time plot
3. Calculate metrics:
   - Standard deviation of frame times
   - 99th percentile frame time
   - Stuttering percentage (frames >2x average)

**Healthy Target:**
- Stutter percentage: <1%
- Frame time SD: <2ms
- 99th percentile: <1.5x average

## Advanced Diagnostic Commands

### NVIDIA Inspector Settings Dump
```batch
nvidiaInspector.exe -exports "current_profile.nip"
```

### DirectX Diagnostics
```batch
dxdiag /t directx_report.txt
```

### System Configuration Export
```powershell
# Comprehensive system info
Get-ComputerInfo | Out-File -FilePath "system_info.txt"
Get-WmiObject Win32_VideoController | FL * | Out-File -FilePath "gpu_info.txt"
Get-WmiObject Win32_PnPSignedDriver | where {$_.DeviceName -like "*NVIDIA*"} | FL * | Out-File -FilePath "nvidia_drivers.txt"
```

### Registry Analysis
```batch
# Export gaming-related registry keys
reg export "HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers" graphics_drivers.reg
reg export "HKCU\System\GameConfigStore" game_config.reg
reg export "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile" system_profile.reg
```

## Bottleneck Identification Matrix

| Symptom | GPU Power | GPU Usage | Frame Time | Likely Cause |
|---------|-----------|-----------|------------|--------------|
| Low FPS, consistent | <80% | <90% | Stable | CPU Bottleneck |
| Low FPS, spiky | Variable | Variable | Spiky | Driver/Software |
| Low FPS, high usage | >95% | >95% | Stable | GPU Bottleneck |
| Stuttering | Variable | <95% | Very Spiky | Memory/Storage |
| Network-correlated drops | Drops during events | Normal | Spikes with network | Netcode Issue |

## Automated Monitoring Script

Save as `monitor_gaming.ps1`:
```powershell
# Comprehensive Gaming Monitor
$outputFile = "gaming_metrics_$(Get-Date -Format 'yyyyMMdd_HHmmss').csv"

# Headers
"Timestamp,FPS,GPU_Usage,GPU_Power,CPU_Usage,RAM_Usage,Network_KBps" | Out-File $outputFile

while($true) {
    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    # GPU metrics (requires nvidia-smi)
    $gpuInfo = & nvidia-smi --query-gpu=utilization.gpu,power.draw --format=csv,noheader,nounits
    $gpuMetrics = $gpuInfo -split ','

    # CPU metrics
    $cpuUsage = (Get-Counter '\Processor(_Total)\% Processor Time').CounterSamples.CookedValue

    # Memory metrics
    $memUsage = (Get-Counter '\Memory\% Committed Bytes In Use').CounterSamples.CookedValue

    # Network metrics
    $netUsage = (Get-Counter '\Network Interface(*)\Bytes Total/sec').CounterSamples |
                 Measure-Object -Property CookedValue -Sum

    # Get FPS from FrameView if running
    # This requires FrameView API integration

    # Output
    "$timestamp,N/A,$($gpuMetrics[0]),$($gpuMetrics[1]),$cpuUsage,$memUsage,$($netUsage.Sum/1024)" |
    Out-File $outputFile -Append

    Start-Sleep -Seconds 1
}
```

## Red Flags in Your Diagnostics

Based on your specific issue, watch for:

1. **GPU Power Draw <80% in multiplayer** - Indicates underutilization
2. **PCIe bandwidth >90% sustained** - Confirms x8 bottleneck
3. **Frame time spikes correlating with destruction events** - Network sync issue
4. **High DPC latency (>1000μs)** - Driver conflicts
5. **Uneven CPU core usage** - Thread scheduling problems
6. **GPU Memory Controller at 100%** - VRAM bandwidth limitation
7. **PerfCap Reason showing "Reliability" or "Power"** - Throttling active

## Next Steps After Diagnosis

1. Document all abnormal metrics
2. Compare Practice Range vs Multiplayer results
3. Focus solutions on largest discrepancies
4. Re-test after each optimization
5. Create before/after comparison charts