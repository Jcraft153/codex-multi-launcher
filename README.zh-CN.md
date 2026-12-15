[English](README.md) | [简体中文](README.zh-CN.md)

# Codex 多开助手（Windows 11 兼容性分支）

Jcraft153 基于 JqyModi 的 Codex Multi Launcher 创建了这个分支，仅维护 Windows 11 兼容性。版本号中的 `-win.1` 表示基于对应上游版本发布的第一个 Windows 修订版。

在 Windows 11 上同时运行多个 Codex / ChatGPT 窗口，每个窗口都可以使用独立的账号、API Key、模型和对话记录。

[下载 Windows 11 x64 安装程序](https://github.com/Jcraft153/codex-multi-launcher/releases) · [源代码](https://github.com/Jcraft153/codex-multi-launcher/tree/jcraft/win-upd) · [用户手册](https://github.com/Jcraft153/codex-multi-launcher/blob/jcraft/win-upd/docs/USER_MANUAL.md) · [反馈兼容性问题](https://github.com/Jcraft153/codex-multi-launcher/issues)

![多开助手工作台](user-manual-assets/01-dashboard.png)

## 它解决什么问题

- 同时打开工作、个人和不同服务商的 Codex 窗口。
- 在不同窗口登录不同 ChatGPT 账号，登录状态互不影响。
- 在账号登录、官方 OpenAI API Key 和第三方 Responses 兼容接口之间切换。
- 创建新配置时同步指定项目或临时任务的历史对话。
- 不再手动修改 `config.toml`、环境变量和启动参数。

## 当前功能

- 每个配置独立使用 `CODEX_HOME` 和 `--user-data-dir`。
- 支持 ChatGPT 账号登录与 API Key 两种方式。
- 独立设置 API Key、接口地址、模型和服务商。
- 从源 App 或已有多开配置中同步历史对话。
- 可选仅项目、仅临时任务或全部支持的历史范围。
- 支持应用内检查、下载和安装更新。
- API Key 本地加密保存，诊断信息自动脱敏。
## 问题反馈

请通过 [GitHub Issues](https://github.com/Jcraft153/codex-multi-launcher/issues) 反馈，并附带应用版本、操作系统、Codex / ChatGPT 版本、登录方式、复现步骤和 App 内复制的诊断信息。

请勿公开 API Key、账号 Cookie 或私人对话内容。

## 社区支持

感谢 [Linux.do](https://linux.do/) 社区的早期反馈、测试和持续讨论。

## 声明

Codex Multi Launcher 是独立社区项目，与 OpenAI 不存在隶属、授权、赞助或官方合作关系。
