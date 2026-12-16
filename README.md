# HardDive

### Give AI eyes and hands.

**An open-source hardware interface for AI agents to see and control computers.**

[Website](https://harddive.ai) · English · [简体中文](README.zh-CN.md)

> 🚧 **Coming soon.** HardDive is in active development. This repository currently holds the project overview and layout; hardware files, firmware and server code will land here as each part is ready to publish. See [Status](#status).

## What is HardDive?

What if your AI agent could control a computer without installing anything on it?

HardDive is an open-source hardware project for AI agents. You plug a small device into the target computer. The agent watches the screen through the video output and acts through a USB keyboard and mouse, the same way a person at the desk would.

Nothing is installed on the target computer.

You run the HardDive server yourself, connect your own hardware, and choose your own AI model.

**Your hardware. Your server. Your AI.**

## Why HardDive?

Projects such as Skydive and Freefall have shown that AI can operate a computer in real time. HardDive explores the same idea one layer down, at the hardware level.

| Capability | Software-based computer use | HardDive (design goal) |
|---|---|---|
| Seeing the screen | OS screenshots | Hardware video capture |
| Keyboard and mouse | OS APIs | Physical USB HID |
| Client on the target computer | Usually required | Not required |
| Dependence on the operating system | High | Low |
| BIOS / UEFI screens | Usually not possible | Planned |
| Operating system installation | Usually not possible | Planned |
| Self-hosted server | Depends on the project | Yes |
| Open hardware | n/a | Planned |

## Architecture

```mermaid
flowchart TD
    A[AI Agent] --> B[HardDive Server]
    C[Web Browser] --> B
    B <-->|WebRTC signaling| D[CyberKVM]
    D -->|USB HID| E[Target Computer]
    E -->|Video output| D
    D <-->|WebRTC| C
```

The feature lists below describe what each part is designed to do. Not all of it works yet; [Status](#status) says what does.

### 01. CyberKVM: hardware

A compact remote KVM device designed for AI agents. Lives in [`hardware/`](hardware/) and [`firmware/`](firmware/).

- BK7259 main controller
- USB-C DisplayPort video input
- H.264 hardware encoding
- USB HID keyboard and mouse
- Real-time video over WebRTC
- Wi-Fi
- Open hardware design

### 02. HardDive Server

The server you deploy yourself. Lives in [`server/`](server/).

- Docker deployment
- Single-user edition
- Device registration and pairing
- WebRTC signaling
- Remote console in the browser
- Private deployment
- API and MCP interface (planned)

### 03. HardDive Agent

The agent that connects an AI model to a physical computer. Lives in [`agent/`](agent/).

- Real-time screen perception
- Tasks given in natural language
- Mouse and keyboard actions
- Multiple model providers
- Human takeover
- Local models (planned)

## Getting started

Nothing is installable yet. The setup we are building toward has four steps:

1. **Deploy**: run HardDive Server with Docker.
2. **Connect**: plug CyberKVM into the target computer.
3. **Pair**: bind the device to your own server.
4. **Control**: operate the computer from a browser or an AI agent.

## Roadmap

| Phase | What gets published |
|---|---|
| 1 | CyberKVM hardware design |
| 2 | Firmware build instructions and distributable code |
| 3 | Self-hosted server (Docker) and web console |
| 4 | API and MCP interface |
| 5 | AI computer-use agent |
| 6 | Real-time voice and multimodal interaction |

## Status

- **Working in the lab:** video input.
- **Exists, not yet published:** a Docker deployment for the server.
- **In development:** USB keyboard and mouse control from the device, and the AI agent.
- **Not decided yet:** the open-source licenses and exactly which parts are released when.

## Repository layout

```text
hardware/   CyberKVM schematics, PCB and bill of materials
firmware/   CyberKVM firmware and build instructions
server/     Self-hosted HardDive Server and web console
agent/      AI computer-use agent
docs/       Guides and design notes
```

Each directory currently contains a short README describing what will go there.

## Our vision

**Software gave AI intelligence. Hardware gives AI access to the physical world.**

---

Built by **CYBERTRONICS** · Beijing, China
