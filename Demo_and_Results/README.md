# Hardware Demonstration & Validation Results

**GB/T 27930 Dual-Node CAN Simulator** | STM32G474 · STM32F103 · Classical CAN

This directory contains the hardware demonstration and regression evidence collected on December 22, 2026. It complements the project-level README and the historical engineering reports in [`docs/evidence/`](../docs/evidence/).

The CAN statistics in §4 were computed from the decoded analyzer export [`07_CAN_Decoded_Data.csv`](07_CAN_Decoded_Data.csv) by rebuilding each frame from its identifier, control, data, CRC and ACK fields.

## 1. Validation Summary

| Verification item | Observed result | Status |
|---|---|---|
| Dual-node CAN communication | 171 extended frames at 250 kbit/s, an ACK observed for every frame | PASS |
| Session message sequence | Handshake, parameter exchange, charging and normal termination messages (CHM … CSD) | PASS (observed bus traffic) |
| Transport protocol on hardware | 11 completed transfers: BRM × 1, BCP × 1, BCS × 9; no aborts, no sequence errors | PASS (observed transfers) |
| Charging-stage periodic messages | BCL and CCS: 41 frames each, average period 49.978 ms (target 50 ms) | PASS (captured sample) |
| FI-04 software shutdown response | 1 ms in the reproduced hardware run; limit ≤ 9 ms | PASS (one observed run) |
| Linux host regression | 30 registered: 29 passed, 0 failed, 1 skipped | PASS (executed tests) |
| Two-process SocketCAN SIL (`linux_sil_vcan`) | Skipped | NOT RUN |
| Physical power-stage shutdown | Outside the scope of this simulator | NOT TESTED |

**Overall project status: CONDITIONAL PASS.** These results demonstrate the simulator on hardware. They do not establish complete GB/T 27930 conformance or production charging-system safety.

## 2. System Architecture & Hardware Setup

The system consists of two active protocol nodes and a CAN transceiver carrier:

- **STM32G474 (NUCLEO-G474RE):** charger protocol node, source address `0x56`, FDCAN1.
- **STM32F103 "F103 B":** vehicle protocol node, source address `0xF4`, bxCAN1 with on-board PD1050S.
- **STM32F103 "F103 A":** provides the PD1050S CAN transceiver for the G474. Its MCU is held in reset; it is not a protocol node.
- **Logic analyzer:** monitors the G474-side TXD and RXD digital signals.

![System architecture](10_Architecture.png)

![Physical hardware connections](00_Connection.png)

The network uses Classical CAN, 29-bit extended identifiers and a configured bit rate of 250 kbit/s. Logic analyzer sampling was 24 MS/s. D0 monitors G474 TXD (PA12); D1 monitors G474 RXD (PA11). These are controller-side logic signals, not CANH/CANL differential measurements. Because the receive line carries the whole bus, the capture contains the frames of both nodes.

## 3. Hardware Demonstration

[Watch or download the hardware demonstration (MP4)](09_Hardware_Demonstration.mp4)

[Additional project demonstration illustration](11_Demo.png)

## 4. CAN Communication Verification

### 4.1 Capture Summary

![CAN communication overview](02_CAN_Communication_Overview.png)

| Metric | Value |
|---|---:|
| Complete CAN frames (all 29-bit, DLC equal to the decoded data bytes) | 171 |
| ACK observations | 171 |
| Capture window (first to last identifier field) | 5.477 s – 9.993 s |
| Completed TP transfers: BRM / BCP / BCS | 1 / 1 / 9 |
| TP frames (TP.CM + TP.DT) | 60 |
| BCL / CCS frames | 41 / 41 |
| BSM frames | 8 |
| BST / CST / BSD frames | 1 / 1 / 1 |
| CSD frames | 8 |

### 4.2 Observed Session Sequence

First occurrence of each message (timestamps relative to the capture start, from the identifier field). Charger messages are sent by the G474 (`…F456`), vehicle messages by F103 B (`…56F4`).

