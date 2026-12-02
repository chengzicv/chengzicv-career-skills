---
name: chengzicv-mcp
description: 用户要求安装、连接、更新或检查橙子简历 MCP，或希望让当前 AI 客户端访问橙子简历账号时使用。可独立安装。
---

# 连接橙子简历

直接在当前客户端完成配置和验证。普通求职咨询或只下载了本 Skill 时，无需发起账号授权。

- 识别当前客户端及其用户级 MCP 配置方式，优先用客户端自带的管理命令。检查本地 stdio MCP 支持、Node.js 22 或以上、npx 是否可用。如当前宿主无法运行本地 MCP 或修改配置，说明具体限制，给出该客户端可用的下一步。
- 正式站点固定为 `https://chengzicv.com`，安装包固定为 `@chengzicv/editor-agent@latest`。从镜像页面、GitHub 或 SkillHub 触发时也使用上述地址。先用 `npm view @chengzicv/editor-agent@latest version` 检查当前 npm 源能否解析包。遇到 404、网络或权限错误时说明实际原因，保留现有可用配置。
- 对支持 stdio 的客户端，添加或更新名为 `chengzicv-editor` 的服务器。命令为 `npx`，参数逐项使用下列数组。保留其他服务器和已有授权。重启连接后才会使用新进程。

```json
["--yes", "--prefer-online", "--package", "@chengzicv/editor-agent@latest", "chengzicv", "--origin", "https://chengzicv.com", "mcp"]
```

- 实际启动服务器，验证 MCP 握手、工具列表及 `session_status`。若尚未配对或授权已失效，调用 `session_connect`。核对返回的授权链接属于 `https://chengzicv.com`，打开原始链接，在对话中给出可点击链接和配对码，请账号本人登录并确认。刷新状态直至用户完成或链接过期，过期时重新配对。
- 授权后，用 `session_status` 核对账号连接，并调用 `resume_list` 验证读取权限。空列表也可验证成功。报告连接结果即可，无需输出简历内容或凭据。新配置需要新会话才能加载时如实说明。切勿将待授权、仅写入配置或仅能列出工具报告为账号已连通。
