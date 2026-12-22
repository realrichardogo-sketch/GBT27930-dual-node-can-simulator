# Hardware Demonstration & Validation Results

**GB/T 27930 Dual-Node CAN Simulator** | STM32G474 · STM32F103 · Classical CAN

This directory contains representative hardware demonstration and regression evidence collected on December 22, 2026. It complements the project-level README and the historical engineering reports in [`docs/evidence/`](../docs/evidence/).

## 1. Validation Summary

| Verification item | Observed result | Status |
|---|---|---|
| Dual-node CAN communication | Bidirectional extended CAN frames at 250 kbit/s | PASS |
| Protocol handshake | CHM, BHM and CRM identifiers observed | PASS |
| Charging-stage communication | BCL and CCS messages at approximately 50 ms intervals | PASS |
| FI-04 software shutdown response | 1 ms in the reproduced hardware run; limit ≤ 9 ms | PASS (observed run) |
| Linux host regression | 29 passed, 0 failed, 1 skipped | PASS (executed tests) |
| Two-process SocketCAN SIL (`linux_sil_vcan`) | Skipped | NOT RUN |
| Physical power-stage shutdown | Outside the scope of this simulator | NOT TESTED |

**Overall scope: conditional pass.** These results demonstrate representative simulator functionality, not complete GB/T 27930 conformance or production charging-system safety certification.

## 2. System Architecture & Hardware Setup

The system consists of two active protocol nodes and a CAN transceiver carrier:

- **STM32G474:** charger-side protocol node (address `0x56`).
- **STM32F103B:** vehicle-side protocol node (address `0xF4`).
- **STM32F103A board:** CAN transceiver carrier for the G474; not a third active protocol node.
- **Logic analyzer:** monitors the G474-side TXD and RXD digital signals.

![System architecture](10_Architecture.png)

![Physical hardware connections](00_Connection.png)

The CAN network uses Classical CAN, 29-bit extended identifiers and a configured bit rate of 250 kbit/s. Logic analyzer sampling was configured at 24 MS/s. D0 monitors G474 TXD (PA12); D1 monitors G474 RXD (PA11). These are controller-side digital signals, not direct CANH/CANL differential measurements.

## 3. Hardware Demonstration

[Watch or download the hardware demonstration (MP4)](09_Hardware_Demonstration.mp4)

[Additional project demonstration illustration](11_Demo.png)

## 4. CAN Communication Verification

### 4.1 Communication Overview

![CAN communication overview](02_CAN_Communication_Overview.png)

Representative identifiers and first observed identifier-field timestamps from the captured session:

| Message | Extended CAN ID | Direction | Time (s) |
|---|---|---|---:|
| CHM | `0x1826F456` | Charger → Vehicle | 5.477308375 |
| BHM | `0x182756F4` | Vehicle → Charger | 5.477776417 |
| CRM | `0x1801F456` | Charger → Vehicle | 5.478172500 |
| BCL | `0x181056F4` | Vehicle → Charger | 6.239749417 |
| CCS | `0x1812F456` | Charger → Vehicle | 6.240769875 |

The table shows selected messages rather than the entire protocol sequence. Timestamps are relative to the beginning of the capture.

### 4.2 Handshake — CHM

![CHM handshake frame](03_CAN_CHM_Handshake.png)

The charger handshake identifier `0x1826F456` and payload `01 01 00` were decoded from the hardware capture.

### 4.3 Charging Demand — BCL

![BCL charging demand and periodic messages](04_CAN_BCL_Charging_Demand.png)

The vehicle sends its charging demand to the charger. The illustrated frame contains payload `A0 0F B8 0B 02`, decoded CRC value `0x64AD`, and an ACK observation. Repeated identifiers in the analyzer table provide evidence of periodic transmission.

### 4.4 Charger Status — CCS

![CCS charger status and periodic messages](05_CAN_CCS_Charger_Status.png)

The charger returns status information to the vehicle. The illustrated frame contains payload `A0 0F B8 0B 00 00 FD`, decoded CRC value `0x1159`, and an ACK observation.

### 4.5 Representative Timing Measurements

The following intervals were calculated from the first five identifier timestamps displayed in the BCL and CCS analyzer tables.

| Consecutive frames | BCL interval (ms) | CCS interval (ms) |
|---|---:|---:|
| 1 → 2 | 48.988 | 48.575 |
| 2 → 3 | 49.995 | 50.003 |
| 3 → 4 | 50.007 | 50.007 |
| 4 → 5 | 49.996 | 50.003 |

