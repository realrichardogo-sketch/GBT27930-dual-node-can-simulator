# GB/T 27930-2023 Dual-Node CAN Charging Simulator (STM32G474 + STM32F103)

A two-board CAN simulator for a **core subset of GB/T 27930-2023 System A**, the communication protocol
between an off-board conductive DC charger and an electric vehicle. One STM32 board acts as the charger
and the other as the vehicle. Both run the same portable C99 protocol core, which is also built and
tested on Linux with unit tests, software-in-the-loop (SIL) sessions and fault-injection tests.

**[Hardware demonstration video](Demo_and_Results/09_Hardware_Demonstration.mp4)** ·
**[Full demonstration and validation report](Demo_and_Results/README.md)**

> **Status: CONDITIONAL PASS.** This is a portfolio simulator. It is not a certified,
> standard-conformant or production charging system, and it controls no power stage.

## 1. Project Overview

- **Charger node:** NUCLEO-G474RE, FDCAN1 in Classical CAN mode, source address `0x56`.
- **Vehicle node:** STM32F103ZET6 board ("F103 B"), bxCAN1, source address `0xF4`.
- **Protocol core:** one portable C99 code base shared by both boards and the Linux host build. It
  contains the 29-bit identifier and codec layer, a J1939-style transport protocol, the charger and
  vehicle state machines, the protocol timeouts and a safety module.
- **Hardware abstraction:** one HAL contract with STM32G4 FDCAN, STM32F1 bxCAN, Linux SocketCAN and
  fake-HAL implementations.
- **Validation:** hardware CAN capture with a logic analyzer, an on-target fault-injection test (FI-04)
  and a host regression suite with SIL sessions.

## 2. Key Engineering Results

| Metric | Result |
|---|---|
| Hardware platform | STM32G474RE (charger) + STM32F103ZET6 (vehicle) |
| Communication | Classical CAN, 250 kbit/s, 29-bit identifiers |
| Protocol core | Portable C99, no dynamic memory, no writable static state |
| Captured CAN frames | 171, an ACK observed for every frame |
| Completed TP transfers on hardware | 11 (BRM × 1, BCP × 1, BCS × 9), no aborts |
| Average BCL / CCS period | 49.978 ms / 49.978 ms (target 50 ms, 40 intervals each) |
| BCL communication timeout (TO-14) | 1000 ms |
| Observed shutdown-command acceptance (FI-04) | 1 ms, software-timed (limit ≤ 9 ms) |
| Host regression | 30 tests: 29 passed, 0 failed, 1 skipped |
| ARMCC builds (both boards) | 0 errors, 0 warnings (owner-reported) |

## 3. System Architecture

![System architecture](Demo_and_Results/10_Architecture.png)

```
  NUCLEO-G474RE  (charger, SA 0x56)              STM32F103ZET6 board "F103 B" (vehicle, SA 0xF4)
  FDCAN1 classic, 250 kbit/s                     bxCAN1, 250 kbit/s
  PA12/PA11 ──> PD1050S on board "F103 A"        PB9/PB8 ──> on-board PD1050S
                 (transceiver carrier only)
                        │                                     │
                        └──────── CANH / CANL, 2 × 120 Ω ─────┘
```

- CAN 2.0B, 29-bit identifiers, 250 kbit/s. Sample points are 88.2 % on the G474 and 87.5 % on the F103.
- **F103 A** only provides the CAN transceiver for the G474. Its MCU is held in reset; it is not a
  third protocol node.
- The output stage is simulated in software (`sim_plant`). There is no power electronics and no
  current measurement.

Details: [`docs/hardware/HARDWARE_TOPOLOGY.md`](docs/hardware/HARDWARE_TOPOLOGY.md).

## 4. Hardware Demonstration

![Physical hardware setup](Demo_and_Results/00_Connection.png)

[Watch or download the hardware demonstration (MP4)](Demo_and_Results/09_Hardware_Demonstration.mp4)

