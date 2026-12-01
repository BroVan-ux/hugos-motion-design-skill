# Changelog

For every update, record the concrete change to the skill, installation package, or documentation under **Unreleased** before pushing. When publishing a version, move those entries under the version number and date. Keep earlier entries as the release history.

每次推送前，把 Skill、安装包或文档的实际变化补到 **Unreleased**。发布新版本时，把这些条目归入对应的版本号和日期，并保留历史记录。

## 1.0.1 (2026-12-01)

- **List edge bounce.** The skill now calls for a rubber-band effect when scrolling past either end of a scrollable list. Use the native effect when available, preserve normal scrolling and momentum, and skip custom bounce when reduced motion is on. [Skill guidance](hugos-motion-design/SKILL.md#rubber-band-bounce-at-list-edges)
- **Easing curve chart.** The README includes an English chart that compares A1, A2, B1, and B2 on a common scale. Each card shows the exact Bézier parameters and one line describing where to use the curve. B1’s roughly 103% peak makes its overshoot visible. [Chart](assets/hugos-motion-curves.png)

- **列表边界回弹。** 列表滚到首尾后继续往外拉时加入橡皮筋回弹。优先使用原生效果，保留正常滚动和惯性。开启「减少动态效果」时跳过自定义回弹。
- **四条曲线对照图。** README 新增英文版 A1、A2、B1、B2 同尺度曲线图。每张卡片展示曲线参数和一行适用场景，B1 标出了约 103% 的峰值。

## 1.0.0 (2026-12-01)

First public version.

- Choose between in-place layout changes and page transitions based on the user's task.
- Use starting durations for immediate feedback, routine transitions, and larger movements.
- Choose from four Bézier presets for everyday interactions and expressive moments.
- Tune opacity separately, coordinate related elements, and compare settings in an animation preview.
- Install with the bilingual guide for Cursor, Claude Code, Claude chat and Cowork, GitHub Copilot, and Codex. The skill ZIP can be uploaded directly to Claude.
