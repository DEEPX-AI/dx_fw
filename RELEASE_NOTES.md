# RELEASE_NOTES
## v2.8.1 / 2026-11-27

### 1. Changed

### 2. Fixed
- Fixed the device sometimes not coming back after a firmware update or CPU reset, which left it hung until a power cycle
- Fixed boot_env being erased and rewritten on every boot; it is now written only when its contents change
- Fixed the fan control logic in Single Die (for COB boards)

### 3. Added
- Added an OTP update option for Factory Test

## v2.7.9 / 2026-11-12

### 1. Changed
- FCT DDR test uses the PRBS training margin

### 2. Fixed
- Fixed the NPU IRQ_CMD_CKSUM error recovery (RMAP) so it reliably restores the NPU
- Fixed the DRAM refresh-rate status, which is now read from the controller TEMP_STATUS
- DX-M1MA parts with the remarked OTP ECID marks "M\0\0A" and "MB\0A" are now detected as DX-M1MA

### 3. Added

## v2.7.8 / 2026-11-09

### 1. Changed
- Thermal emergency (100'C) now blocks inference, turns the NPU rail off for a minimum hold of 2-4 s, and resumes at the floor clock with paced step-ups. Emergency is checked every 500 ms, and the release point is configurable with `throttling_ctrl.release`
- On the DX-M1 M.2 LPDDR4X board, M1 vs M1M is taken from the BOARD TYPE strap. IDENTIFY reports the chip package, and the board uses the M1 PCIe sub-device ID
- DX-M1MA (OTP ECID "MA") uses and reports 1 GB of DRAM
- After a firmware update, LPDDR is trained once at the detected rate, and the PHY training is updated

### 2. Fixed
- Fixed stop & go (large) models with two or more checkpoints: the last segment and the reported inference time are now correct
- Fixed the Keymos LPDDR4X rate being reported as 4200 while it runs at 3733
- Fixed fw.bin carrying a second, unused copy of every image, so the SLT image no longer exceeds the 1 MiB host download

### 3. Added
- Added support for the LPDDR5 byte mode, Keymos and Rayson DRAM parts, and the M1MLA, M1MB and M1MA0 packages
- Added the SLT build and release flow, the OTP journal, the NPU peak-power Vmin test and the PCIe TX DCC check for SLT

## v2.7.7 / 2026-10-22

### 1. Changed

### 2. Fixed
- Re-notify an unconsumed single-MSI completion

### 3. Added

## v2.7.6 / 2026-09-21

### 1. Changed
- Enhance power-save mode via NPU power gating

### 2. Fixed
- Prevent mailbox ack starvation & increase scheduler task priority
- Report HW op-timeout as NPU hang and set HW timeouts (2s) below SW Timeout (3s)

### 3. Added
- Add recovery for eq fail and optimize device task time with driver signal

## v2.7.5 / 2026-08-31

### 1. Changed

### 2. Fixed
- LPDDR5x clear logic

### 3. Added
- Add manual fan control logic for H1/H1M VNPU and and pci msg api

## v2.7.4 / 2026-07-31

### 1. Changed

### 2. Fixed
- Add PCIe message API for setting MSI IMWR to support VM and disable FLR IRQ trigger while doing FLR SEQ

### 3. Added

## v2.7.3 / 2026-07-22

### 1. Changed

### 2. Fixed
- Solving PCIe enumeration issue on RZ/G3E

### 3. Added

## v2.7.2 / 2026-07-15

### 1. Changed
- Revert M1/M1M IC and M.2 module and DX-H1 Quattro board products PCIe device id to `0x0000`

### 2. Fixed
- Clear input queues when all bound option is deleted

### 3. Added

## v2.7.1 / 2026-07-03

### 1. Changed
- Adjust cpu reset delay from 20ms to 200ms to ensure stable PLL lock.
- Update OTP Revision
- Disabled Root Complex Tx Equalization Preset 10 (Test Mode) to prevent the link from entering compliance/test loops during normal boot.
- Disable Preset10 by default when PCIe link equalization, as it is strictly reserved for compliance test.
- Change BAR0 type from prefetchable to non-prefetchable on VNPU board type

### 2. Fixed

### 3. Added

## v2.7.0 / 2026-06-08

### 1. Changed
- Disable SRIOV and remove related capability
- Add timeout for PCIe Link EQ

### 2. Fixed
- Minor fix about NPU init sequence
- fix cpureset logic (Soc guide)

### 3. Added

## v2.6.1 / 2026-04-29

### 1. Changed

### 2. Fixed
- update PPCPU logic for hardness

### 3. Added

## v2.6.0 / 2026-04-28

### 1. Changed

### 2. Fixed
- Update LPDDR5(x) Training Logic (by @sjlee)

### 3. Added

## v2.5.6 / 2026-04-17

### 1. Changed

### 2. Fixed
- power-save → run mode NPU re-enable and devMode race hardening

### 3. Added

## v2.5.5 / 2026-04-14

### 1. Changed
- Sync PPU Logic with dxnn Compiler

### 2. Fixed

### 3. Added

## v2.5.3 / 2026-04-04

### 1. Changed

### 2. Fixed
- disable qos feature (bitmatch fail in some ppu models)

### 3. Added

## v2.5.2 / 2026-03-19

### 1. Changed

### 2. Fixed
- Fix interrupt strom for npu abnormal irq
- Align to 2 cells for safe access in PPU (Yolo models)

### 3. Added

## v2.5.1 / 2026-02-25

### 1. Changed
- Update AVC policy
  - Common: minimum voltage (730 -> 750)
  - M1M: AVC start voltage in cold temp (780 -> 790, 800)

### 2. Fixed

### 3. Added

## v2.5.0 / 2026-01-02

### 1. Changed
- Update thermal throttling priority
  - Before : Emergency > Default Throttling > User Throttling
  - After   : Emergency > User Throttling > Default Throttling
- Return PPCPU runtime for Framework Profiler
  - Before : response->inf_time = NPU time only
  - After   : response->inf_time = NPU + PPCPU time
- Wait for PERST# signal during the initial boot stage to guarantee PCIe link establishment.

### 2. Fixed

### 3. Added
- Added QoS in NPU Scheduler
- Support nand 2k flash image (flash_image_nand_2k.bin in build)

## v2.4.1 / 2025-12-11

### 1. Changed

### 2. Fixed
- Add timeout in PPU tile

### 3. Added
- Uart boot mode
  - Use this mode with dx_rt_sys_tools/uart_boot

## v2.4.0 / 2025-11-07

### 1. Changed
- Response to Host (in Inference) only if bound is not zero

### 2. Fixed
- Minor fix for build error in LPDDR4

### 3. Added
- PPCPU
  - Support DXNNv8 PPU models (also support DXNNv6 PPU models)
  - Need to Update DX-RT over 3.1.0
- Add build target about vnpu

## v2.3.2 / 2025-09-17

### 1. Changed

### 2. Fixed
- LPDDR PRBS traing fail judge
  - if prbs_*_vwm*_fail occur it does not apply dqs offset
  - add prbs traing margin print

### 3. Added

## v2.3.1 / 2025-09-15

### 1. Changed
- change lpddr training margin (0.7 -> 0.62 by sjlee@deepx.ai)

### 2. Fixed
- minor fix for cpureset
  - fix lpddr freq shows 0 to user when cpureset

### 3. Added

## v2.3.0 / 2025-09-12

### 1. Changed
- update versioning (suffix)
- update AVC 2.0
- Update AVCTask's priority
- Add lpddr training margin test when firmware is updated
 - Training with target frequency +200Mhz and retraining with target frequency
 - Save training margin info in boot_env

### 2. Fixed
- change minor bugs in PCIe link-up sequence
- Support safe link-up on rpi5 when warm boot scenario
- Firmware update & boot logic
  - Fixed hash calculation and fw.bin index format

### 3. Added
- support single msi
- add phy lane valid check logic before negotiating with host LTSSM
- Model Profiling
  - Model profiling mode for supporting Inference model's voltage drop analysis
- Boot
  - Add Hash & Header check in boot_env
- Secure Debug
  - Add secure debug feature

## v2.1.2 / 2025-07-18
### 1. Changed
- Implement stop & go inference function
  - The function has been modified to implement by splitting the tiles when the number of tiles is large.
  - The information is passed on from the model file and operates.
### 2. Fixed
- Fix qspi read logic which can cause underflow
### 3. Added
- Activate monitoring logic for weight data
  - The weight recovery concept of NPU is a separate mechanism.
  - That is, when NPU is damaged in weight, the device requests normal weight from the host through PCI.
  - The request and NPU operation can be performed simultaneously.

## v2.1.1 / 2025-07-07
### 1. Changed
### 2. Fixed
### 3. Added
- Added support for reading PCIe and DMA channel status via CLI command.
- Added message parser for RX eye measurement tool read/write feature.

## v2.1.0 / 2025-06-25
### 1. Changed
- Update LPDDR Driver
  - Update Training Logic for LPDDR5/LPDDR5x
- Update DCDC IC reset value
  - Enable forced PWM mode
### 2. Fixed
### 3. Added
- Add LPDDR4 Driver
  - Add Support for LPDDR4 (dx_m1m)
- Merge SLT(System Level Test) features
- Add DVS(Dynamic Voltage Scaling) feature to mitigate NPU voltage drop


## v2.0.5 / 2025-05-15
### 1. Changed
- modify event enum value (match with dx-rt and driver)
### 2. Fixed
- None
### 3. Added
- None

## v2.0.4 / 2025-05-12
### 1. Changed
- Update refresh controls and Training repeats
  - Update Refresh Cycle for rm 10 & 11 ( -> x0.25 )
  - Update Training Repeats for 0x8 -> 0x10
- Update pvt 2-point calibration policy
  - Set default value if room (30'C) or hot(90'C) OTP Trim info is not valid 
- Enhance inference logic and change pcie device id(0x01->0x00)
- Always notify throttling works to host

### 2. Fixed
- Implement interrupt handler priority(5)
  - The taskENTER_CRITICAL API only disables interrupts with interrupt priorities higher than 5. There is a possibility of problems when using RTOS APIs on interrupts with interrupt priorities lower than 5. So we adjust the priorities for all interrupts.

### 3. Added
- Add chip offset in device info
  -  chip offset info (0~3) is added for H1, when [identify, get status] from dx-rt

## v2.0.3 / 2025-04-18
### 1. Changed
- None
### 2. Fixed
- Modify NPU error handling logic to notify to host when NPU error occurs.
- Fix DDR channel mode.
### 3. Added
- None

## v2.0.2 / 2025-04-14
### 1. Changed
- None
### 2. Fixed
- Initialize controller settings in case, PCIe linkup succeed on ROM.
- Enforce hot-reset logic.
### 3. Added
- None

## v2.0.1 / 2025-04-09
### 1. Changed
- Update npu core clock manage logic
  - Update NPU core clock manage logic (-> using npu clock skipper)
- Change PCIe Link-up Logic
  - Enforce pcie link up logic with secureloader
  - Change pcie link up logic based on policy and steps
  - Add FEATURE_PCIE_RTOS to seperate compile of rtos and secureloader
  - Merge new feature like register and api tables, debug and log related to pcie Init poilcy then interrupt
  - Reset phy when ctrl init fail and change ctrl reset condition
  - Add perst enable in freertos
  - Enable statemachine task after ltssm is enabled
- Tighten NPU throttling conditions
  - NPU throttling works when ddr temperature status >= 0x9 (85'C)
- NPU Interrupts
  - Change timeout of npu hang(1s -> 3s)
  - Refactoring npu done interrupt logic
### 2. Fixed
- None
### 3. Added
- ADD PVT Temperature Calibration with OTP
  - PVT Temperature Calibration is updated when OTP PVT calibration info exists

## v2.0.0 / 2025-03-24
### 1. Changed
- None
### 2. Fixed
- Fix CPU reset logic
  - Added logic to disable D-cache and perform ISB (Instruction Synchronization Barrier) before CPU reset to address occasional reset failures.
- Fix throttling logic in user region (under 90'C)
  - update frequency when throttling table (for user region) updated by user (dxrt-cli -C)
- fix bounding error
  - fix bounding error when multi-processes are running with multi-bounding options
### 3. Added
- Implement PCIe Register and API Function for PCIe debug interface
- Add boot stage(secure loader)
  - The boot process now proceeds as follows: ROM → Secure Loader → Boot Loader → FreeRTOS.

## v1.6.3 / 2025-02-19
### 1. Changed
- Set LPDDR Frequency by User
    - Add features for setting LPDDR frequency by using $dxrt-cli-internal -t <target_freq>
    - Only Support [5200, 5400, 5600, 5800, 6000, 6200, 6400] Mbps for now
    - [Test]
        - Change LPDDR freq by using dxrt-cli-internal (with -t option)
    - [Related Issue]
        - None
### 2. Fixed
- Fixed Software Hang Issue
    - Fixed an issue where a software hang occurred when the device mode switched to power save mode during inference.
    - Modified the logic to transition to power save mode only if the bounding delete option is provided and no requests are received for 3 seconds.
    - [Test]
        - Performed inference using multiple processes.
        - Conducted inference on the entire ModelZoo.
    - [Related Issue]
        - Regression Fail
### 3. Added
- None


## v1.6.2 / 2025-02-12
### 1. Changed
- Print module revision version by gpio
- Update NPU Throttling driver
    - Emergency Stop (over 100'C): NPU inference will be paused until cool down (95'C)
    - NPU Throttling by Firmware (over 90'C): NPU frequency is managed by firmware
    - NPU Throttling by User (under 90'C): NPU frequency is mangaged by user (dxrt-cli -C)
- Implement QoS Driver
    - Improved the driver to measure DDR bandwidth for each NPU inference.
- Add Device Mode
    - Added device mode classification for power optimization.
    - Idle Mode: Mode where inference is in progress (NPU Clock On).
    - Power Save Mode: Standby state without inference (NPU Clock Off).
### 2. Fixed
- NPU on/off logic
    - Fixed an issue causing the M1 stopped when power off NPU
### 3. Added
- Support LPDDR5/5x by single firmware binary(fw.bin)
    - M.2 : default frequency (5: 5600mhz / 5x: 6400mhz)
    - H1  : default frequency (5: 6000mhz / 5x: 6400mhz)
- Support Single-run M1 chip
    - Disable updates for firmware versions below v1.6.1 (only Single-run chip)
- Add Auto Recovery Function
    - Added an automatic recovery mode when a device error is reported due to internal issues
    - (NPU hang + abnormal software behavior).

## v1.6.1 / 2025-01-10
### 1. Changed
- Remove duplicated images in fw.bin
### 2. Fixed
- Enhance PCIe Link-Up Logic
    - Modified the checking logic to use PhyStatus.
### 3. Added
- 

## v1.6.0 / 2024-12-20
### 1. Changed
- update throttling logic (default off, added cooldown)
### 2. Fixed
- 
### 3. Added
- update throttling config by json file

## v1.5.9 / 2024-12-06
### 1. Changed
- Alert warning to host when NPU temperature reaches emergency threshold
- Alert Error to host when lpddr Link-ECC double-bit error occurs
### 2. Fixed
- Modify the state of inf_flow_mon to disabled
### 3. Added
- SMBUS slave mode for H1 board
- 
## v1.5.8 / 2024-11-22
### 1. Changed
- update pcie link-up logic (timeout 1s -> 5s)
- update throttling logic (default off, mode=step)
### 2. Fixed
- 
### 3. Added
- 

## v1.5.7 / 2024-11-15
### 1. Changed
- Alert NPU error -> NPU event [error, notify] to host
### 2. Fixed
- 
### 3. Added
- NPU recovery concept
- Notify message about thermal throttling & emergency

## v1.5.6 / 2024-11-05
### 1. Changed
-
### 2. Fixed
- disable lpddr temperature interrupt
### 3. Added
- NPU Clock off by message 

## v1.5.4 / 2024-10-29
### 1. Changed
- reduce boot time
- LPDDR Enable duty train
### 2. Fixed
### 3. Added
- Support H1 (quattro) Board with 6.4GHz

## v1.5.3 / 2024-10-28
### 1. Changed
### 2. Fixed
- fix LPDDR low performance problem
### 3. Added

## v1.5.2 / 2024-10-28
### 1. Changed
- Improved function to pass status information to host when an error occurs
- update inference flow monitoring with process id
- pvt 2-point calibration
- ubbpdate pcie revision to support new memory map(0x00->0x01)
### 2. Fixed
- 
### 3. Added
- Idle Hook for Sleep Mode

## v1.5.1 / 2024-10-04
### 1. Changed
- Update lock mechanism for queue
### 2. Fixed
- 
### 3. Added
-

## v1.5.0 / 2024-09-20
### 1. Changed
- LPDDR5 Clock 5.5 GHz
- PCIE link-up logic
### 2. Fixed
- request Q. dequeue bug
### 3. Added
- Nor Flash Booting

## v1.4.7 / 2024-08-05
### 1. Changed
- remove app 'testcase'
### 2. Fixed
- 
### 3. Added
- 

## v1.4.6 / 2024-07-31
### 1. Changed
- fw: pcie link-up check logic
### 2. Fixed
- fw: timer overflow
### 3. Added
- 

## v1.4.5 / 2024-07-23
### 1. Changed
- pcie link-up check logic
### 2. Fixed
- get_timer API overflow
- UART RX Pull-Up for interrupt W/A
### 3. Added
- nor flash driver (by build option)