The December 2026 bench run was captured with a logic analyzer on the G474 TXD/RXD logic signals
(24 MS/s, Logic 2 CAN decoder). Raw evidence: [Logic 2 session](Demo_and_Results/06_CAN_Communication.sal),
[decoded CSV](Demo_and_Results/07_CAN_Decoded_Data.csv), [checksums](Demo_and_Results/DEMO_SHA256.txt).

## 5. CAN Protocol Validation

![BCL charging demand](Demo_and_Results/04_CAN_BCL_Charging_Demand.png)

The capture contains a complete charging communication sequence:

| Phase | Charger (G474) → Vehicle | Vehicle (F103 B) → Charger | First observed (s) |
|---|---|---|---:|
| Handshake | CHM `0x1826F456` | BHM `0x182756F4` | 5.477 |
| Identification | CRM `0x1801F456` | BRM over TP (49 B) | 5.478 |
| Parameters | CML `0x1808F456` | BCP over TP (13 B) | 5.728 |
| Ready | CRO `0x100AF456` | BRO `0x100956F4` | 5.741 |
| Charging | CCS `0x1812F456` (41 frames) | BCL `0x181056F4` (41), BCS over TP (9), BSM (8) | 6.240 |
| Normal termination | CST, CSD (8 frames) | BST (SOC target reached), BSD | 8.241 |

- **Transport protocol:** all 11 transfers complete with RTS → CTS → DT → EOM_ACK, consistent
  PGN, size and packet count, sequence numbers without gaps or duplicates, and no aborts. All
  TP.CM frames match the implementation's reference sequence in
  [`docs/hardware/TP_SESSION_FLOW.md`](docs/hardware/TP_SESSION_FLOW.md) byte for byte.
- **Termination:** the normal termination-message exchange is observed on the bus. The internal END
  state of both MCUs was not recorded during this capture.
- **Timing:** BCL and CCS periods over the full capture:

| Metric | BCL | CCS |
|---|---:|---:|
| Frames / intervals | 41 / 40 | 41 / 40 |
| Average period | 49.978 ms | 49.978 ms |
| Minimum / maximum | 48.988 / 50.032 ms | 48.575 / 50.431 ms |
| Maximum deviation from 50 ms | 1.012 ms | 1.425 ms |

![BCL and CCS message period analysis](Demo_and_Results/12_CAN_Message_Period_Analysis.png)

These figures describe one captured session, not a worst-case real-time guarantee. The frame-level
tables (session sequence, a complete BCS transfer) are in
[Demo_and_Results/README.md §4](Demo_and_Results/README.md#4-can-communication-verification).

## 6. Fault Injection and Safety Response

![FI-04 hardware reproduction](Demo_and_Results/01_FI04_Hardware_Reproduction_PASS.png)

**FI-04 (communication loss during charging):** the vehicle node is held in reset while charging. The
charger detects the missing BCL after the 1000 ms timeout (TO-14), disables and latches the output
command, sends CEM and exits.

- On-target instrumentation measures the time from the reference pass start to acceptance of the
  disabled output command by the output sink, with a 1 ms software tick. The pass limit is ≤ 9 ms.
- **December 2026 reproduction:** one valid hardware run, 1 ms (PASS 1 / FAIL 0 / INVALID 0).
- **November 2026:** 10/10 hardware trials passed with a maximum of 1 ms (owner-reported; individual
  trial records were not archived).

The 1 ms value is software command acceptance after the timeout was detected. It is not the total
communication-loss-to-shutdown latency, not a physical power or current shutdown time, and not a
worst-case bound.

**Safety design:**
- A protocol timeout, a received peer error message (BEM/CEM), an RX overflow, a stop request or a sink
  refusal while charging calls `gbt_safety_disable`. This latches an output inhibit and commands zero
  output.
- The resulting CEM/CST frames are sent only after the output command has been accepted (output first,
  then the message).
- **TX gate:** while an output command is pending, no further protocol frame is sent.

## 7. Software Architecture

```
 Board application (CubeMX USER CODE: init, main loop, debugger Watch variables)
 └─ Integration layer  app/gbt_integration.c   ← the only caller of the HAL
      loop pass: RX overflow check → up to 16 RX frames → protocol tick → apply output → send
    ├─ Protocol core (protocol/, common/)       pure C99, no HAL includes
    │    codec · 29-bit IDs · transport protocol · charger/vehicle state machines · safety · timers
    └─ HAL contract  hal/hal.h
         ports/stm32/g474 (FDCAN) · ports/stm32/f103 (bxCAN) · host/ports/linux (SocketCAN) · fake HAL
```

- **Portable protocol core in pure C99.** No dynamic memory, no blocking calls, no writable static
  state, no platform headers. These rules are enforced by CTest checks and cross-compiled for Cortex-M.
- **One HAL contract** ([`hal.h`](source/Project1_SharedCore/hal/hal.h)) with four implementations.
- **J1939-style transport protocol** (RTS/CTS/DT/EOM_ACK, abort, T1–T4 waits) for BRM, BCP and BCS.
- **Charger and vehicle state machines** with the protocol timeouts TO-01 … TO-25.
- **Interrupts:** the CAN RX interrupt only validates frames and copies them into a single-producer/
  single-consumer queue. All protocol work runs in the main loop. The queue is stress-tested with
  signals on Linux and checked with ASan/UBSan.

The project implements a reduced ("lean") message set, not the full standard. Values that the
standard text available to the project could not confirm are listed as provisional in
[`docs/design/PROVISIONAL_PARAMETERS.md`](docs/design/PROVISIONAL_PARAMETERS.md).
Details: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), including step codes, timers, interrupt
priorities and the stack estimate.

