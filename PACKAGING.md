# ChengziCV 发布与安装包边界

## 单一来源

ChengziCV 各 Skill 的真实源文件位于本机统一 Skills 仓库中，与 `chengzicv-career-skills/` 同级。公开 GitHub 仓库是发布镜像，不作为另一份长期手工维护的源文件。

本机简历与案例工厂分别从 `chengzicv-resume-latest`、`chengzicv-case-factory-latest` 取源文件。导出与打包时统一转换为公开调用名 `chengzicv-resume`、`chengzicv-case-factory`，同步转换入口 name、默认调用名和正文相对路径；公开仓库自身仍可直接构建。历史版本只保留在 Git 中，恢复方法见 [历史版本恢复](HISTORY.md)。

当前公开包包含 13 个组件：

- 官网 MCP 安装与连接：`chengzicv-mcp`。
- 总入口：`chengzicv`；
- 求职执行：`chengzicv-profile`、`chengzicv-career`、`chengzicv-resume`、`chengzicv-job-greeting`、`chengzicv-interview-prep`、`chengzicv-interview-script`、`chengzicv-interview-mock`、`chengzicv-interview-practice`、`chengzicv-interview-review`、`chengzicv-case-factory`；
- 更新入口：`chengzicv-update`。

`chengzicv-light-business-intake` 与 `chengzicv-role-teardown` 是内部工具，不进入 C 端公开仓库、GitHub Release 或 SkillHub 包。

## 用户运行文件

每个 Skill 只分发运行时会使用的内容：

- `SKILL.md` 与 `agents/openai.yaml`；
- 首次使用的 `onboarding/`；
- 按条件读取的 `references/`；
- 确定性校验所需的 `scripts/`、`schemas/`、`runtime/`、`scorecards/` 与 `prompts/`；
- 实际产物需要复制的 `assets/`；
- 总入口的 `workspace/README.md`，不分发工作区中的档案、上传材料、产出和当前用户指针。

总入口的 `references/journey-contract.md` 属于运行契约，随 `chengzicv` 分发。不要把 `.DS_Store`、缓存、真实候选人材料、临时输出、历史测试报告或本地密钥放进安装包。SkillHub 不接受无扩展名的 `LICENSE`，许可证通过根 `SKILL.md` 的 `license: MIT` 声明，完整文件保留在 GitHub 仓库。

## 两种发布包

运行 `python3 tools/build_release.py` 会从同一份源码生成两种确定性 ZIP：

1. `dist/skills/chengzicv-career-skills.zip`：GitHub Release 与 WorkBuddy 等手工安装场景使用。只保留一个外层 ZIP；解压后是 `chengzicv-career-skills/` 总目录和 13 个完整 Skill 文件夹，不允许再嵌套 ZIP。
2. `dist/skillhub/chengzicv-career-skills-<version>.zip`：SkillHub 使用。根目录是带平台元数据的 `SKILL.md`，其余公开成员位于 `skills/` 下。

### SkillHub 概述与执行入口

SkillHub 优先展示根目录的 `SKILL.md`，不会因补充 `README.md` 而切换概述。因此打包时分别生成：

- `SKILL.md`：保留总入口的触发元数据；从本仓库 `README.md` 提取项目介绍、Logo、13 个入口用途和开场示例，生成精简的标准 Markdown 概述。详细方法、客户端说明和隐私边界链接回 GitHub，不维护第二份介绍正文。
- `WORKFLOW.md`：完整保留总入口原有正文，只把兄弟 Skill 路径转换为包内的 `skills/` 路径。与入口放在同级，保持 onboarding 与 references 的相对路径有效。概述明确要求 AI 处理任务前先完整读取执行流程。

GitHub 首页使用 `assets.onlybuiltcounts.cn/chengzicv/brand/` 已发布的深浅色标志，演示预览放在 `chengzicv/github/career-skills/`。更换浅色标志时同步更新 `README_LOGO_URL`。打包脚本只把这个确切地址映射到本地原图 `assets/chengzicv-logo-light.webp`，构建时不下载外部图片。

