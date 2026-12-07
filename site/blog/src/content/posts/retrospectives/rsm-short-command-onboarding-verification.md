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
| Windows 10 19044 x64、Windows 11 26100 x64 虚拟机 | 两个平台都用全新标准用户 CMD 完成两行接入、一次网页授权和新心跳确认。关闭 CMD 后，RSM 的已授权只读任务成功读取主机名。两者均通过重复接入、实际重启后用户登录、虚拟网卡断线恢复、CLI 停止、关闭登录自启及撤销。 |
| Windows 7 SP1 x86 和 x64 | 两种原始桌面评估介质均已下载、校验并在独立虚拟机中启动。两种架构的普通 CMD 都在发送 HTTPS 请求前遇到 WinHTTP COM 的 TLS 1.2 选项错误。替代下载链路与 Win7 生命周期待验收。 |

Windows 10、Windows 11 和 Ubuntu 的来宾验收使用隔离 HTTPS 服务。公网复测时，Windows 和 Ubuntu 两个新安装地址均返回 HTTP 404。正式入口发布前，可从现行教程查看可用下载和版本。 [RSM 正式接入教程](https://mcp.whm12.art/host/start)