## 8. Build and Test

### Linux / WSL host tests

Requirements: `gcc`, `cmake` ≥ 3.16, and optionally `arm-none-eabi-gcc` (for the cross-compile
checks). Use a Linux, macOS or WSL checkout so that the `host/` symlinks work.

```sh
sh scripts/run_host_checks.sh     # symlinks, host build, ctest, GCC board compile, Keil file references
```

Manual equivalent:

```sh
cmake -S host -B build/host && cmake --build build/host
(cd build/host && ctest --output-on-failure)
```

The two-process SocketCAN test `linux_sil_vcan` needs a `vcan0` interface. Without it, the test
reports **Not Run**, never Pass:

```sh
sudo ip link add vcan0 type vcan && sudo ip link set vcan0 up
```

![Linux regression results](Demo_and_Results/08_Linux_SIL_Test_Results.png)

December 2026 run: 30 registered tests, 29 passed, 0 failed, 1 skipped (`linux_sil_vcan`)
([CTest log](Demo_and_Results/09_CTest_Results.txt)). The SIL session test runs 1087 checks, the G474 and
F103 port session tests 297 and 439, all with 0 failures.

### STM32 firmware (Windows, Keil MDK)

Open `source/Project1_G474/MDK-ARM/Project1_G474.uvprojx` and
`source/Project1_F103B_Receiver_CubeMX/MDK-ARM/Project1_F103.uvprojx` in µVision and run *Rebuild all*.
The toolchain used was ARMCC V5.06 update 7 (build 960). [`scripts/keil_rebuild.ps1`](scripts/keil_rebuild.ps1)
is a build-only command-line helper; it has not been run itself.

Bench procedures (start order, flashing, debugger Watch variables) are in [`docs/hardware/`](docs/hardware).

## 9. Repository Structure

| Path | Content |
|---|---|
| [`source/Project1_SharedCore/`](source/Project1_SharedCore) | protocol core, HAL contract, integration layer, STM32 ports, SPSC queue: **the single copy** used by both boards and the host |
| [`source/Project1_G474/`](source/Project1_G474) | charger firmware: STM32CubeMX project (`.ioc`) and Keil MDK project (`MDK-ARM/`) |
| [`source/Project1_F103B_Receiver_CubeMX/`](source/Project1_F103B_Receiver_CubeMX) | vehicle firmware: STM32CubeMX and Keil MDK project |
| [`host/`](host) | Linux CMake harness: unit tests, SIL, port tests against FDCAN/bxCAN fakes, SocketCAN nodes. The shared-core files here are **symlinks** into `source/`. |
| [`scripts/`](scripts) | one-command host checks, GCC board compile, Keil reference check, ARMCC rebuild helper, stack call-graph tool |
| [`docs/`](docs) | architecture, verification, open issues, provenance, hardware procedures, design records, selected evidence |
| [`Demo_and_Results/`](Demo_and_Results) | hardware demonstration, CAN capture, FI-04 reproduction, regression logs and evidence checksums |

