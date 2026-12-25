<p align="center">
  <a href="https://chengzicv.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://assets.onlybuiltcounts.cn/chengzicv/brand/chengzicv-horizontal-reversed-1126x353-v1.webp">
      <img src="https://assets.onlybuiltcounts.cn/chengzicv/brand/chengzicv-horizontal-full-color-512x161-v1.webp" width="250" alt="橙子简历">
    </picture>
  </a>
</p>

<p align="center"><strong>求职，是有标准答案的。</strong></p>

<p align="center">我们把 500+ 份真实简历的修改经验，做成了 13 个 AI 求职技能。<br>
按猎头和 HR 的筛选标准改简历，再用简历上的项目练面试。</p>

<p align="center">
  <a href="https://github.com/chengzicv/chengzicv-career-skills/releases/latest/download/chengzicv-career-skills.zip"><strong>下载技能包</strong></a> ·
  <a href="https://chengzicv.com">在线改简历</a> ·
  <a href="https://assets.onlybuiltcounts.cn/chengzicv/chengzicv-demo.webm?v=v2">看官网短片</a>
</p>

<p align="center">
  <a href="https://assets.onlybuiltcounts.cn/chengzicv/mcp/c4b9b9864aeb/workbuddy.mp4"><img src="https://assets.onlybuiltcounts.cn/chengzicv/github/career-skills/chengzicv-resume-preview-80ab13d6e4e8.webp" width="100%" alt="看橙子简历在 WorkBuddy 里追问经历、改写简历"></a><br>
  <a href="https://assets.onlybuiltcounts.cn/chengzicv/mcp/c4b9b9864aeb/workbuddy.mp4">▶ 看 AI 怎么追问、改简历（WorkBuddy，45 秒）</a>
</p>

# ChengziCV Career Skills

「整理用户反馈」这六个字，怎么写才能让招聘方看出你的价值？

在 [WorkBuddy 演示](https://assets.onlybuiltcounts.cn/chengzicv/mcp/c4b9b9864aeb/workbuddy.mp4)里，橙子 AI 问了一个问题。

**「你整理的反馈，后来有用上吗？」**

求职者补充细节后，原来那六个字就能写成这样。

> 将 400 多条用户反馈归为 8 类，回访 15 名用户，提出的 3 条建议被产品团队采纳。

这是虚构的教学案例。换成你的经历，数字记不清可以跳过，先说清你做了什么、结果如何。

- **准备投简历**　发来旧简历和岗位要求，先拿到一版基于真实经历的修改稿和 ATS 关键词核对报告。缺什么、怎么补，逐项告诉你。
- **想冲更好的岗位**　对照同岗位案例，看看还缺哪段实践。补完后再改一版，附上面试官可能追问的问题。
- **拿到面试邀请**　用刚改好的简历练一场模拟面试。面试结束后，带着记录回来，逐题复盘哪里没讲清楚。

## 安装

[下载 ZIP](https://github.com/chengzicv/chengzicv-career-skills/releases/latest/download/chengzicv-career-skills.zip)，解压一次，将整个文件夹导入支持 Agent Skills 的客户端。也可以用命令行安装全部技能。

```sh
npx -y skills add chengzicv/chengzicv-career-skills -g --all
```

## 快速开始

安装后新开对话，选一句发给 AI。手头只有几句项目描述也能开始。

```text
我想找第一份实习。用 /chengzicv 帮我判断现在最该准备什么。
用 /chengzicv-resume 对照这份岗位要求改简历。缺少的事实先问我。
用 /chengzicv-interview-practice 追问我简历里最薄弱的项目，一次只问一题。
```

想连接官网上的简历？调用 [`/chengzicv-mcp`](chengzicv-mcp/SKILL.md)，按提示登录并确认授权。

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
