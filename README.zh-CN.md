# HardDive

### 给 AI 一双眼睛和一双手。

**面向 AI Agent 的开源硬件接口，让 AI 看见并操作计算机。**

[官方网站](https://harddive.ai) · [English](README.md) · 简体中文

> 🚧 **即将开放。** HardDive 仍在开发中。本仓库目前只有项目介绍和目录结构；硬件资料、固件和服务端代码会在各自可以发布时陆续放进来。见[当前状态](#当前状态)。

## HardDive 是什么？

如果 AI Agent 不需要在电脑上安装任何东西，就能操作这台电脑呢？

HardDive 是一个面向 AI Agent 的开源硬件项目。把一个小巧的硬件设备接到目标电脑上，AI 通过视频输出观察屏幕，通过 USB 键盘和鼠标执行操作，就像坐在电脑前的人一样。

目标电脑上无需安装任何客户端。

你可以在自己的服务器上部署 HardDive，连接自己的硬件，使用自己选择的 AI 模型。

**你的硬件，你的服务器，你的 AI。**

## 为什么做 HardDive？

Skydive、Freefall 等项目展示了 AI 实时操作计算机的可能性。HardDive 把同样的想法往下推一层，探索硬件层面的 Computer Use。

| 能力 | 软件型 Computer Use | HardDive（设计目标） |
|---|---|---|
| 屏幕感知 | 系统截图 | 硬件视频采集 |
| 键鼠控制 | 系统 API | 物理 USB HID |
| 目标电脑安装客户端 | 通常需要 | 无需 |
| 操作系统依赖 | 较强 | 较低 |
| BIOS / UEFI 界面 | 通常不支持 | 计划支持 |
| 操作系统安装过程 | 通常不支持 | 计划支持 |
| 自部署服务端 | 视项目而定 | 支持 |
| 硬件开源 | 不适用 | 计划开源 |

## 架构

```mermaid
flowchart TD
    A[AI Agent] --> B[HardDive Server]
    C[浏览器] --> B
    B <-->|WebRTC 信令| D[CyberKVM]
    D -->|USB HID| E[目标电脑]
    E -->|视频输出| D
    D <-->|WebRTC| C
```

下面的功能列表是各部分的设计目标，并非全部已经可用；实际进度见[当前状态](#当前状态)。

### 01. CyberKVM：硬件

面向 AI Agent 设计的紧凑型远程 KVM 硬件。对应 [`hardware/`](hardware/) 和 [`firmware/`](firmware/)。

- BK7259 主控
- USB-C DisplayPort 视频输入
- H.264 硬件编码
- USB HID 键鼠控制
- WebRTC 实时视频传输
- Wi-Fi 无线连接
- 硬件设计开源

### 02. HardDive Server

由用户自行部署的服务端。对应 [`server/`](server/)。

- Docker 部署
- 单用户版本
- 设备注册与绑定
- WebRTC 信令服务
- 浏览器远程控制台
- 支持私有化部署
- API 和 MCP 接口（计划中）

### 03. HardDive Agent

连接 AI 模型与物理计算机的智能体。对应 [`agent/`](agent/)。

- 实时屏幕感知
- 自然语言任务执行
- 鼠标键盘操作
- 多模型接入
- 人工接管
- 本地模型（计划中）

## 快速开始

目前还没有可以安装的版本。我们要做到的使用流程是四步：

1. **Deploy（部署）**：使用 Docker 部署 HardDive Server。
2. **Connect（连接）**：将 CyberKVM 接入目标电脑。
3. **Pair（绑定）**：将硬件绑定到自己的服务器。
4. **Control（控制）**：通过浏览器或 AI Agent 操作电脑。

## 开源路线图

| 阶段 | 发布内容 |
|---|---|
| 1 | CyberKVM 硬件设计 |
| 2 | 固件构建说明及可分发代码 |
| 3 | Docker 自部署服务端及 Web 控制台 |
| 4 | API 与 MCP 接口 |
| 5 | AI Computer Use Agent |
| 6 | 实时语音及多模态交互 |

## 当前状态

- **已完成实验验证：** 视频输入。
- **已有、尚未发布：** 服务端的 Docker 部署方案。
- **开发中：** 设备端的 USB 键鼠回控，以及 AI Agent。
- **尚未确定：** 开源许可证，以及各部分的具体发布范围和时间。

## 仓库结构

```text
hardware/   CyberKVM 原理图、PCB 和物料清单
firmware/   CyberKVM 固件及构建说明
server/     自部署的 HardDive Server 和 Web 控制台
agent/      AI Computer Use Agent
docs/       使用指南和设计说明
```

每个目录目前只有一份简短的 README，说明以后会放什么。

## 我们的愿景

**软件赋予 AI 智能，硬件让 AI 连接物理世界。**

---

Built by **CYBERTRONICS** · 中国北京