The vendor `Drivers/` folders contain only the STM32 HAL, BSP and CMSIS parts that the projects use.
Their license files are kept (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).

## 10. Verification Status and Known Limitations

**Original lean acceptance checks** (wording from [`docs/design/PROJECT_PLAN.md`](docs/design/PROJECT_PLAN.md)):

| # | Check | Status |
|---|---|---|
| 1 | Full session on both boards with no error messages | **Partial.** The captured sequence covers handshake, charging and the normal termination-message exchange; internal END-state confirmation on both MCUs was not recorded. |
| 2 | Captured identifiers and bytes match the tables by hand check | **Partial.** Identifiers and payloads are captured and decoded; TP frames match the implementation's reference bytes. Exhaustive byte-level validation against the full specification is not complete. |
| 3 | BRM, BCP and BCS over TP on hardware | **Pass (observed transfers).** 11 completed transfers (BRM 1, BCP 1, BCS 9), verified frame by frame from the capture. This is not a full protocol-conformance verdict. |
| 4 | BCL and CCS timeouts produce their error message and a safe state in SIL | **Met** |
| 5 | Output command reaches 0 within 10 ms, in SIL and on a logic analyzer | **Met in SIL**; on hardware 1 ms by software timing; **logic analyzer not used for this measurement** (accepted substitution) |
| 6 | One command builds all three targets and runs the tests | **Not met as written** (the ARMCC build is a separate Windows step) |

**Overall: CONDITIONAL PASS.**

**Known limitations:**
- **CAN bus-off** is detected but neither inhibited nor recovered. The output is disabled only by the
  protocol timeout, about 1 s later (a stretch item in the lean plan).
- No physical power stage and no physical shutdown or current measurement; no certification or full
  standard-conformance claim.
- The historical ten-run FI-04 result is owner-reported; only one December run is documented with a
  debugger screenshot. No Flash readback comparison exists.
- The hardware-tested F103 build used a Windows copy of `Project1_F103.uvprojx` that differs slightly from
  the one here (OI-02).
- Stack usage is a static estimate (F103 ≈ 652 B, G474 ≈ 800 B of 1024 B); no runtime measurement.
- Several protocol parameters are provisional; SAE J1939-21 was not available to the project.

Full detail: [`docs/VERIFICATION.md`](docs/VERIFICATION.md) and [`docs/OPEN_ISSUES.md`](docs/OPEN_ISSUES.md).

## 11. Additional Documentation

| Document | Content |
|---|---|
| [Demo_and_Results/README.md](Demo_and_Results/README.md) | December 2026 hardware demonstration, CAN analysis, FI-04 reproduction, regression |
| [docs/VERIFICATION.md](docs/VERIFICATION.md) | All verification results with evidence labels |
| [docs/OPEN_ISSUES.md](docs/OPEN_ISSUES.md) | Open issues and accepted limitations |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Software architecture, step codes, timers, stack estimate |
| [docs/PROJECT_JOURNEY.md](docs/PROJECT_JOURNEY.md) | Development history from STEP 00 to STEP 07 |
| [docs/PROVENANCE.md](docs/PROVENANCE.md) | Source and build traceability: the firmware source here is byte-identical to the hardware-tested source |
| [docs/hardware/](docs/hardware) | Topology, bench procedures, Watch variables, TP session flow |
| [docs/evidence/](docs/evidence) | Selected STEP 07 / FI-04 records |

## 12. License

No open-source license has been chosen for the project's own code. All rights reserved by the
author unless a license file is added later. Third-party components keep their own licenses: see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
