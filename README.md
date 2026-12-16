<p align="center">
  <img src="assets/profile-banner.svg" alt="mamorrozer · Embedded Systems · C/C++ · Linux · FreeRTOS" width="100%">
</p>

我关注嵌入式设备在异常情况下的表现。串口数据断了，网关怎样恢复？升级中途失败，系统能否回到可用版本？我用 **C / C++** 做固件和 Linux 系统实验，把复现步骤、测试环境和结果放在项目里。

## 代表项目 · Selected work

| 项目 | 解决的问题 | 验证环境 |
| :--- | :--- | :--- |
| [**Edge Gateway**](https://github.com/mamorrozer/edge-gateway-assurance) | 用 C11 实现 Modbus RTU/TCP 网关，注入超时和异常帧，检查恢复路径 | Linux · PTY / TCP |
| [**ARM64 OS Lab**](https://github.com/mamorrozer/arm64-edge-os-lab) | 用双分区升级和连续重启验证回滚，用 GDB 追踪内核异常 | QEMU · AArch64 |
| [**Dual-MCU Telemetry**](https://github.com/mamorrozer/f407-freertos-esp32-telemetry) | STM32F407 采集传感器数据，ESP32-S3 通过 MQTT 上报 | FreeRTOS · ESP-IDF |
| [**Edge IPC Bus**](https://github.com/mamorrozer/edge-ipc-bus) | 用 C++17 和共享内存传递消息，处理慢订阅者和进程中断 | Linux · epoll / memfd |

## 从固件到应用 · More projects

**控制与遥测**　[MSPM0 电赛控制系统](https://github.com/mamorrozer/mspm0-h-contest-showcase) · [双 MCU 协议仿真与回放](https://github.com/mamorrozer/rtos-dual-mcu-sim)

**边缘视觉**　[K230 目标检测](https://github.com/mamorrozer/k230-steel-ball-vision) · [C++ RTSP 推理与量化对比](https://github.com/mamorrozer/edge-vision-rtsp-cpp)

**调试工具**　[固件诊断 MCP](https://github.com/mamorrozer/embedded-hil-mcp) · [可视化诊断工作台](https://github.com/mamorrozer/dsh-embedded-hil)

**开发工具**　[AgentHub](https://github.com/mamorrozer/AgentHub) 把本地检查、模型任务审批和结果复核放在同一个工作台。 [查看双语架构与界面演示 ↗](https://mamorrozer.github.io/AgentHub/)

---

<sub>主机测试、QEMU 仿真与实板验证分开记录。各项目的 README 列出了复现方法和已验证范围。 · <a href="https://github.com/mamorrozer/mamorrozer/blob/36e73467e87236f795c895bf25199b315a8ba6a8/README.md">Previous engineering notes (English)</a></sub>
