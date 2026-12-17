<p align="center">
  <a href="https://chengzicv.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://assets.onlybuiltcounts.cn/chengzicv/brand/chengzicv-horizontal-reversed-1126x353-v1.webp">
      <img src="https://assets.onlybuiltcounts.cn/chengzicv/brand/chengzicv-horizontal-full-color-512x161-v1.webp" width="250" alt="橙子简历">
    </picture>
  </a>
</p>

<p align="center"><strong>13 个 AI 求职技能，帮你改简历、准备投递、练习和复盘面试。</strong></p>

<p align="center">
  <a href="https://github.com/chengzicv/chengzicv-career-skills/releases/latest/download/chengzicv-career-skills.zip">下载安装包</a> ·
  <a href="https://assets.onlybuiltcounts.cn/chengzicv/mcp/c4b9b9864aeb/workbuddy.mp4">观看 45 秒演示</a> ·
  <a href="https://chengzicv.com">在线改简历</a>
</p>

<p align="center">
  <a href="https://assets.onlybuiltcounts.cn/chengzicv/mcp/c4b9b9864aeb/workbuddy.mp4"><img src="https://assets.onlybuiltcounts.cn/chengzicv/github/career-skills/chengzicv-resume-preview-80ab13d6e4e8.webp" width="100%" alt="在 WorkBuddy 里使用求职技能，补充经历后同步修改在线简历"></a>
</p>

# ChengziCV Career Skills

## 安装

在支持 Agent Skills 的客户端导入[安装包](https://github.com/chengzicv/chengzicv-career-skills/releases/latest/download/chengzicv-career-skills.zip)，或用命令行安装全部技能。

```sh
npx -y skills add chengzicv/chengzicv-career-skills -g --all
```

安装后新开对话。要连接官网简历，请调用 [`/chengzicv-mcp`](chengzicv-mcp/SKILL.md)，按提示登录并确认授权。[观看 WorkBuddy 操作演示](https://assets.onlybuiltcounts.cn/chengzicv/mcp/c4b9b9864aeb/workbuddy.mp4)

## 快速开始

```text
用 /chengzicv-resume 对照岗位要求检查我的简历，缺少的事实先问我。
用 /chengzicv-interview-practice 围绕项目经历追问，每次只问一个问题。
```

## 技能目录

- `/chengzicv` · 根据目标选择下一步。
- `/chengzicv-career` · 比较职业方向。
- `/chengzicv-profile` · 整理求职档案。
- `/chengzicv-case-factory` · 查看目标岗位的简历示例。
- `/chengzicv-resume` · 对照岗位要求修改简历。
- `/chengzicv-job-greeting` · 准备投递开场白和跟进消息。
- `/chengzicv-interview-prep` · 调研公司、行业与岗位。
- `/chengzicv-interview-script` · 准备自我介绍、项目回答和反问。
- `/chengzicv-interview-mock` · 模拟 HR 面试和业务初面。
- `/chengzicv-interview-practice` · 针对项目和岗位能力进行专项训练。
- `/chengzicv-interview-review` · 根据面试记录逐题复盘。
- `/chengzicv-mcp` · 配置官网连接，检查账号授权。
- `/chengzicv-update` · 检查和安装更新。

## 文件与隐私

首次保存时，默认在桌面创建 `chengzicv-workspace`。桌面不可写时，工作区会放在 `chengzicv` 技能目录。工作区包含材料副本、档案、产出和历史版本，请妥善保管。

提交给 AI 前请隐去无关个人信息。不要把真实简历或面试记录贴到公开 Issue。投递前请核对经历和数字。

## 更新日志

**第 20 版** · 新增橙子简历 MCP，支持账号配对和连接检查。

[完整更新记录](CHANGELOG.md) · [MIT 许可证](LICENSE)
