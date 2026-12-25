# ui-spec

看真实产品、定 UI 规格的 skill：用户说要做什么界面，agent 去看成熟产品实际怎么做，交一份每条都能核对依据的规格报告。

## 职责范围

界面该做成什么样、依据是什么，归这里；产品值不值得做、代码怎么写不归。

- 负责：
  - 选参考产品，亲眼看真实界面取证
  - 逐个界面定规格，每条标证据档、能点到依据
  - 交付用户读第一屏、开发 agent 读规格的报告
- 不负责：
  - 产品方向、定价：不回答，界面取决于它时写清每种情况下界面怎么变
  - 写代码：归开发 agent
  - 完整效果图、可点的原型：以报告为准另做
  - 安装、登录、付费、提供设备或账号：归用户，一次列清要他做什么

## 完成标准

没有自动检查。改了 `skills/ui-spec/` 后，按 [evals/evals.json](evals/evals.json) 重跑相关场景，对比改前改后的报告，每条 `expect` 都满足才算完成；报告里的数值和截图抽几条回到原产品核对。

## 硬约束

- `skills/ui-spec/` 只放装给用户的文件，评测放仓库根的 `evals/`（无检查）。
- 仓库是公开的：调研报告和别人产品的截图不进仓库；`assets/` 只放评测题的报告画面，不含第三方图形界面（无检查）。
- SKILL.md 只写通用方法，不限定平台、调研规模或取证工具，不写作者本人的环境（无检查）。
- 隐式调用两处都关：SKILL.md 的 `disable-model-invocation: true`、`agents/openai.yaml` 的 `allow_implicit_invocation: false`（无检查）。
- 两种语言的 README 一起改（无检查）。

## 先问人

- 改 `skills/ui-spec/`：先复制一份改前的目录，改完重跑至少 2 条相关场景对比；skill 经软链装进 `~/.claude/skills/`、`~/.agents/skills/`，改动保存后，新会话就会用到。
- 改证据分档的名字或含义：SKILL.md、两份 README 和用户已有的报告都在用。

## 做什么读什么

| 任务 | 读 |
| --- | --- |
| 改调研步骤、证据规则、报告要求 | skills/ui-spec/SKILL.md |
| 加或改场景 | evals/evals.json |
| Codex 下的显示名和隐式调用 | skills/ui-spec/agents/openai.yaml |

## 坑

- 跑场景时测试者读到了 `evals.json` 里的 `expect`：结果不算独立；只给它 SKILL.md 和 `turns` 里的那句话。
- 在本仓库目录里跑场景：截图工具遇到相对路径，会把图存进源码目录。把 `evals/files/` 复制到临时目录，在副本里跑，跑完用 `git status` 看有没有多出文件。
- `assets/` 的两张图来自 SM3 场景的报告：报告的版式变了，两份 README 的图和图注跟着换。