SkillHub 继续使用版本标签下的 `assets/chengzicv-logo-skillhub.svg`。它给本地原图添加 280px 宽的显示容器。更换原图时运行 `python3 tools/build_release.py --prepare-assets` 并一同提交生成的 SVG。常规构建会拒绝过期文件。

发布前执行 `python3 -m unittest discover -s tools -p 'test_*.py'`，再构建并运行 `verify_release.py`。验证涵盖 13 个公开入口、执行规则完整保留、全部运行文件内容、包内相对链接以及平台元数据。缺失 README 必需章节或公开入口时构建必须失败，避免静默遗漏。

运行 `python3 tools/verify_release.py` 检查版本、公开成员、内部工具隔离、ZIP 结构和危险文件。发布前必须同时通过构建与验证。

## 同步公开的求职技能仓库

[橙子简历组织首页](https://github.com/chengzicv) 在 [chengzicv/.github 的 profile/README.md](https://github.com/chengzicv/.github/blob/main/profile/README.md) 独立维护。更新求职技能时，只同步公开套件。旧命令需要去掉 `--org-profile` 及其路径。

```sh
git clone git@github.com:chengzicv/chengzicv-career-skills.git <公开包目录>
python3 <统一Skills仓库>/chengzicv-career-skills/tools/sync_public_repo.py <公开包目录>
```

`sync_public_repo.py` 只同步公开清单、README、依赖与发版文件，不复制内部 To B Skill、真实候选人材料或统一 Skills 仓库中的其他内容。同步后先查看 `git diff`，再构建和提交。

## GitHub 发版

根目录 `VERSION` 使用 SemVer。Git tag 必须与它一致：

```bash
python3 tools/build_release.py
python3 tools/verify_release.py
git push origin main
git tag vX.Y.Z
git push origin vX.Y.Z
```

### 版本号与对用户的编号

用户看到的迭代次数和发版工具使用的版本号分别维护。

- **第 N 版** 记录面向用户的技能迭代次数，取自 README「更新日志」第一条。
- **`1.M.x`** 用于版本发布，写入 `VERSION`、Git 标签和 SkillHub 元数据。

历史上的 `1.2.2`、`1.3.0`、`1.4.0` 是第 3 次左右的公开发布，和第 12/13/14 次技能迭代只是偶然对齐，不要当成换算关系。

规则：

- 每次公开发布，README「更新日志」**必须新增一条「第 N 版」**，N 递增；这是用户看到的唯一编号，也是 Release 标题的来源。
- 同一次迭代内的小修补只动 `VERSION` 的 patch，不新增「第 N 版」。
- Release 标题由工作流从 README 第一条「第 N 版」解析生成，不要手写，避免两个号漂移。
- 不要在 README、Release 说明或对外文案里出现 `v1.4.0` 这类 SemVer 串；技术记录（CHANGELOG、git tag）里保留。

推送 `v*` 标签后，GitHub Actions 会重新校验版本、构建安装包，并自动创建 Release。不要提交 `dist/`。

## SkillHub 发版

GitHub Release 验证通过后，再发布同一提交构建出的 SkillHub ZIP：

```bash
skillhub publish dist/skillhub/chengzicv-career-skills-X.Y.Z.zip \
  --version X.Y.Z \
  --changelog "本次更新说明" \
  --dry-run

skillhub publish dist/skillhub/chengzicv-career-skills-X.Y.Z.zip \
  --version X.Y.Z \
  --changelog "本次更新说明"

skillhub verify '@user_1f99808e/chengzicv-career-skills@X.Y.Z' \
  --zip dist/skillhub/chengzicv-career-skills-X.Y.Z.zip
```

平台版本、根 `SKILL.md` 的 `version` 和 GitHub `VERSION` 必须一致，禁止再用 `--version` 覆盖出“平台版本已升级、包内版本未升级”的版本。

## 开发仓库保留内容

以下内容可以保留在开发仓库，但不放进单个用户 Skill：

- `evals/` 中的触发、回归和端到端评测；
- 依赖审计、发布清单和设计记录；
- 历史基准输出与测试报告；
- `dist/` 中的本地构建产物。

已经被真实失败证明、会改变 Agent 行为的规则，应写进 `SKILL.md` 或对应 Reference；测试这些规则的案例留在开发仓库。
