# 多平台安装指南

要直接复制到 AI 输入框安装，或使用一行终端命令选择 skill，请先看 [README 快速安装入口](../README.md#复制到-ai-输入框安装)。以下是需要手动安装时的详细步骤。

本仓库按 skill 分发，**只安装你需要的目录**。以下以 `feige-ppt-master` 为例；以后新增 skill 时，将示例中的名称替换为 `skills/` 下对应目录名即可。

## 1. 准备仓库，选择 skill

先下载并解压本仓库，或克隆到本机，再用终端进入仓库根目录 `personal-agent-skills/`。下面所有打包和安装命令都从这里执行。

当前可选：

| 名称 | 用途 |
| --- | --- |
| `feige-ppt-master` | PPT 制作、美化、重建、模板填充、旁白与动画 |

查看其他可安装项：macOS / Linux 执行 `ls skills`；Windows PowerShell 执行 `Get-ChildItem skills -Directory`。

完整复制 skill 文件夹，保留 `SKILL.md`、脚本、工作流、模板、许可证等文件。不要只复制 `SKILL.md`，也不要把整个仓库当成一个 skill 安装。

## 2. 选择平台和安装范围

| 平台 | 个人安装：本机跨项目使用 | 项目安装：仅目标项目使用 | 调用方式 |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/<名称>/` | `<项目>/.claude/skills/<名称>/` | `/feige-ppt-master` |
| Codex | `~/.agents/skills/<名称>/` | `<项目>/.agents/skills/<名称>/` | `$feige-ppt-master` |
| WorkBuddy | 在技能页面上传所选 skill 的 ZIP 包 | 本指南采用官方上传入口 | 在对话中明确指定 skill 名称 |

Claude Code 的本地目录安装与 Claude 网页版 / Cowork 的账户技能管理不同。目录和命令规则见 [Claude Code 官方文档](https://code.claude.com/docs/en/skills)。Codex 的目录规则见 [OpenAI 官方文档](https://learn.chatgpt.com/docs/build-skills)。

以下操作只复制所选 skill；Python 依赖及外部服务需要另外配置，见第 6 节。

## 3. Claude Code / Codex：安装单个 skill

### macOS / Linux

进入仓库根目录后，复制下面整段执行。修改 `skill` 选择技能，修改 `platform` 选择平台：

```bash
(
  skill="feige-ppt-master"
  platform="codex"  # 改成 claude 则安装到 Claude Code

  case "$platform" in
    codex) target_root="$HOME/.agents/skills" ;;
    claude) target_root="$HOME/.claude/skills" ;;
    *) echo "平台只支持 codex 或 claude"; exit 1 ;;
  esac

  source_dir="$PWD/skills/$skill"
  target_dir="$target_root/$skill"
  if [ ! -f "$source_dir/SKILL.md" ]; then
    echo "未找到 skill，请检查名称，并在仓库根目录执行"; exit 1
  fi
  if [ -e "$target_dir" ] || [ -L "$target_dir" ]; then
    echo "目标已存在，请先按更新说明备份：$target_dir"; exit 1
  fi
  mkdir -p "$target_root" && cp -R "$source_dir" "$target_dir" || exit 1
  echo "已安装到：$target_dir"
)
```

项目级安装：将所选 `case` 分支中的 `target_root` 改为目标项目的绝对路径，例如 `/你的项目/.agents/skills`（Codex）或 `/你的项目/.claude/skills`（Claude Code），仍从本仓库根目录执行。不要同时在个人目录和项目目录安装同名 skill，以免出现重复或优先级混淆。

### Windows PowerShell

进入仓库根目录后执行：

```powershell
& {
    $skill = "feige-ppt-master"
    $platform = "codex" # 改成 claude 则安装到 Claude Code

    switch ($platform) {
        "codex" { $targetRoot = Join-Path $HOME ".agents/skills" }
        "claude" { $targetRoot = Join-Path $HOME ".claude/skills" }
        default { throw "平台只支持 codex 或 claude" }
    }

    $sourceDir = Join-Path (Get-Location).Path "skills/$skill"
    $targetDir = Join-Path $targetRoot $skill
    if (!(Test-Path -LiteralPath (Join-Path $sourceDir "SKILL.md"))) {
        throw "未找到 skill，请检查名称，并在仓库根目录执行"
    }
    if (Test-Path -LiteralPath $targetDir) {
        throw "目标已存在，请先按更新说明备份：$targetDir"
    }
    New-Item -ItemType Directory -Path $targetRoot -Force -ErrorAction Stop | Out-Null
    Copy-Item -LiteralPath $sourceDir -Destination $targetDir -Recurse -ErrorAction Stop
    Write-Host "已安装到：$targetDir"
}
```

项目级安装：将所选分支的 `$targetRoot` 改成 `"D:\你的项目\.agents\skills"` 或 `"D:\你的项目\.claude\skills"`。

安装后新建会话。在 Claude Code 中输入 `/feige-ppt-master`；在 Codex 中输入 `$feige-ppt-master` 或从技能选择器选择。如果尚未出现，重启对应客户端后再检查。

## 4. WorkBuddy：选择一个 skill 打包上传

使用官方的「上传技能」入口，不依赖未经确认的本地安装目录。操作依据见 [WorkBuddy 官方技能文档](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)。

1. 打开仓库的 `skills/` 目录，只选择要安装的 `feige-ppt-master` 文件夹。
2. macOS 在访达中右键选择「压缩」；Windows 在资源管理器中右键选择「压缩为 ZIP 文件」（不同系统版本名称可能不同）。Linux 或偏好命令行的用户，可在仓库根目录运行下面的命令（需要已安装 `zip`）。每次打包前，先移走此前生成的同名 ZIP，避免旧文件残留在压缩包中。

   ```bash
   # 在仓库根目录执行；修改 skill 即可打包其他技能
   (
     skill="feige-ppt-master"
     cd skills || exit 1
     zip -r "../$skill.zip" "$skill" -x '*/__pycache__/*' '*.pyc' '*/.DS_Store'
   )
   ```

3. 检查 ZIP 内部结构，应为 `feige-ppt-master/SKILL.md`，同级还包含 `scripts/`、`references/` 等资源。不要额外包含 `personal-agent-skills/skills/`。
4. 打开 WorkBuddy 左侧「专家·技能·连接器」→「技能」→「添加技能」→「上传技能」，选择刚生成的 ZIP。
5. 在「已安装」中确认 `feige-ppt-master` 已启用，再新建任务，输入：

   ```text
   使用 feige-ppt-master 技能，根据这份材料生成一份 10 页的中文产品介绍 PPT。
   ```

打包前确认文件夹中没有真实 `.env` 密钥文件、虚拟环境或生成的私人资料；随包提供的 `.env.example` 是配置示例，应保留。ZIP 上传后的脚本依赖仍需在实际执行环境中准备。

## 5. 其他支持 Agent Skills 的平台

如果平台支持 `SKILL.md`，按其官方方式导入所选 skill 文件夹或 ZIP，保留内部结构。不同平台的发现目录、调用符号和脚本执行能力可能不同，不能直接套用 Claude Code / Codex 的目录。安装成功仅代表被识别；PPT skill 还需要平台能够读取资源、执行 Python 并保存输出文件。

## 6. PPT skill 的运行环境

`feige-ppt-master` 的脚本需要 **Python 3.10+**。先检查运行脚本的 Python 版本；若系统 `python3` 仍为 3.9，应让平台明确使用新版解释器。下面用 Python 3.12 举例，在已安装的 skill 目录中执行。

macOS / Linux：

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/attribution_guard.py
.venv/bin/python scripts/project_manager.py --help
```

