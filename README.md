![mamorrozer — Embedded Systems · Firmware, Linux and Edge Vision](assets/systems.svg)

我用 **C / C++** 做嵌入式开发。电赛里，我负责让循迹底盘、视觉板和步进摆杆协同工作。现在我也在 Linux 上做设备通信、进程间传输和系统升级。

**[车载控制](https://github.com/mamorrozer/mspm0-h-contest-showcase#readme) · [双板遥测](https://github.com/mamorrozer/f407-freertos-esp32-telemetry#readme) · [ARM64 Linux](https://github.com/mamorrozer/arm64-edge-os-lab#readme) · [边缘视觉](https://github.com/mamorrozer/edge-vision-rtsp-cpp#readme) · [AgentHub](https://github.com/mamorrozer/AgentHub#readme)**

## 车载平衡滚球系统

**2026 全国大学生电子设计竞赛 · H 题 · 广东赛区三等奖**　[项目展示 ↗](https://github.com/mamorrozer/mspm0-h-contest-showcase)

小车要沿着赛道行驶，同时调整摆杆上的钢球位置。我负责 MSPM0G3507 主控软件的模块划分、状态切换和停车逻辑，调试八路红外循迹、终点制动与步进摆杆，并联调 K230 视觉板、AXIS6 和蓝牙回传。

视觉部分最关键的选择是输入尺寸。[K230 板端测试](https://github.com/mamorrozer/k230-steel-ball-vision)中，352 × 192 模型带本地显示约 **28 FPS**，512 × 288 约 **20 FPS**。前者优先供控制端联调，后者用于核对识别细节。检测框还要投影到管轴上，才能得到控制端需要的位置和速度。

## 双 MCU 环境遥测

[![从 BMP280 和 AHT20，经 STM32F407、ESP32-S3 到 MQTT 的遥测链路](assets/telemetry.svg)](https://github.com/mamorrozer/f407-freertos-esp32-telemetry)

**[STM32F407 × ESP32-S3](https://github.com/mamorrozer/f407-freertos-esp32-telemetry)**　F407 周期采集温度、湿度和气压。FreeRTOS 队列把同一份读数分给 TFT 和串口任务，ESP32-S3 解析带 CRC 的串口帧，再通过 Wi-Fi 上报 MQTT。采集与联网分开，调试时可以沿着数据流逐段定位问题。

**[协议回放与故障注入](https://github.com/mamorrozer/rtos-dual-mcu-sim)**　协议核心是一个不依赖动态内存分配的 C11 库，负责编解码、序号跟踪和回放。三节点仿真接入本地 MQTT 服务，覆盖重复确认、乱序确认和补发途中断线等场景。主机端协议核心的行覆盖率为 **86.82%**。

## Embedded Linux 与边缘视觉

**[Modbus 工业网关](https://github.com/mamorrozer/edge-gateway-assurance)**　用 C11 实现 RTU 和 TCP 轮询，为每个从站单独记录失败与恢复状态。一台设备迟迟不响应时，调度器可以继续服务其他设备。WSL2 下 TCP 和伪终端各通过 **14 项故障测试**，并核对了录制数据的回放结果。[测试记录](https://github.com/mamorrozer/edge-gateway-assurance/blob/23a565eb2663f163ab3c830825cee06d22679659/evidence/latest/summary.json)

**[ARM64 系统与 A/B 升级](https://github.com/mamorrozer/arm64-edge-os-lab)**　在 QEMU 里启动 ARM64 Linux，用 GPT 双分区验证升级、提交与回滚。让新系统连续启动失败，经过三轮重启观察是否切回旧分区。另用 GDB 跟踪内核现场，从 core dump 还原用户态调用栈。[12 项启动检查与 5 项升级实验](https://github.com/mamorrozer/arm64-edge-os-lab/blob/7a9dc28db90d265170e996cacc41ef1fea6dd92c/evidence/latest/summary.json)

### 两组性能对比

![WSL2 上 4 KiB 消息的 IPC 吞吐量从 307.12 到 803.38 MB/s。单线程模型推理从 55.38 到 112.15 FPS。](assets/benchmarks.svg)

**[C++17 进程通信总线](https://github.com/mamorrozer/edge-ipc-bus)**　用 epoll 管理事件，通过 memfd 共享数据。在同一台 WSL2 主机上连续发送 1,000 条 4 KiB 消息，共享内存路径的吞吐量约为 UDS 拷贝路径的 **2.62 倍**。在进程突然退出的实验中，系统回收了 36 个遗留对象，打开的文件描述符回到原来的 11 个。[基准与恢复实验](https://github.com/mamorrozer/edge-ipc-bus/blob/da501cfac4922366c6a94269397ef908e0306f6a/evidence/latest/summary.json)

**[C++ 边缘视觉流水线](https://github.com/mamorrozer/edge-vision-rtsp-cpp)**　用 FFmpeg 拉取 RTSP 视频，把解码、推理和推流分到不同线程。钢球检测模型在 WSL2 x86-64 上单线程各跑 200 次，INT8 推理吞吐量约为 FP32 的 **2.03 倍**。图中数字只对应模型推理，K230 实测帧率见上方电赛项目。[量化与回环记录](https://github.com/mamorrozer/edge-vision-rtsp-cpp/blob/b7474e959331e342ee86e7dfebb539cf50ff4f49/evidence/latest/summary.json)

## 工程工具

[![AgentHub · 点击封面进入项目仓库](assets/agenthub-cover.svg)](https://github.com/mamorrozer/AgentHub#readme)

**[AgentHub](https://github.com/mamorrozer/AgentHub#readme)** 是我基于 Python 和 MCP 搭建的多 Agent 开发工作台。主控拆分需求，Worker 按约定的文件范围执行，本机负责检查改动、复跑测试和记录产物。遇到长任务，可以按任务编号查看状态、收回结果或安排返工。

以串口回归测试为例，我可以把固件设为只读，只允许补充测试，再分别回放正常帧和截断帧。能交给本地编译器和测试程序完成的检查，先在本机跑，模型调用和预算单独记录。

[项目主页 ↗](https://mamorrozer.github.io/AgentHub/)　·　[交互示例](https://mamorrozer.github.io/AgentHub/#walkthrough)　·　[架构与能力](https://github.com/mamorrozer/AgentHub/blob/main/docs/AGENTHUB_CAPABILITIES.md)　·　[任务工作台](https://github.com/mamorrozer/AgentHub/blob/main/docs/assets/agenthub-workbench.jpg)

**[Embedded HIL MCP](https://github.com/mamorrozer/embedded-hil-mcp)　/　[可视化诊断台](https://github.com/mamorrozer/dsh-embedded-hil)**　把 Cortex-M 异常寄存器、芯片 SVD 和 ELF 调试信息放在一起分析。从一次 HardFault 的故障地址，可以追到对应的外设寄存器，再对照链接映射和总线时间线排查。当前以离线样例与回环验证为主。