Both message streams exhibit approximately 50 ms periodic transmission in this representative sample. This is not a full-capture jitter analysis or a worst-case scheduling guarantee.

**BCL Message Period — Measured vs. 50 ms Reference**

![BCL message period](12_BCL_Message_Period.png)

The measured intervals between the first five BCL frames are
48.988, 49.995, 50.007 and 49.996 ms, respectively.
These representative measurements demonstrate approximately
50 ms periodic transmission in the captured hardware session.

*Based on four measured intervals, not a worst-case jitter analysis.*

**Raw evidence:** [Logic 2 capture (.sal)](06_CAN_Communication.sal) · [Decoded analyzer data (.csv)](07_CAN_Decoded_Data.csv)

## 5. Fault Injection — FI-04

![FI-04 hardware reproduction](01_FI04_Hardware_Reproduction_PASS.png)

The hardware reproduction records the transition to a disabled software output command and its acceptance by the output sink.

| Metric | Observed result |
|---|---:|
| T0 | 3312 ms |
| T1 | 3313 ms |
| Measured response | **1 ms** |
| Acceptance limit | ≤ 9 ms |
| Valid PASS count | 1 |
| FAIL count | 0 |
| INVALID count | 0 |

This is evidence from one reproduced hardware run. The measured interval represents **software shutdown command acceptance**, not MOSFET switching time, physical current decay, or a worst-case shutdown bound. The simulator does not include an energized charging power stage.

See the [historical FI-04 test report](../docs/evidence/FI04_TEST_REPORT.md) for the original software test scope and acceptance conditions.

## 6. Linux Host / SIL Regression

![Linux host and SIL regression results](08_Linux_SIL_Test_Results.png)

A fresh out-of-tree Debug build and CTest regression were performed under WSL2 against the release working tree at commit `c0db265`.

| Metric | Result |
|---|---:|
| Registered tests | 30 |
| Passed | **29** |
| Failed | **0** |
| Skipped | **1** |
| Total CTest execution time | 3.18 s |

The executed suite includes protocol unit tests, simulated sessions, STM32 port tests, sanitizer variants, architecture checks, source integrity checks and ARM cross-compilation checks. The result reproduces the historical FI-04 regression counts.

`linux_sil_vcan` was skipped and is not counted as a pass. The historical report attributes this skip to the absence of `vcan0`; the current skip reason has not been independently rechecked.

[Full CTest output](09_CTest_Results.txt)

## 7. Evidence Index

| File | Description |
|---|---|
| [00_Connection.png](00_Connection.png) | Physical hardware setup |
| [01_FI04_Hardware_Reproduction_PASS.png](01_FI04_Hardware_Reproduction_PASS.png) | FI-04 debugger evidence |
| [02_CAN_Communication_Overview.png](02_CAN_Communication_Overview.png) | Capture overview |
| [03_CAN_CHM_Handshake.png](03_CAN_CHM_Handshake.png) | Handshake frame |
| [04_CAN_BCL_Charging_Demand.png](04_CAN_BCL_Charging_Demand.png) | Vehicle demand and timing |
| [05_CAN_CCS_Charger_Status.png](05_CAN_CCS_Charger_Status.png) | Charger status and timing |
| [06_CAN_Communication.sal](06_CAN_Communication.sal) | Original logic analyzer session |
| [07_CAN_Decoded_Data.csv](07_CAN_Decoded_Data.csv) | Decoded CAN analyzer data |
| [08_Linux_SIL_Test_Results.png](08_Linux_SIL_Test_Results.png) | Regression screenshot |
| [09_CTest_Results.txt](09_CTest_Results.txt) | Complete regression log |
| [09_Hardware_Demonstration.mp4](09_Hardware_Demonstration.mp4) | Hardware demonstration video |
| [10_Architecture.png](10_Architecture.png) | System architecture illustration |
| [11_Demo.png](11_Demo.png) | Additional demonstration illustration |

| [12_BCL_Message_Period.png](12_BCL_Message_Period.png) | Representative BCL timing plot |

## 8. Conclusion & Limitations

The collected evidence demonstrates a working dual-node charging communication simulator, representative periodic CAN messaging, a reproduced FI-04 software shutdown response, and a successful regression of the executed host tests.

The remaining limitations are the skipped SocketCAN test, the limited timing sample, and the absence of physical power-stage validation. The reproduced FI-04 screenshot does not independently establish the original ten-run hardware acceptance criterion. Architecture illustrations explain the design; they are not measurement evidence.

[Return to the project README](../README.md)