Windows PowerShell：

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe scripts/attribution_guard.py
.\.venv\Scripts\python.exe scripts/project_manager.py --help
```

请让平台使用该虚拟环境的 Python 绝对路径执行脚本。`requirements.txt` 列出多种功能依赖，也可根据文件注释按需安装。图片、语音等外部服务按 [.env.example](../skills/feige-ppt-master/.env.example) 配置所需选项；安装 skill 不会自动配置 API 密钥。

上述两条检查命令分别验证包内归属信息完整性和项目管理命令能否启动，不代表已经完成实际 PPT 生成或外部模型验证。

## 7. 更新、卸载与排查

- **更新 Claude Code / Codex 安装**：关闭使用该 skill 的任务，将旧 skill 文件夹移到加载目录之外备份，再按安装步骤复制新版本。不要直接合并目录，以免残留旧文件。自行配置的密钥和虚拟环境需单独保留；复制安装不会随本仓库自动更新。
- **更新 WorkBuddy 安装**：重新打包所选 skill，通过技能管理界面更新；如果版本未提供覆盖入口，先卸载旧版本再上传新版。
- **卸载 Claude Code / Codex 安装**：只移除安装目录中的对应 skill 文件夹，之后新建会话。
- **卸载 WorkBuddy 安装**：在「已安装」中找到对应技能，通过「…」→「卸载」操作。
- **找不到 skill**：检查最终路径是否直接包含 `<名称>/SKILL.md`、是否选择了正确平台和范围；WorkBuddy 还需检查是否已启用。
- **运行缺少模块或版本报错**：检查平台实际调用的 Python，确认依赖装在同一个解释器环境中。
- **归属信息完整性检查失败**：重新复制完整 skill，包括 `LICENSE`、`SPONSORS.md`、`SPONSORS_CN.md`，不要遗漏归属信息文件。

平台入口和目录规则核对日期：2026-11-29。实际界面如有调整，以各平台官方文档和客户端提示为准。
