# Feige 个人工作台 Skills

集中维护个人工作台、自媒体工作台使用的 skills。每个 skill 独立放在 `skills/` 下，目录名与 `SKILL.md` 中的 `name` 保持一致，统一使用 `feige-` 前缀。

## 复制到 AI 输入框安装

将下面这段话复制到 Claude Code、Codex 等具备终端与本地文件操作能力的 AI 输入框：

```text
请从 https://github.com/WebJeffery/feige-agent-skills 安装 feige-ppt-master skill 到当前平台的个人技能目录，仅安装这个 skill，保留完整资源文件。请直接执行安装，完成后检查是否能被当前平台识别；如发现同名安装，先检查差异，保留我的本地修改。不要开始制作 PPT。
```

想先选择 skill，复制这一段：

```text
请列出 https://github.com/WebJeffery/feige-agent-skills 中可安装的 skills 及用途，让我选择需要的 skill，再仅将选中的 skill 安装到当前平台的个人技能目录。
```

WorkBuddy 的官方自定义技能入口是上传技能包，不能保证直接粘贴 GitHub 地址即可自动安装；其导入方式见 [安装指南](docs/installation.md#4-workbuddy选择一个-skill-打包上传)。

## 复制到终端安装

需要 Node.js 22.20+ 和可用的 Git。仓库内容需先提交并推送到 GitHub；私有仓库需先配置访问权限。

交互选择 skill 和目标平台（个人安装）：

```bash
npx skills add WebJeffery/feige-agent-skills -g
```

只安装 PPT skill 到 Claude Code：

```bash
npx skills add WebJeffery/feige-agent-skills --skill feige-ppt-master -a claude-code -g -y
```

只安装 PPT skill 到 Codex：

```bash
npx skills add WebJeffery/feige-agent-skills --skill feige-ppt-master -a codex -g -y
```

只查看可选 skills：

```bash
npx skills add WebJeffery/feige-agent-skills --list
```

替换 `--skill` 后面的名称即可安装其他 skill；删除 `-g` 则安装到当前项目。安装参数见 [Skills CLI 官方说明](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)。其 [支持的平台清单](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) 包含 Claude Code、Codex，但未列出 WorkBuddy；不要将 CodeBuddy 当作 WorkBuddy。

## 可选 Skills

| Skill | 用途 | 入口 |
| --- | --- | --- |
| `feige-ppt-master` | 创建可编辑 PPTX、重建和美化幻灯片、制作及填充模板、添加旁白与动画 | [SKILL.md](skills/feige-ppt-master/SKILL.md) |

## 使用 PPT skill

安装方法见 **[多平台安装指南](docs/installation.md)**：支持选择单个 skill，安装到 Claude Code、Codex，或打包后导入 WorkBuddy。包含 macOS / Linux、Windows 命令，以及项目级安装、更新和卸载说明。

安装后，在 Codex 中可用 `$feige-ppt-master` 调用，例如：

```text
使用 $feige-ppt-master，根据这份材料生成一份 10 页的中文产品介绍 PPT。
```

脚本需要 Python 3.10 或以上版本；若系统默认 `python3` 版本过低，请让工作台使用新版 Python（例如 `python3.12`）。按实际功能安装 [requirements.txt](skills/feige-ppt-master/requirements.txt) 中的依赖。图片生成、语音等外部服务配置见 [.env.example](skills/feige-ppt-master/.env.example)，真实密钥不要提交到仓库。

## 来源

`feige-ppt-master` 复制自 [PPT Master](https://github.com/hugohe3/ppt-master) 的 `skills/ppt-master/`，上游版本为 `6.10.0`，采用 [MIT 许可证](skills/feige-ppt-master/LICENSE)。本地调整为 skill 名称、入口标题和内部目录引用；保留上游版权、来源、赞助说明及数据格式标识。