| Time (s) | Message | Extended CAN ID | Direction | Payload / note |
|---:|---|---|---|---|
| 5.477308375 | CHM | `0x1826F456` | Charger → Vehicle | `01 01 00` |
| 5.477776417 | BHM | `0x182756F4` | Vehicle → Charger | `68 10` |
| 5.478172500 | CRM (0x00) | `0x1801F456` | Charger → Vehicle | `00 04 03 02 01 FF FF FF` |
| 5.478856458 | BRM over TP | `0x1CEC56F4` / `0x1CEB56F4` | Vehicle → Charger | 49 bytes, 7 packets, completed at 5.540 s |
| 5.727267625 | CRM (0xAA) | `0x1801F456` | Charger → Vehicle | `AA 04 03 02 01 FF FF FF` |
| 5.727931833 | BCP over TP | `0x1CEC56F4` / `0x1CEB56F4` | Vehicle → Charger | 13 bytes, 2 packets, completed at 5.739 s |
| 5.739876917 | CML | `0x1808F456` | Charger → Vehicle | `4C 1D D0 07 DC 05 96 0F` |
| 5.740512875 | BRO (0x00) | `0x100956F4` | Vehicle → Charger | `00` |
| 5.989855250 | BRO (0xAA) | `0x100956F4` | Vehicle → Charger | `AA` |
| 5.990203250 | CRO (0x00) | `0x100AF456` | Charger → Vehicle | `00` |
| 6.239337458 | CRO (0xAA) | `0x100AF456` | Charger → Vehicle | `AA` |
| 6.239749417 | BCL | `0x181056F4` | Vehicle → Charger | `A0 0F B8 0B 02`, 41 frames until 8.239 s |
| 6.240205708 | BCS over TP | `0x1CEC56F4` / `0x1CEB56F4` | Vehicle → Charger | 9 transfers, 250 ms apart |
| 6.240769875 | CCS | `0x1812F456` | Charger → Vehicle | `A0 0F B8 0B 00 00 FD`, 41 frames until 8.240 s |
| 6.241866042 | BSM | `0x181356F4` | Vehicle → Charger | `00 4B 00 46 01 00 D0`, 8 frames |
| 8.241000000 | BST | `0x101956F4` | Vehicle → Charger | `01 00 00 C0` (stop: SOC target reached) |
| 8.241980250 | CST | `0x101AF456` | Charger → Vehicle | `40 00 00 C0` |
| 8.242500375 | BSD | `0x181C56F4` | Vehicle → Charger | `34 6D 01 6D 01 46 4B` (SOC byte 0x34 = 52 %) |
| 8.243056375 | CSD | `0x181DF456` | Charger → Vehicle | `00 00 00 00 04 03 02 01`, 8 frames at 250 ms until 9.993 s |

The capture shows the **normal termination-message exchange** (BST → CST → BSD → CSD), ending about 2.0 s after charging began, which matches the simulated SOC ramp of 50.0 → 52.0 % at 1 %/s. The internal END state (step 41) of both MCUs was not recorded with the debugger during this capture, so **internal state-machine termination is not confirmed** by this evidence.

### 4.3 Transport Protocol Transfers

Each transfer was checked frame by frame: RTS, a single CTS, the DT packets and EOM_ACK; source and destination addresses (`0xF4` → `0x56` for RTS/DT, reverse for CTS/EOM_ACK); the PGN, payload size and packet count announced in RTS and echoed in CTS and EOM_ACK; DT sequence numbers; and `0xFF` padding after the payload.

| Message | PGN | Payload | DT packets | Completed transfers | Sequence numbers | Aborts | RTS → EOM_ACK |
|---|---|---:|---:|---:|---|---:|---:|
| BRM | `0x000200` | 49 B | 7 | 1 | 1–7, no gaps or duplicates | 0 | 61.4 ms |
| BCP | `0x000600` | 13 B | 2 | 1 | 1–2 | 0 | 11.4 ms |
| BCS | `0x001100` | 9 B | 2 | 9 | 1–2 in every transfer | 0 | 12.1–12.2 ms |

All 33 TP.CM frames and the DT frames of the first BRM, BCP and BCS transfer are byte-identical to the frame sequence in [`docs/hardware/TP_SESSION_FLOW.md`](../docs/hardware/TP_SESSION_FLOW.md) §3, which was derived from the implementation and its SIL run. The reassembled BRM payload is `01 01 00 03 DC 05 AC 0D` followed by 41 × `FF`, as specified there.

**First complete BCS transfer:**

| Time (s) | Extended CAN ID | Frame type | Payload | Direction |
|---:|---|---|---|---|
| 6.240205708 | `0x1CEC56F4` | TP.CM RTS (9 B, 2 packets, PGN 0x001100) | `10 09 00 02 FF 00 11 00` | Vehicle → Charger |
| 6.241301958 | `0x1CECF456` | TP.CM CTS (2 packets from 1) | `11 02 01 FF FF 00 11 00` | Charger → Vehicle |
| 6.242414083 | `0x1CEB56F4` | TP.DT 1 | `01 A0 0F B8 0B 6D 01 32` | Vehicle → Charger |
| 6.251730708 | `0x1CEB56F4` | TP.DT 2 | `02 00 00 FF FF FF FF FF` | Vehicle → Charger |
| 6.252358792 | `0x1CECF456` | TP.CM EOM_ACK (9 B, 2 packets) | `13 09 00 02 FF 00 11 00` | Charger → Vehicle |

This verifies the observed transport-layer transactions. It is not an exhaustive byte-level validation of every application payload against the full protocol specification.

