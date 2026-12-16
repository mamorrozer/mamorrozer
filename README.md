![mamorrozer · 嵌入式软件开发 · C/C++ · Linux 与 FreeRTOS](assets/profile-banner.svg)

## 你好，我是 mamorrozer

我在做嵌入式软件开发，从 STM32 上的传感器采集，到 Linux 网关、进程通信和边缘视觉。我喜欢追问一件事，**设备出错之后，下一步会发生什么？** 这也是我给项目做断连、重启和故障回放实验的原因。

[AgentHub](#agenthub)　·　[系统实验](#systems)　·　[硬件与竞赛](#hardware)　·　[开发工具](#tools)

<a id="agenthub"></a>

[![AgentHub · 本地优先的多 Agent 工作台](assets/agenthub.svg)](https://mamorrozer.github.io/AgentHub/)

### [AgentHub](https://github.com/mamorrozer/AgentHub#readme)　·　我给自己做的多 Agent 工作台

让多个 Agent 分工以后，我仍然需要知道谁改了哪些文件、用了多少预算、哪些测试真的跑过。AgentHub 把这些信息放在同一条任务记录里，支持先跑本地检查，再决定是否调用模型。

**Windows**　/　**Python**　/　**MCP**　　[交互示例 ↗](https://mamorrozer.github.io/AgentHub/#walkthrough)　·　[4K 架构图](https://github.com/mamorrozer/AgentHub/blob/main/docs/assets/agenthub-architecture.png)　·　[开发进度](https://github.com/mamorrozer/AgentHub/blob/main/docs/AGENTHUB_CAPABILITIES.md)

<a id="systems"></a>

## 系统实验　·　Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mamorrozer/edge-gateway-assurance"><img width="100%" src="assets/case-0.svg" alt="edge-gateway-assurance"></a>
<p><strong>网关遇到异常帧，会恢复吗？</strong></p>
<p>在 WSL2 用 TCP 和伪终端分别注入 14 种故障。两组用例均通过，并检查了数据回放结果。</p>
<a href="https://github.com/mamorrozer/edge-gateway-assurance">项目源码</a> · <a href="https://github.com/mamorrozer/edge-gateway-assurance/blob/main/evidence/latest/summary.json">实验记录 ↗</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mamorrozer/arm64-edge-os-lab"><img width="100%" src="assets/case-1.svg" alt="arm64-edge-os-lab"></a>
<p><strong>升级失败，能回到旧系统吗？</strong></p>
<p>在 QEMU 里启动 ARM64 Linux，测试双分区切换与回滚。12 项启动检查、5 项 OTA 场景通过。</p>
<a href="https://github.com/mamorrozer/arm64-edge-os-lab">项目源码</a> · <a href="https://github.com/mamorrozer/arm64-edge-os-lab/blob/main/evidence/latest/summary.json">实验记录 ↗</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mamorrozer/edge-ipc-bus"><img width="100%" src="assets/case-2.svg" alt="edge-ipc-bus"></a>
<p><strong>进程突然退出，谁回收资源？</strong></p>
<p>共享内存总线在进程被终止后回收了 36 个遗留对象。实验前后打开的文件描述符均为 11 个。</p>
<a href="https://github.com/mamorrozer/edge-ipc-bus">项目源码</a> · <a href="https://github.com/mamorrozer/edge-ipc-bus/blob/main/evidence/latest/summary.json">实验记录 ↗</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/mamorrozer/edge-vision-rtsp-cpp"><img width="100%" src="assets/case-3.svg" alt="edge-vision-rtsp-cpp"></a>
<p><strong>量化后，推理能快多少？</strong></p>
<p>WSL2 x86-64 单线程，各测 200 次。FP32 推理为 55.38 FPS，INT8 为 112.15 FPS。</p>
<a href="https://github.com/mamorrozer/edge-vision-rtsp-cpp">项目源码</a> · <a href="https://github.com/mamorrozer/edge-vision-rtsp-cpp/blob/main/evidence/latest/summary.json">实验记录 ↗</a>
</td>
</tr>
</table>

<sub>数据取自各仓库 2026 年 12 月的实验记录。主机和 QEMU 上的结果只对应各自的测试环境。</sub>

<a id="hardware"></a>

## 硬件与竞赛　·　From sensor to control

**[STM32F407 × ESP32-S3](https://github.com/mamorrozer/f407-freertos-esp32-telemetry)　双板遥测**

从采样到上报，STM32 负责传感器和本地显示，ESP32-S3 负责联网。两端用带校验的串口帧传递数据。

[![双板遥测架构](https://raw.githubusercontent.com/mamorrozer/f407-freertos-esp32-telemetry/main/docs/assets/architecture.svg)](https://github.com/mamorrozer/f407-freertos-esp32-telemetry)

- **[MSPM0 电赛项目](https://github.com/mamorrozer/mspm0-h-contest-showcase)**　2026 年广东省三等奖团队项目。八路循迹、视觉协同与停车控制。[查看控制架构](https://github.com/mamorrozer/mspm0-h-contest-showcase/blob/main/assets/architecture.svg)
- **[K230 视觉](https://github.com/mamorrozer/k230-steel-ball-vision)**　在 CanMV 上部署钢球检测模型，比较固定输入尺寸，把检测坐标交给控制端。
- **[双 MCU 仿真](https://github.com/mamorrozer/rtos-dual-mcu-sim)**　用 C11 共享协议和本地 MQTT 服务重放通信过程，检查丢包与重连。

<a id="tools"></a>

## 开发工具　·　Debugging

[**Embedded HIL MCP**](https://github.com/mamorrozer/embedded-hil-mcp) 读取寄存器定义，结合 ELF、链接映射和总线记录分析固件故障。[**DSH Embedded HIL**](https://github.com/mamorrozer/dsh-embedded-hil) 把这些诊断结果放进可视化工作台，方便对照异常现场。

---

[全部仓库 ↗](https://github.com/mamorrozer?tab=repositories)　·　[English engineering notes](https://github.com/mamorrozer/mamorrozer/blob/36e73467e87236f795c895bf25199b315a8ba6a8/README.md)
