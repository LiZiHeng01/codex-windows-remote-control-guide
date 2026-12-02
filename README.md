# Windows 上的 Codex 手机远控排障教程

在 Windows 版 ChatGPT／Codex 中，打开「设置 → 连接 → 控制此电脑」，点击「允许」后，如果界面提示「无法启用远程控制。请重试」，可以按本教程判断故障卡在网络、桌面授权，还是手机配对。

## 这次实测修好了什么

在 **Windows 11 Pro 26H2**、桌面 MSIX **`26.1120.6357.0`**、内置 CLI **`0.171.0-alpha.13.2`** 和 **Clash Verge Rev `2.5.10`** 的组合上，Codex 可以聊天，远控后台却反复报 `os error 10060`。同一远控端点直连超时，通过已有的本地 HTTP 代理可以完成 TLS。一次仅设置进程代理变量的重启仍然失败。

在用户配置已有的 `[features]` 段中启用下面的开关后，正常重启桌面端，后台从超时转为 `Connected`，桌面进入二维码配对流程，手机成功连上。该开关为实验功能，适用性取决于客户端版本和本机网络。

```toml
[features]
respect_system_proxy = true
```

如果配置中已经有 `[features]`，只在该段添加或替换 `respect_system_proxy` 这一项。先确认系统代理可达、客户端识别该设置，再备份和修改。

## 从哪里开始

| 现象 | 查哪里 |
| --- | --- |
| 点「允许」后直接报错，伴随 `10060` 或 `10061` | [先确认报错和实际网络路径](docs/windows-remote-control.md#1-确认报错和实际网络路径) |
| 显式使用系统已配置的本地代理时，远控端点可以完成 TLS | [备份配置并测试系统代理开关](docs/windows-remote-control.md#2-备份配置并测试系统代理开关) |
| 已出现二维码，但手机找不到电脑或打不开对话 | [验证手机端与原有功能](docs/windows-remote-control.md#3-验证手机端与原有功能) |
| 希望撤销改动 | [回滚配置](docs/windows-remote-control.md#4-回滚配置) |

完整操作、脱敏示例与常见错误见 [中文教程](docs/windows-remote-control.md)。如果是组织工作区，请先确认管理员已允许远程控制。手机和电脑须使用同一 ChatGPT 账号与工作区，并按界面完成所需验证。[OpenAI 官方远程连接指南](https://learn.chatgpt.com/docs/remote-connections)

## 反馈

反馈时请附上 Windows 版本、桌面包版本、内置 CLI 版本、报错时间与时区，以及脱敏的错误码或状态。账号信息、配对二维码、访问令牌、Cookie、代理订阅和原始完整日志请留在本机。
