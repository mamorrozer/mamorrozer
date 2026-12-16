## 嵌入式软件开发

我用 C 和 C++ 写单片机固件和 Linux 程序，最近在做串口通信和断线恢复。

[![双板遥测示意图，BMP280 和 AHT20 经 I²C 接入 STM32F407，再通过 UART 交给 ESP32-S3 发布到 MQTT](assets/telemetry.svg)](assets/telemetry.svg)

**[双板环境遥测](https://github.com/mamorrozer/f407-freertos-esp32-telemetry)**　STM32F407 采集温湿度和气压，ESP32-S3 负责联网。我还写了一个[协议回放程序](https://github.com/mamorrozer/rtos-dual-mcu-sim)，可以在电脑上模拟丢包和重连。

**[车载平衡滚球系统](https://github.com/mamorrozer/mspm0-h-contest-showcase)**　2026 年全国大学生电子设计竞赛，广东赛区三等奖。我参与了循迹底盘、视觉和摆杆的软件集成。在 [K230](https://github.com/mamorrozer/k230-steel-ball-vision) 上，352 × 192 的模型在本地显示测试中跑到了约 28 FPS。

### Linux 与边缘计算

- [Modbus 网关](https://github.com/mamorrozer/edge-gateway-assurance)　在 TCP 和伪终端上分别模拟 14 种故障，检查网关能否继续轮询。
- [ARM64 系统实验](https://github.com/mamorrozer/arm64-edge-os-lab)　在 QEMU 里测试双分区升级和启动失败后的自动回滚。
- [C++ 进程通信](https://github.com/mamorrozer/edge-ipc-bus)　测试订阅者跟不上时的消息处理，以及进程退出后的共享内存回收。
- [RTSP 边缘视觉](https://github.com/mamorrozer/edge-vision-rtsp-cpp)　把钢球检测接到视频流上，在 x86 主机上对比 FP32 和 INT8 推理。

<details>
<summary>查看这四个项目的实验记录</summary>

- [Modbus](https://github.com/mamorrozer/edge-gateway-assurance/blob/main/evidence/latest/summary.json)　WSL2 下 TCP 和伪终端各通过 14 项故障测试。
- [ARM64](https://github.com/mamorrozer/arm64-edge-os-lab/blob/main/evidence/latest/summary.json)　QEMU 中通过 12 项启动检查和 5 项升级测试。
- [IPC](https://github.com/mamorrozer/edge-ipc-bus/blob/main/evidence/latest/summary.json)　进程被终止后回收了 36 个共享内存对象，打开的文件描述符数量回到 11。
- [RTSP](https://github.com/mamorrozer/edge-vision-rtsp-cpp/blob/main/evidence/latest/summary.json)　WSL2 x86-64 单线程推理，FP32 为 55.38 FPS，INT8 为 112.15 FPS。

</details>

### 开发工具

[![AgentHub · 本地多 Agent 工作台](assets/agenthub-compact.svg)](https://github.com/mamorrozer/AgentHub#readme)

我用 [AgentHub](https://github.com/mamorrozer/AgentHub#readme) 分配任务，在本机检查代码改动和测试结果。[看一个串口测试示例 →](https://mamorrozer.github.io/AgentHub/#walkthrough)

排查固件异常时，我还做了一个[寄存器与总线诊断工具](https://github.com/mamorrozer/embedded-hil-mcp)，配有[可视化界面](https://github.com/mamorrozer/dsh-embedded-hil)。
