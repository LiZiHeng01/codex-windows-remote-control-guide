# Windows 上的 Codex 手机远控排查与修复

适用于 Windows 桌面端已经提供「控制此电脑」，但点击「允许」后显示「无法启用远程控制。请重试」，且本机已经配置可用的 Windows 系统代理的情况。

本教程依据 2026 年 12 月 2 日的一次实际故障复测。测试环境为 Windows 11 Pro `26H2`（`26300.9974`，x64）、桌面 MSIX `26.1120.6357.0`、内置 Codex CLI `0.171.0-alpha.13.2`、Clash Verge Rev `2.5.10`，系统代理开启，Clash TUN 关闭。端口 `7897` 是本文环境中的现有 HTTP／Mixed 端口，使用时请以本机设置为准。

开始前请确认桌面和手机客户端都已更新，使用同一个 ChatGPT 账号和工作区，电脑保持唤醒并在线。使用组织工作区时，远控还可能需要管理员启用。若界面要求 MFA、SSO、通行密钥或设备验证，请在官方界面完成。服务可用地区以官方列表为准。[远程连接指南](https://learn.chatgpt.com/docs/remote-connections) · [支持的国家和地区](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)

## 1. 确认报错和实际网络路径

### 先记下版本和发生时间

在普通 Windows PowerShell 中运行以下只读检查。`codex` 如果来自其他单独安装的 CLI，输出应与桌面端内置版本分别记录。

```powershell
Get-AppxPackage -Name OpenAI.Codex | Select-Object Name, Version, Architecture
Get-Command codex -ErrorAction SilentlyContinue | Select-Object Source
codex --version
```

点击「允许」后，记录手机或电脑界面显示错误的时间和时区。诊断时可关注 `%USERPROFILE%\.codex\logs_2.sqlite` 的远控日志。在使用 SQLite 工具时以只读方式打开数据库，只筛 `target` 含 `remote_control::websocket` 的记录和出错时段，排查时保留数据库及其 `-wal`、`-shm` 文件。桌面日志通常位于 Microsoft Store 包目录下的 `LocalCache\Local\Codex\Logs`。对外反馈只摘录错误、时间和状态。

本案例记录到了以下事件。时间为本地时间。这里只保留公开端点和状态，省略设备、账号和会话标识。

```text
16:38:37 next_status=Errored
16:38:37 failed to connect to app-server remote control websocket (os error 10060)
16:40:42 failed to connect to app-server remote control websocket (os error 10061)
```

### 对同一个端点比较直连和代理

在普通 PowerShell 中，使用已配置并有权限使用的现有代理。以下探测不附带账号认证，不更改系统设置。

```powershell
$endpoint = 'https://chatgpt.com/backend-api/wham/remote/control/server'
$proxy = 'http://127.0.0.1:7897'  # 本机现有 HTTP 或 Mixed 端口
$format = 'CONNECT=%{http_connect} HTTP=%{http_code} TLS=%{ssl_verify_result} elapsed=%{time_total}\n'

curl.exe -q --noproxy '*' --connect-timeout 5 --max-time 8 --silent --show-error --output NUL --write-out $format $endpoint
curl.exe -q --proxy $proxy --noproxy 'localhost,127.0.0.1,::1' --connect-timeout 5 --max-time 8 --silent --show-error --output NUL --write-out $format $endpoint
```

代理请求若输出 `CONNECT=200 HTTP=426 TLS=0`，说明代理隧道建立、TLS 校验通过、服务端点已响应。`426` 在这里表示普通 HTTPS 探测需要 WebSocket 升级。确认认证后的 WebSocket 是否真正连上，应看 Codex 自己的 `Connected` 日志和手机配对结果。`HTTP=000` 表示没有收到 HTTP 响应，结合 `curl.exe` 的错误和耗时判断卡在 DNS、TCP 还是 TLS。

本案例直连在 TCP 阶段超时，经代理很快收到 `426`。还观察到 `codex.exe` 直连 `chatgpt.com:443` 的套接字停在 `SYN_SENT`。这些证据与远控日志的 `10060` 相互印证。企业网络如有 WebSocket 过滤，请和网络管理员核对其 TCP 443 与 Upgrade 策略。[OpenAI 网络建议](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

## 2. 备份配置并测试系统代理开关

1. **先验证版本支持。** 运行 `codex features list | Select-String 'respect_system_proxy|system_proxy_fallback'`。本案例的桌面内置版本显示 `respect_system_proxy` 为 `experimental false`。`system_proxy_fallback` 已经是 `true`，仅对符合条件的登录和云配置请求提供回退。只修改第一项。[OpenAI 系统代理配置文档](https://learn.chatgpt.com/docs/enterprise/managed-configuration#use-the-system-proxy-for-native-client-requests)
2. **备份用户配置。** 以下命令适用于默认用户配置路径。请记录最后输出的备份路径，方便恢复。

   ```powershell
   $config = Join-Path $env:USERPROFILE '.codex\config.toml'
   $backup = "$config.before-remote-proxy-$(Get-Date -Format 'yyyyMMdd-HHmmss').bak"
   Copy-Item -LiteralPath $config -Destination $backup -ErrorAction Stop
   $backup
   ```

3. **编辑并验证。** 用文本编辑器打开 `%USERPROFILE%\.codex\config.toml`。找到已有的 `[features]` 段，添加 `respect_system_proxy = true`。如果已有一条 `respect_system_proxy = false`，把该值改为 `true`。如果文件没有 `[features]`，才新增此段。保存后重新运行步骤 1 的命令，确认输出为 `experimental true`。若出现 TOML 解析错误，先回滚。

   ```toml
   [features]
   respect_system_proxy = true
   ```

4. **正常退出并重新打开。** 先保存进行中的工作。从 Windows 通知区域（系统托盘）退出 ChatGPT／Codex，再用正常入口打开。进入「设置 → 连接 → 控制此电脑」，按界面提示点「允许」。

这个开关作用于 Codex 原生运行时负责的网络请求。若当时其他应用也依赖相同代理，继续使用原有设置即可。本案例没有改动 DNS、系统代理、全局代理环境变量或 TUN。

## 3. 验证手机端与原有功能

按以下顺序验证。电脑出现二维码只是配对开始，完成标准是手机能打开这台电脑上的 Codex 对话。

1. **电脑上线。** 看远控日志是否出现 `next_status=Connected` 或 `connected to app-server remote control websocket`，并核对新的 `10060`／`10061` 是否停止。
2. **完成配对。** 用手机扫描电脑显示的二维码，在 ChatGPT 确认同一账号和工作区。然后在手机的「Codex」或「远程」入口选择电脑。二维码和授权信息请保留在设备间。
3. **确认现有功能。** 从手机打开一个已有对话。在电脑上再发一条普通聊天，运行无副作用的终端命令，在临时目录测试文件读写，并核对平常使用的网络服务。

本案例重启后记录到以下两个里程碑，之后手机端实测成功。

```text
16:48:32 next_status=Connected
16:49:08 remoteControl/pairing/start
```

### 如果仍然失败

| 日志或现象 | 后续判断 |
| --- | --- |
| `10060` 或 `10061` 持续出现 | 复核目标端点、代理监听和桌面是否完全重启。`10060` 表示超时，`10061` 表示被拒绝。仅凭错误码无法确定具体路径。 |
| `403`、`requires ChatGPT authentication` 或 `MFA required` | 区分客户端认证请求与匿名探测，按官方界面检查账号、工作区和验证要求。 |
| `409` 或 `already online` | 记录发生时段和应用实例情况，通过客户端查看连接设置。保留已有配对和会话数据。 |
| `DeviceCheck attestation unavailable` | 按发生时段核对是否阻断实际授权。本案例曾出现此告警，配对仍然成功。 |
| 原生远控已经 `Connected`，但桌面中继仍提前关闭 | 根据手机能否打开对话判断影响。后台远控与桌面中继有各自的网络路径。保留脱敏时间和错误码，供官方支持核查。 |

发现和教程不同的错误时，优先根据对应的日志继续排查。公开案例可用于比对，但应结合本机版本与实际连接结果。[Windows 代理与远控案例 #38768](https://github.com/openai/codex/issues/38768) · [桌面中继案例 #55557](https://github.com/openai/codex/issues/55557) · [OpenAI 服务状态](https://status.openai.com/)

## 4. 回滚配置

- 原来没有此项时，删除此次新增的 `respect_system_proxy = true`。
- 原来已有此项时，恢复它原来的值。
- 若需要完整恢复，使用步骤 2 生成的备份替换 `config.toml`。恢复前检查修改后是否又添加了需要保留的其他配置。

从系统托盘退出并正常重开 Codex，使原配置重新生效。
