# v1.1.1

- 修复 DeepSeek 自动压缩已完成、但摘要只存在于 `response.completed.response.output/output_text` 时被误判为“没有摘要”的问题。
- 第三方模型压缩请求保留工具声明，但强制 `tool_choice = "none"`，避免模型把压缩请求转成工具调用。
- 压缩请求移除结构化输出格式，并在普通文本缺失时回退到 reasoning 文本，降低长上下文压缩失败概率。
- 新增终止响应、工具禁用、结构化输出移除和摘要恢复回归测试。

重新下载并完整解压安装包，运行安装入口即可升级。升级完成后完全退出并重新打开 Codex。

# v1.1.0

- 新增 OpenCode Go 渠道。设置该渠道 Key 后，路由会把工作区可用的聊天模型合并到 Codex 原生模型菜单，并为 Go 请求单独使用工作区凭据和会话标识。
- 新增 `set-key --provider opencode-go`，复用现有安装目录并在不修改 DeepSeek 凭据的情况下保存 OpenCode Go Key。
- 修复 DeepSeek 和 OpenCode Go 在上下文达到上限时无法完成 Codex 自动压缩的问题。路由会把第三方模型返回的普通摘要转换为 Codex 需要的 compaction 项，并在后续请求中恢复为摘要上下文。
- 新增自动压缩协议、OpenCode Go 会话、模型目录和凭据隔离回归测试。

重新下载并完整解压安装包，运行安装入口即可升级。升级完成后完全退出并重新打开 Codex。

# v1.0.5

- 新增 `codex-router deepseek`，支持在 Codex CLI 中用 DeepSeek 新建对话，或通过 `--resume SESSION_ID` 继续原有会话。Windows 使用 `codex-router-cli.exe`。
- 增加额度耗尽回归测试。OpenAI 返回 429 后，DeepSeek 仍使用自己的 Key 完成请求。切回 OpenAI 时保留其额度错误。
- 安装包包含项目许可证和模型目录的来源说明。

Codex 桌面额度提示禁用发送时，可用新命令在终端继续。桌面发送按钮仍由 Codex 客户端控制。

# v1.0.4

- 使用内置 `openai` 提供商连接本地路由，原有 OpenAI 聊天可以继续使用，并可在同一聊天中切换 OpenAI 与 DeepSeek 模型。
- 模型菜单依次将 `DeepSeek-Flash` 和 `DeepSeek-V4-Pro` 排在 OpenAI 模型之后。
- 安装器备份代理地址及请求压缩设置，卸载时恢复原值，并保留旧路由入口。

升级后完全退出并重新打开 Codex。由旧版自定义路由提供商创建的聊天仍保存原提供商标识，需要切回对应提供商才能继续。

# v1.0.3

Windows 后台路由不显示命令行窗口，并提供 Windows / macOS 修改 DeepSeek API Key 的入口。

- Windows 安装器在原启动路径生成 GUI 子系统后台程序，复用现有计划任务，无需更新旧任务的权限；另存命令行版用于安装、诊断和前台调试。
- 只复用本安装目录和数据目录匹配的旧任务，安装失败时恢复旧程序和配置，并处理 Windows 文件锁释放延迟。
- 新增 `change-deepseek-key-windows.cmd` / `Change-DeepSeek-API-Key.command` 双击入口，隐藏输入新 Key；空输入取消。
- 新增 `set-key --stdin` 命令及进程环境变量输入，原子更新本机凭据，不在参数、输出或配置中暴露 Key。
- 运行中的路由从下一次 DeepSeek 请求起使用新 Key，无需重启 Codex 或后台服务；保存时不调用上游验证有效性。

重新下载并完整解压安装包，运行安装入口即可升级。Windows x64 的本机运行结果在发布前验证；Windows Arm64 和 macOS 双架构已构建，仍未做对应设备验收。macOS 程序未签名、未公证。

# v1.0.2

改善 Responses 转发的连接恢复，并让 502 错误具备可定位的安全诊断。

- 将上游每个主机的空闲连接池扩大到 16，减少重复 TCP/TLS 建连。
- 仅在确认请求尚未发送的暂时 DNS、TCP、TLS 或代理 CONNECT 故障后重试一次；不自动重放已发送的 POST，不重试上游 HTTP 错误、取消或流中断。
- 禁止客户端内部重放带幂等标记的已发送 POST；关闭自动跟随重定向。
- 安全日志增加失败阶段、固定错误分类、数字错误码、耗时、尝试次数、连接复用和代理使用情况，不记录原始异常、凭据或对话内容。
- 响应体传输中断时中止下游 HTTP 流，让客户端识别失败。
- 新增 8 项传输回归；共 28 项测试和 `go vet` 通过。

下载 ZIP（Windows）或 macOS tar.gz 后完整解压，重新运行安装入口。安装器保留本地路由凭据，并备份配置。macOS 双架构已构建但未在真实 Mac 上验收，程序未签名、未公证。

# v1.0.1

在同一个 Codex 桌面客户端的原生模型菜单中使用 OpenAI 和 DeepSeek，并按所选模型路由到各自渠道。无需 Python、Node 或额外客户端运行时。

## 下载和安装

- Windows x64 / Arm64：下载 `CodexModelRouter-v1.0.1.zip`，完整解压后双击 `install-windows.cmd`。
- macOS Apple Silicon / Intel：下载 `CodexModelRouter-v1.0.1-macOS.tar.gz`，完整解压后双击 `Install-Codex-Model-Router.command`。
- 准备 DeepSeek API Key，按提示完成安装；随后完全退出并重开 Codex，再新建聊天。
- 每个安装包附有 SHA-256 校验文件。

## 本版修复

- 旧 Python 路由或其他进程占用端口时自动避让，保留正在使用旧路由的聊天。
- 健康检查验证本地凭据、服务版本和 challenge HMAC，避免把其他服务的 HTTP 200 误判成安装成功。
- Windows 复用匹配的计划任务，替换程序前停止该任务；重装保留路由凭据。
- 安装失败恢复配置、运行设置、凭据、安装收据及程序。
- 支持没有 config.toml 或省略默认 model_provider 的首次安装。
- 修正 macOS LaunchAgent 升级时的 bootout 服务目标。

## 验证与限制

- 20 项 Go 测试和 go vet 通过，已验证模拟文件锁失败后的安装回滚。
- Windows x64 已实际验证安装、已有任务升级、服务身份检查、原生模型列表及真实 DeepSeek 流式请求。
- Windows Arm64 和 macOS 双架构已构建；Windows Arm64 未做设备运行验收，macOS 未在真实 Mac 上验证安装或 launchd 运行。
- macOS 程序未签名、未公证；请核对来源与校验值，并按系统提示手动允许首次运行。

本项目为社区项目，与 OpenAI、DeepSeek 官方无隶属关系。完整使用说明见仓库 README。
