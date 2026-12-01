# Hugo’s Motion Design Skill

This skill distills lessons from Hugo’s years as a product designer and from designing interface motion for real products. It covers in-place changes, page transitions, expressive moments, starting durations, four Bézier presets, and independent opacity timing.


## Easing curves · 运动曲线

![Four Bézier presets plotted on the same scale. B1 overshoots to about 103 percent. 四条曲线使用相同坐标，B1 峰值约为 103%。](assets/hugos-motion-curves.png)

## Install

[Download the skill ZIP](downloads/hugos-motion-design.zip?raw=1). It uses the [Agent Skills format](https://agentskills.io/specification) and includes the [skill instructions](hugos-motion-design/SKILL.md).

For folder-based tools, unzip the download and copy the whole `hugos-motion-design` folder into one of the directories below. Create the directory if needed.

| Tool | Project directory | Personal directory | Use |
| --- | --- | --- | --- |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` | Select `/hugos-motion-design` in Agent chat. [Cursor docs](https://cursor.com/help/customization/skills) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | Run `/hugos-motion-design`. [Claude Code docs](https://code.claude.com/docs/en/skills) |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` | Ask Copilot to use `hugos-motion-design`. For cloud use, add the skill to the repository. [GitHub docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) |
| Codex | `.agents/skills/` | `~/.agents/skills/` | Mention `$hugos-motion-design`. [Codex docs](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) |

**Claude chat and Cowork.** Upload the ZIP directly in **Customize → Skills → + → Create skill → Upload a skill**, then enable the skill. If the upload option is missing, check whether code execution and file creation are enabled for your account. [Claude docs](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

For other Agent Skills hosts, use the same folder and follow the host’s installation instructions.

> Use Hugo’s Motion Design Skill to compare A1 and A2 for this panel reveal at 250 ms. Keep the travel distance and opacity settings fixed.

## 中文

这份 Skill 总结自 Hugo 多年的产品设计工作经验，以及实际产品项目中的界面动效设计案例。它按用户此刻需要感知的变化选择动效，覆盖同页布局变化、页面转场、庆祝时刻、时长起点、四条预设曲线，以及单独调整透明度的方法。

[下载 Skill 压缩包](downloads/hugos-motion-design.zip?raw=1)。在 Cursor、Claude Code、GitHub Copilot 或 Codex 里使用时，解压后把整个 `hugos-motion-design` 文件夹放进对应的项目目录或个人目录。

| 工具 | 项目目录 | 个人目录 | 使用方法 |
| --- | --- | --- | --- |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` | 在 Agent 聊天里选择 `/hugos-motion-design`。 |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | 输入 `/hugos-motion-design`。 |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` | 请 Copilot 使用 `hugos-motion-design`。云端使用时，把 Skill 加到项目仓库里。 |
| Codex | `.agents/skills/` | `~/.agents/skills/` | 在任务里提到 `$hugos-motion-design`。 |

**Claude 聊天和 Cowork。** 在 **Customize → Skills → + → Create skill → Upload a skill** 直接上传 ZIP，再启用这个 Skill。如果看不到上传入口，先检查账号是否已启用代码执行和文件创建功能。 [Claude 官方说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

其他支持 Agent Skills 的工具也可以使用同一个文件夹，按各平台的安装说明操作即可。

> 用 Hugo’s Motion Design Skill 给这段面板展开动效比较 A1 和 A2。时长固定为 250 毫秒，保持位移距离和透明度设置一致。

## Version history · 版本记录

[Changelog / 版本记录](CHANGELOG.md)

## License

[MIT](LICENSE)
