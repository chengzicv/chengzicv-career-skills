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
  <a href="https://chengzicv.com">在线改简历</a>
</p>

# ChengziCV Career Skills

## 从改简历到面试，六步怎么走？

1. **看懂筛选标准。** 对比普通公司和中大厂的简历案例，看看目标岗位要求你把项目做到什么程度。
2. **改出求真版简历。** 发来旧简历、PPT 或作品，按你做过的事改出第一版。附一份 ATS 核对报告，写清岗位关键词匹配了哪些、还缺什么、怎么补。
3. **准备冲高版简历。** 对照目标岗位的参考案例补经历、做实操。补完再改第二版，附一份面试追问小抄，帮你讲清项目里的难点和个人贡献。
4. **开始投递。** 改好 BOSS 直聘的在线简历，针对不同岗位写打招呼的话和后续跟进消息。
5. **练面试，做复盘。** 收到面试邀请就发来岗位描述，先了解公司、行业和岗位，按需准备作品集，再模拟面试。面完带着记录回来，逐题复盘。
6. **随时聊职业规划。** 不知道选哪个方向，或投了很多份简历都没回音，随时可以停下来聊下一步。

有材料就从第 2 步开始。还没准备好？安装后发一句「用 /chengzicv 从第 1 步开始」。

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
