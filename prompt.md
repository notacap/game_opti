# FPS Optimization Request: The Finals (PC Gaming)

## CRITICAL PERFORMANCE ISSUE
**Primary Problem**: RTX 4080 Super achieving only ~100 FPS average in "The Finals" at 1440p (should be 200+ FPS)
**Target Goal**: Achieve stable 200+ FPS for competitive gameplay on 240Hz monitor

## DIAGNOSTIC SUMMARY

### Performance Patterns (KEY INDICATORS)
- **Practice Range**: 240 FPS (matches monitor refresh rate) - proves hardware capability
- **Real Matches**: <100 FPS average - severe performance degradation
- **Looking at floor/walls**: 140 FPS - indicates rendering pipeline issue
- **Normal gameplay view**: <100 FPS even in empty rooms - suggests CPU/GPU synchronization problem

### In-Game Metrics Analysis
- **CPU Time**: BLUE (Great) - CPU not bottlenecking
- **GPU Time**: GREEN/YELLOW/RED (Variable) - GPU underutilization suspected
- **Frame Time**: GREEN/YELLOW - inconsistent frame pacing

## SYSTEM CONFIGURATION

### Hardware Specifications
```
CPU: Intel Core i7-14700K (20 cores, 28 threads) @ 3.4GHz base
GPU Primary: NVIDIA RTX 4080 Super (active)
GPU Secondary: NVIDIA RTX 4070 Ti Super (disabled in Device Manager)
RAM: [Speed confirmed at maximum in BIOS via XMP-I]
Motherboard: ASUS ROG STRIX Z790-A GAMING WIFI II
BIOS: Version 1703 (10/17/2024)
Display: 1440p @ 240Hz
OS: Windows 11 Home
```

### Unique Configuration Notes
- Dual GPU system (secondary GPU disabled)
- Both GPUs on same driver version
- No thermal throttling (confirmed via HwInfo64)
- E-cores currently disabled via affinity settings

## ATTEMPTED OPTIMIZATIONS (CATEGORIZED)

### GPU/Driver Level
✓ NVIDIA Control Panel optimization
✓ Driver versions tested: 566.36, 577.00, 581.57
✓ MSI Afterburner overclock applied
✓ Resizable BAR enabled
✓ 4G encoding enabled

### Game Settings
✓ All graphics settings on LOW
✓ DLSS tested (all modes)
✓ NVIDIA Reflex tested (Enabled & Enabled+Boost)
✓ Frame rate cap tested (Unlimited and 240)
✓ Steam launch options tested (-dx11, -high)

### Windows/System
✓ Windows Game Mode enabled
✓ High Performance GPU selected for game
✓ Hardware GPU scheduling tested
✓ Memory Integrity disabled
✓ Services disabled (SysMain, Windows Search)
✓ Process priority set to High/Realtime
✓ E-cores disabled via affinity

### BIOS Settings
✓ XMP-I profile active
✓ ASUS Enhancement disabled
✓ Resizable BAR enabled
✓ Above 4G Decoding enabled

### Peripherals/Software
✓ Controller polling reduced (8000Hz → 1000Hz)
✓ RGB software disabled
✓ Monitoring software disabled
✓ Steam/Discord overlays disabled
✓ Non-gaming monitors disconnected

## RESEARCH OBJECTIVES

### Primary Investigation Areas
1. **CPU-GPU Desynchronization**: Investigate why GPU underperforms only in multiplayer despite CPU showing good metrics
2. **Dual GPU Interference**: Research if disabled secondary GPU causes PCIe lane conflicts or driver issues
3. **Intel 14th Gen Specific Issues**: Check for known i7-14700K issues with "The Finals" or UE5 games
4. **Windows 11 Scheduler**: Analyze Thread Director behavior with E-cores disabled
5. **Network-Related Frame Drops**: Investigate if netcode affects GPU utilization in multiplayer

### Secondary Research Topics
- PCIe bandwidth allocation with dual GPU configuration
- HAGS (Hardware Accelerated GPU Scheduling) conflicts with specific game engines
- Intel microcode updates affecting gaming performance
- NVIDIA driver shader compilation issues specific to "The Finals"
- Windows 11 23H2/24H2 gaming regressions

## ACTION REQUEST

### Deliverables Required
1. **Root Cause Analysis**: Identify why GPU underperforms in multiplayer scenarios
2. **Prioritized Solution List**: Provide 5-10 specific actions ranked by likelihood of success
3. **Advanced Diagnostics**: Suggest tools/methods to capture real-time GPU utilization data
4. **Configuration Profile**: Complete optimized settings for BIOS, Windows, and NVIDIA
5. **Validation Method**: Process to confirm each optimization's effectiveness

SAVE DELIVERABLES TO INDIVIDUAL .MD FILES IN THIS DIRECTORY: C:\Users\nocap\Desktop\code\the_finals

### Research Methodology
Deploy @agent-research-orchestrator to:
- Coordinate parallel research streams on each investigation area
- Deploy @agent-comprehensive-researcher instances for:
  - "The Finals" specific optimizations and known issues
  - Intel 14700K + RTX 4080 Super configuration guides
  - Dual GPU system optimization for single-GPU gaming
  - Windows 11 gaming performance with disabled E-cores
  - Advanced frame time analysis and GPU utilization monitoring

### Constraints & Preferences
- Solutions must be reversible (BIOS profiles can be saved/restored)
- Avoid recommending paid optimization services
- Focus on evidence-based technical solutions
- Prioritize fixes that address the multiplayer vs practice range discrepancy

## EXPECTED OUTCOME
Achieve consistent 200+ FPS in multiplayer matches with stable frame times, matching the performance seen in practice range, thereby fully utilizing the RTX 4080 Super's capabilities at 1440p resolution.