### 4.4 Handshake — CHM

![CHM handshake frame](03_CAN_CHM_Handshake.png)

The charger handshake identifier `0x1826F456` and payload `01 01 00` were decoded from the hardware capture.

### 4.5 Charging Demand — BCL

![BCL charging demand and periodic messages](04_CAN_BCL_Charging_Demand.png)

The vehicle sends its charging demand to the charger. The illustrated frame contains payload `A0 0F B8 0B 02`, decoded CRC value `0x64AD`, and an ACK observation.

### 4.6 Charger Status — CCS

![CCS charger status and periodic messages](05_CAN_CCS_Charger_Status.png)

The charger returns status information to the vehicle. The illustrated frame contains payload `A0 0F B8 0B 00 00 FD`, decoded CRC value `0x1159`, and an ACK observation.

### 4.7 BCL and CCS Message Timing

Periods were calculated from consecutive identifier-field timestamps of each message type, using every captured frame. No interval was excluded.

| Metric | BCL (`0x181056F4`) | CCS (`0x1812F456`) |
|---|---:|---:|
| Target period | 50 ms | 50 ms |
| Captured frames | 41 | 41 |
| Measured intervals | 40 | 40 |
| Average period | 49.978 ms | 49.978 ms |
| Minimum period | 48.988 ms | 48.575 ms |
| Maximum period | 50.032 ms | 50.431 ms |
| Maximum absolute deviation from 50 ms | 1.012 ms | 1.425 ms |

![BCL and CCS message period analysis](12_CAN_Message_Period_Analysis.png)

The largest deviation for both messages is the first interval after charging begins. CCS also shows a recurring deviation of about ±0.4 ms every fifth interval (250 ms). These figures describe the captured sample only; they are not a worst-case real-time guarantee.

**Raw evidence:** [Logic 2 capture (.sal)](06_CAN_Communication.sal) · [Decoded analyzer data (.csv)](07_CAN_Decoded_Data.csv)

## 5. Fault Injection — FI-04

![FI-04 hardware reproduction](01_FI04_Hardware_Reproduction_PASS.png)

During charging, the vehicle node is held in reset. The charger detects the missing BCL after the 1000 ms communication timeout (TO-14), disables the output command, and the instrumentation records the time from the reference pass start (T0) to acceptance of the disabled command by the output sink (T1).

| Metric | Observed result |
|---|---:|
| T0 | 3312 ms |
| T1 | 3313 ms |
| Measured response (T1 − T0) | **1 ms** |
| Acceptance limit | ≤ 9 ms |
| Timer resolution | 1 ms (software tick) |
| Valid PASS count | 1 |
| FAIL count | 0 |
| INVALID count | 0 |

This is evidence from one reproduced hardware run. The 1 ms value is **software shutdown-command acceptance** after the timeout was detected. It is not the communication-loss-to-shutdown latency (which includes the 1000 ms timeout), not MOSFET switching or physical current decay, and not a worst-case bound. The simulator has no energized power stage. The historical 10/10 result (November 2026) is owner-reported; its individual trial records were not archived.

See the [historical FI-04 test report](../docs/evidence/FI04_TEST_REPORT.md) for the original software test scope and acceptance conditions.

## 6. Linux Host / SIL Regression

![Linux host and SIL regression results](08_Linux_SIL_Test_Results.png)

A fresh out-of-tree Debug build and CTest regression were performed under WSL2 against the release working tree at commit `c0db265`.

| Metric | Result |
|---|---:|
| Registered tests | 30 |
| Passed | **29** |
| Failed | **0** |
| Skipped | **1** (`linux_sil_vcan`) |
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
| [12_CAN_Message_Period_Analysis.png](12_CAN_Message_Period_Analysis.png) | BCL and CCS periods over the full capture (derived from the CSV) |
| [12_BCL_Message_Period.png](12_BCL_Message_Period.png) | Earlier BCL plot of the first four intervals; superseded by the full-capture plot |
| [DEMO_SHA256.txt](DEMO_SHA256.txt) | SHA-256 checksums of the files in this directory |

## 8. Conclusion & Limitations

The capture shows a complete charging communication sequence between the two nodes: handshake, identification and parameter exchange over the transport protocol, periodic charging messages and the normal termination-message exchange. FI-04 was reproduced once on hardware, and the executed host regression passed.

Remaining limitations:

- The internal END state of both MCUs was not recorded during the capture.
- Payloads were checked against the implementation's reference frames, not exhaustively against the full standard.
- The timing figures describe one captured session.
- The SocketCAN test was skipped.
- There is no physical power-stage validation.
- The December reproduction does not independently establish the historical ten-run FI-04 result.
- Architecture illustrations explain the design; they are not measurement evidence.

[Return to the project README](../README.md)
