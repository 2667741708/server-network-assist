---
title: "RSM 短命令接入的验证进度"
description: "记录 Windows 和 Ubuntu 的后台接入、心跳确认及登录恢复验证，说明目前可使用的正式入口。"
pubDatetime: 2026-12-07T00:00:00Z
author: "2667741708"
project: "remote-server-manage"
articleType: "实操记录"
testedVersion: "Node Agent 0.9.1 / Win7 兼容 Agent 0.7.0+win7.1"
verifiedAt: "2026-12-07"
draft: false
tags: [RSM, Windows, Ubuntu, 心跳, 自启动]
---

短命令接入流程已完成本地实现，两个新安装入口仍待正式发布。目前可以通过 RSM 的现行教程接入已支持的环境。 [RSM 正式接入教程](https://mcp.whm12.art/host/start)

## 首次授权和在线确认

首次接入时，终端会显示授权网址、一次性设备码、申请的目录和权限。可以用另一台电脑打开授权页，核对设备信息后确认。安装器保留已有设备的身份与权限，适配 Windows 登录任务和 Ubuntu 的 systemd 服务。在服务器收到同一设备的新心跳后，终端才会显示「已上线」。之后可关闭安装终端，并在 RSM 设备列表查看状态。

## 已验证的环境

| 环境 | 验证结果 |
| --- | --- |
| Ubuntu 24.04.5 LTS amd64 虚拟机 | 用户级与系统级模式均已通过隔离 HTTPS 测试，覆盖网页授权、重复接入、关闭终端后读取主机名、断线恢复、实际重启、停止和撤销。无人值守模式在指定的非 root 服务账户登录前恢复。 |
| Windows 10 x64 测试宿主 | 验证了下载请求、分段校验、安装版本和绝对路径。Win7 x86 与 x64 兼容包在该宿主的模拟服务中通过配对、重连和授权任务测试。 |
| Windows 7 SP1、Windows 10、Windows 11 | 新入口在目标系统上的首次安装、关闭 CMD 和重启恢复仍需完整验收。 |

Ubuntu 虚拟机连接的是隔离测试服务。正式发布还需要从目标系统直连生产下载地址，走完真实授权和心跳确认。现阶段请从正式接入教程查看可用下载和版本。 [RSM 正式接入教程](https://mcp.whm12.art/host/start)
