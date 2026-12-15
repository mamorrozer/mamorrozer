<p align="center">
  <img src="assets/profile-banner.svg" alt="Embedded systems · Real-time · Linux · Edge AI" width="100%">
</p>

<h1 align="center">Hi, I'm <code>mamorrozer</code> 👋</h1>

<p align="center">
  <strong>Embedded Systems &amp; Reliability Engineer</strong><br>
  Embedded Linux Hardening &amp; OTA · Dual-MCU RTOS Simulation · Offline-First AI Diagnostics (MCP) · C++17 Edge Vision · C/C++ Security Auditing
</p>

> Every repository below ships reproducible verification gates (ASan/UBSan, `gcov`, QEMU, static analysis, or E2E simulation) and explicitly separates **software/simulation-verified facts** from **unverified physical hardware boundaries**.

---

## Portfolio Index

| Domain | Repository | Release | Focus |
|---|---|---|---|
| **Embedded Linux** | [`edge-gateway-assurance`](https://github.com/mamorrozer/edge-gateway-assurance) | `v0.3.0` | C11 Modbus RTU/TCP runtime, FaultLab, rootless `ext4` audit, A/B OTA sim |
| **Embedded Linux** | [`edge-ipc-bus`](https://github.com/mamorrozer/edge-ipc-bus) | `v0.1.0` | C++17 `epoll` + `memfd` zero-copy IPC bus & RPC broker, lock-free SHM, orphan recovery |
| **ARM64 Kernel & OTA** | [`arm64-edge-os-lab`](https://github.com/mamorrozer/arm64-edge-os-lab) | `v0.1.0` | Linux 6.12.27 QEMU `aarch64` GPT A/B OTA rollback, GDB RSP, core dump, `mini-strace` |
| **Embedded AI (MCP)** | [`embedded-hil-mcp`](https://github.com/mamorrozer/embedded-hil-mcp) | `v0.3.0` | Safe-by-default MCP server (`20` tools, `3` prompts): SVD, HardFault/ELF/SWO, CAN/Modbus |
| **Diagnostics Workbench** | [`dsh-embedded-hil`](https://github.com/mamorrozer/dsh-embedded-hil) | `v0.1.0` | React/TypeScript workbench wrapping `embedded-hil-mcp` over fail-closed stdio JSON-RPC |
| **Dual-MCU RTOS Sim** | [`rtos-dual-mcu-sim`](https://github.com/mamorrozer/rtos-dual-mcu-sim) | `v0.1.0` | Zero-`malloc` C11 `proto_core`, STM32F407 FreeRTOS + ESP32-S3 ESP-IDF + 3-node E2E |
| **C++17 Edge Vision** | [`edge-vision-rtsp-cpp`](https://github.com/mamorrozer/edge-vision-rtsp-cpp) | `v0.1.0` | ONNX Runtime YOLO11n FP32/INT8 QDQ + 3-thread decoupled FFmpeg RTSP pipeline |

---

## 1. 嵌入式 Linux 与 ARM64 系统工程 · Embedded Linux & ARM64 OS

### [`edge-gateway-assurance`](https://github.com/mamorrozer/edge-gateway-assurance) (`v0.3.0`)
Strict C11/POSIX Modbus RTU/TCP gateway runtime paired with a programmable FaultLab, rootless `ext4` hardening, A/B OTA rollback simulator, and frozen CI evidence pipeline.
- **C11 Gateway & Runtime**: `CLOCK_MONOTONIC` RTU Bus Coordinator FSM, 16-slave circuit-breaker scheduler, Prometheus text exporter, `SIGTERM` graceful shutdown, `sd_notify` watchdog, `flock`, and `fsync` + atomic `rename` state persistence.
- **Measured Software Evidence** (`evidence/latest/summary.json`, WSL2 Ubuntu 22.04):
  - **5/5** CTest suites (including **500k** structure-aware Modbus RTU parser fuzz iterations)
  - **TCP 14/14** & **Linux PTY 14/14** negative fault-injection matrices with recovery, deterministic capture-replay SHA-256 parity, and **8-client / 160-poll** concurrency stress
  - **0** ASan/LSan/UBSan findings, **0/0/0** `cppcheck`, **0** `gcc -fanalyzer` warnings, **93.4%** line / **79.51%** branch coverage (`gcov -j -b`)
  - Rootless `debugfs` `ext4` audit (**5 → 0** findings across 7 rules `R01..R07` + live log rotation) & **5/5** A/B OTA rollback scenarios
- **Boundary**: Pure WSL2/Linux userspace & PTY simulation; physical RS-485 DE/RE timing, target ARM64 kernel boot, U-Boot integration, and physical flash power-cut FTL behavior are not tested on board.

### [`arm64-edge-os-lab`](https://github.com/mamorrozer/arm64-edge-os-lab) (`v0.1.0`)
End-to-end **ARM64 Embedded Linux System Hardening, Real GPT Dual-Slot A/B OTA with True-Reboot Rollback, and Kernel/Runtime Observability** running on `aarch64` Linux 6.12.27 under `qemu-system-aarch64` (`-machine virt`).
- **Measured QEMU & Cross-Build Evidence** (`docs/EVIDENCE_REPORT.md`):
  - **6/6** Host C11 CTest suites, **4** cross-compiled `aarch64` ELF binaries (`aarch64-buildroot-linux-gnu-gcc 13.4.0`, static `bootselect`), and **6/7 → 0/7** `debugfs` `ext4` hardening audit
  - **12/12** M1 real QEMU boot & service checks; **5/5** M2 real GPT dual-slot A/B OTA E2E scenarios (`S1` upgrade + commit, `S2` forged-HMAC/bit-flip rejection, `S3` 3 real `reboot -f` cycles + auto-rollback, `S4` `SIGKILL` orphan recovery, `S5` unhardened image rejection)
  - **2/2** Kernel GDB RSP breakpoint & panic experiments (`ksys_sync` unwind + `panic()` `x0` capture), `SIG11` ELF64 core dump symbolization (`5` frames), and `mini-strace` (`ptrace(PTRACE_SYSCALL)`, `38` syscalls / `18` unique)
- **Boundary**: Verified under `qemu-system-aarch64` (`-machine virt`) virtual GPT disk; physical ARM64 SBC/SoC bring-up, vendor U-Boot SPL, and eMMC/flash power-cut behavior remain outside scope.

### [`edge-ipc-bus`](https://github.com/mamorrozer/edge-ipc-bus) (`v0.1.0`)
High-performance **C++17** embedded Linux zero-copy IPC bus & unary RPC broker built on `epoll` (`EPOLLET`), `SCM_RIGHTS` `memfd` zero-copy pools, lock-free SHM rings, and `SIGKILL` orphan recovery.
- **Core Architecture**: Non-blocking `EventLoop` (`eventfd` / `timerfd` / `signalfd` + hashed `TimerWheel`), `SO_PEERCRED`-verified UDS & TCP broker with topic wildcard routing, bounded slow-consumer backpressure (`kDropOldest` / `kDisconnect`), and `/metrics` Prometheus exporter.
- **Measured Software Evidence** (`evidence/latest/summary.json`, WSL2 Ubuntu 22.04):
  - **5/5** Release & ASan+UBSan CTest suites + **4/4** TSan (`tsan_safe`) suites passing
  - **4/4** Multi-process chaos scenarios (`concurrent_storm` 8 workers, `slow_consumer_backpressure`, `sigkill_shm_orphan_and_fd_leak` `11 → 11` open fds / `36` orphans reclaimed, `sigterm_graceful_shutdown` `10.15 ms`)
  - **1 MiB Benchmark (`memfd_zerocopy` vs `uds_copy`)**: `266,076 MB/s` vs `448.66 MB/s`, `p50` `52.35 µs` vs `263.96 ms`
- **Boundary**: Verified in WSL2/Linux userspace & GitHub Actions CI (`g++` / `clang++`); physical embedded ARM64 target boards are not tested.

---

## 2. 嵌入式 AI 诊断工具链 · Embedded AI Diagnostics Toolchain (MCP)

### [`embedded-hil-mcp`](https://github.com/mamorrozer/embedded-hil-mcp) (`v0.3.0`)
Safe-by-default, offline-first Model Context Protocol (MCP) server (`20` tools, `3` prompts) that eliminates register hallucinations and crash-triage guesswork while keeping physical hardware **default-denied**.
- **Core Capabilities**:
  - **CMSIS-SVD 1.3**: Multi-hop & forward-ref `derivedFrom`, nested `<cluster>`, `<dim>` expansion, bitfield decode/encode, and $O(\log N)$ `bisect_right` MMIO reverse lookup (`BFAR` → peripheral register).
  - **Crash, Memory & Trace Triage**: Cortex-M `CFSR`/`HFSR`/`EXC_RETURN` decoder, pure-Python LRU-cached ELF/DWARF resolver, GNU `ld` `.map` LMA+VMA budget & ELF symbol diffing, FreeRTOS stack/priority-inversion analyzer, and CoreSight ITM/DWT SWO binary trace decoder.
  - **Bus & Security Gate**: Offline CAN 2.0 / CAN-FD / CANopen / SocketCAN fault decoder, virtual 7-mode Modbus RTU simulator (`in_memory` / `127.0.0.1:0`), fail-closed `PolicyStore`, symlink/ADS/reparse-safe `PathGuard`, sliding-window rate limiter, and out-of-band single-use HMAC `ApprovalAuthority`.
- **Measured Verification**: `ruff`, `mypy`, `61` collected pytest cases (real stdio E2E included) across Linux & Windows (Python 3.10–3.12).
- **Boundary**: Offline fixtures & loopback TCP only; live SWD/JTAG probes (pyOCD/OpenOCD), real COM ports, SocketCAN hardware, and IAR/Keil `.map` dialects are outside current scope.

### [`dsh-embedded-hil`](https://github.com/mamorrozer/dsh-embedded-hil) (`v0.1.0`)
Visual embedded AI diagnostics workbench plugin for DeepSeek Harness (DSH) wrapping `embedded-hil-mcp` over a fail-closed `stdio` JSON-RPC bridge.
- **4-Layer Defense-in-Depth**: `hil_hardware_action` is omitted from DSH `ToolRuntime`, rejected by Zod gateway schemas, blocked pre-spawn by `PolicyGuard` (`E_HARDWARE_MUTATION_FORBIDDEN`), and enforced again by the Python `SecurityGate`.
- **Interactive Views**: CMSIS-SVD 32-bit bitfield grid (`Δ RESET`), HardFault → 1-click SVD `BFAR` drilldown, GNU `.map` / ELF diff budgets, SVG CAN/Modbus anomaly timeline, and live Agent/User audit activity.
- **Boundary**: Verified via unit tests, DSH Cordis/Typert/Gateway in-memory compatibility suite, standalone HTTP preview smoke test, and live stdio integration against `embedded-hil-mcp` v0.3.0; live rendering inside the running DSH Desktop/Web GUI shell requires manual confirmation.

---

## 3. 双 MCU RTOS 仿真与 C++17 边缘视觉 · Dual-MCU RTOS & C++17 Edge Vision

### [`rtos-dual-mcu-sim`](https://github.com/mamorrozer/rtos-dual-mcu-sim) (`v0.1.0`)
Zero-`malloc` C11 shared framing, sequence-tracking, and replay state-machine core (`proto_core`) driving STM32F407VET6 (FreeRTOS V10.3.1) + ESP32-S3 N16R8 (ESP-IDF v5.4) firmware skeletons and a 3-node software E2E simulator.
- **Measured Verification**:
  - **0** `malloc`/`calloc`/`realloc`/`free` symbols in `libproto_core.a` & `libesp_bridge_logic.a` (`nm -u` CI gate)
  - **5/5** ASan+UBSan C11 unit tests, **86.82%** (`830/956` lines) `gcov` coverage across core modules, and **6/6** standalone E2E fault-injection scenarios (+1 conditional `v3.2` cross-check) against a local TCP MQTT 3.1.1 broker (including out-of-order/dup `PUBACK` and mid-drain link drops)
  - Cross-compiled (`-Wall -Wextra -Werror`) with `arm-none-eabi-gcc 13.3.1` (F407 `HardFault_Handler` verified in `.map`) and locally built with ESP-IDF v5.4 (`esp32s3_telemetry_bridge.bin` = `906,296 B`)
- **Boundary**: No physical STM32F407 / ESP32-S3 boards, I2C sensors (AHT20/BMP280/SSD1306), physical UART wiring, or live Wi-Fi/MQTT broker run yet; GitHub CI compiles F407 modules against `ci_stubs` and runs config audit on ESP32-S3.

### [`edge-vision-rtsp-cpp`](https://github.com/mamorrozer/edge-vision-rtsp-cpp) (`v0.1.0`)
Production-oriented **C++17** edge-vision pipeline featuring **ONNX Runtime** YOLO11n inference, **FP32 vs INT8 (Static QDQ)** quantization, **per-stage latency profiling**, and a **3-thread decoupled FFmpeg RTSP/H.264 pull → infer → HUD overlay → RTSP push** pipeline with bounded drop-oldest anti-backpressure (`capacity = 2`).
- **Measured Benchmarks** (`evidence/latest/summary.json`, WSL2 x86_64):
  - **C++/Python Alignment**: `IoU = 0.997109` across 183 matched pairs (`100` real images); 99-image F1 diff `0.001155`
  - **FP32 → INT8 QDQ**: Model size `10.48 MB → 2.99 MB` (**3.503x smaller**); 1-thread throughput `62.17 → 125.70 FPS` (**2.02x**, `-21.4%` RSS); 4-thread `103.99 → 153.60 FPS` (**1.48x**, `-21.2%` RSS)
  - **RTSP Loopback & Resilience**: MediaMTX H.264 loopback `107/107` frames (`0.0` drop rate), reconnect recovery, `FailedPermanent` policy, live `SIGTERM` `stop()` latency `65.02 ms`, and **5/5** Release + **5/5** ASan/UBSan CTest suites passing
- **Boundary**: Verified on WSL2 x86_64 with MediaMTX loopback; physical cameras, NPU/SoC (K230/RK3588), and physical ARM64 board execution are not verified.

---

## 4. 开源安全审计 · Open-Source Embedded Security Audit

Coverage-guided GCC `trace-pc` + ASan/UBSan fuzzing audit targeting foundational C libraries in embedded stacks:
- **`DaveGamble/cJSON`** (`6d9f2443ab`, baseline **22/22** CTest PASS):
  - **PR-01 Candidate (Critical)**: `sort_object()` / `sort_list()` leaves `object->child->prev` pointing to an interior node or `NULL`, causing a **heap-use-after-free write** in `suffix_object()` after `cJSON_DeleteItemFromObject()` + `cJSON_AddItemToObject()` (or silent item drop/leak).
  - **PR-02 Candidate (High, follow-up to `#1065`)**: `merge_patch()` **heap-use-after-free read** when `patch` is an object subtree of `target` (or `target == patch`), bypassing the non-object guard added in `#1065`.
  - Combined branch verified with **279,539** ASan+UBSan+LSan fuzzer execs (**0** crashes/leaks) alongside **555,921** core parser fuzz execs (**0** crashes).
- **`stephane/libmodbus`** (`v3.2.0` / `a9b025d122`): `make check` PASS under ASan+UBSan; **478,780** `socketpair` fuzz execs across `reply`, `wire`, and `api` harnesses with **0** memory-safety crashes.
- **`c-ares/c-ares`** (`065a3da8`, `arestest` **1491/1491** PASS under `RelWithDebInfo` & `ASan+UBSan+LSan`):
  - **PR-06 (`fix/end-query-oom-leak-strand`)**: Fixed `dnsrec` memory leak and stranded queries on `ARES_ENOMEM` inside `ares_append_requeue_int()` / `end_query()` (`LibraryTest.EndQueryOomDoesNotLeakOrStrand`).
  - **PR-07 (`fix/timeout-int-overflow`)**: Prevented 32-bit `valint * 1000` overflow in `ares_sysconfig_files.c` and `int` overflow in `epoll_wait()` / `poll()` (`LibraryTest.EnvInitBogusTimeout`).

---

## 5. 硬件与竞赛实机项目 · Hardware & Competition Showcases

- [**`f407-freertos-esp32-telemetry`**](https://github.com/mamorrozer/f407-freertos-esp32-telemetry): STM32F407 (FreeRTOS) + ESP32-S3 (ESP-IDF) dual-board sensor telemetry (`BMP280`/`AHT20`, TFT, UART binary/text CRC16, MQTT).
- [**`k230-steel-ball-vision`**](https://github.com/mamorrozer/k230-steel-ball-vision): CanMV K230 fixed-input YOLO deployment (~28 FPS at 352×192 / ~20 FPS at 512×288) and control-handoff calibration.
- [**`mspm0-h-contest-showcase`**](https://github.com/mamorrozer/mspm0-h-contest-showcase): 2026 NUEDC Guangdong Provincial 3rd Prize — TI MSPM0G3507 control architecture, 8-channel line tracking, vision coordination, and safety stop state machine.
