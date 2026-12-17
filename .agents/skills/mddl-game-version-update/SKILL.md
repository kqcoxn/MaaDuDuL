---
name: mddl-game-version-update
description: 更新 MaaDuDuL 的游戏活动版本名称、强相关 emoji 图标及多语言界面文案。用于游戏新活动或版本轮换时同步修改窗口标题、任务名、任务简介、更新日志及 OCR 识别词，并检查繁中覆盖层；不用于项目自身版本号或 MaaFramework/MFAA 依赖维护（见 mddl-version-maintenance）。
---

# MaaDuDuL 游戏版本名称更新

本 skill 负责游戏主题活动/版本轮换时的名称、emoji 图标与配套文案更新。项目自身版本号（如 `v1.7.0`）及依赖工具链维护请使用 `mddl-version-maintenance`。

## 1. 选定 emoji 图标

每次更新必须为新活动挑选一个与标题强相关的 emoji，作为本版本的视觉标识：

- 优先分析活动标题的核心意象与动词/名词主题（例如审判庭→`⚖️`、女仆清扫→`🧹`、冰雪→`❄️`、企鹅海浪→`🐧`）。
- **如果用户提供了活动封面或游戏大厅截图**：结合截图中的人物装扮、道具、场景氛围和副标题来判断封面想表达的核心意象，确保 emoji 与标题及画面主题一致。
- 优先选用单个通用、渲染稳定的 emoji，避免使用复杂 ZWJ 组合或肤色修饰序列，防止在 Avalonia/MFAA 界面中显示异常。

## 2. 逐处更新名称与图标

严格区分 **带 emoji** 与 **不带 emoji** 的位置，避免在任务标识或 OCR 识别词中混入图标。

### 2.1 带 emoji 图标的位置

1. **多语言界面配置**（`locales/`）
   - [locales/interface_zh.json](../../../locales/interface_zh.json)：
     - `"活动1"`：`<emoji><简体活动名>【活动】`
     - `"project_title"`：保留现有项目版本号不变，仅替换末尾游戏版本为 `游戏版本：<emoji><简体活动名>`
   - [locales/interface_zh_tw.json](../../../locales/interface_zh_tw.json)：
     - `"活动1"`：`<emoji><繁中活动名>【活動】`
     - `"project_title"`：保留现有项目版本号不变，仅替换末尾游戏版本为 `遊戲版本：<emoji><繁中活动名>`
   - [locales/interface_en.json](../../../locales/interface_en.json)：
     - `"活动1"`：`<emoji><英文活动名> [Event]`
     - `"project_title"`：保留现有项目版本号不变，仅替换末尾游戏版本为 `Game Version: <emoji><英文活动名>`

2. **任务简介文档**（`resource/descs*/daily/activity_daily.md`）
   - [resource/descs/daily/activity_daily.md](../../../resource/descs/daily/activity_daily.md)：首行改为 `## **<emoji><简体活动名>**`
   - [resource/descs_zh_tw/daily/activity_daily.md](../../../resource/descs_zh_tw/daily/activity_daily.md)：首行改为 `## **<emoji><繁中活动名>**`
   - [resource/descs_en/daily/activity_daily.md](../../../resource/descs_en/daily/activity_daily.md)：首行改为 `## **<emoji><英文活动名>**`

3. **更新日志**（[resource/Changelog.md](../../../resource/Changelog.md)）
   - 在当前版本的 `## 主要内容` 下（如 `- **更新适配**` 或 `- **版本适配**`）记录 `- <emoji><简体活动名>`（若已有 `活动名` 占位条目则直接替换）。

### 2.2 不带 emoji 的位置（纯文本 / 识别词）

1. **任务定义名称**（[tasks/daily/activity_daily.json](../../../tasks/daily/activity_daily.json)）
   - `"name"` 字段改为 `每日活动作战-<简体活动名>`（**不加 emoji**；界面显示名通过 `"label": "$活动1"` 自动引用带 emoji 的译文）。
2. **Pipeline 活动识别词**（[resource/base/pipeline/日常任务/每日活动作战.json](../../../resource/base/pipeline/日常任务/每日活动作战.json)）
   - 检查 `每日活动作战_检查开始` 等节点的 OCR `expected`（**不加 emoji**），确保与游戏活动界面左上角实际显示的纯文本或核心关键词一致。
3. **繁中术语映射**（[agent/customs/maahelper/zh_hant.py](../../../agent/customs/maahelper/zh_hant.py)）
   - 仅当国际服繁中活动名与简体用词不同（非单纯简繁字形差异）时，才在 `TERMS` 中补充纯文本映射（**不加 emoji**）。

## 3. 多语言核对与繁中覆盖层同步

1. **译名核对**：
   - 简体中文以国服活动标题或用户提供截图为准；
   - 繁体中文核对简繁字形差异，必要时检查 `agent/customs/maahelper/zh_hant_chars.json`（或 `tools/gen_zh_hant.py` 的 `AMBIGUOUS`）是否包含新活动名中的繁简对应字；
   - 英文优先检索确认国际服官方活动名称，再落入 `interface_en.json` 与 `descs_en`。
2. **同步繁中 Pipeline**：
   - 若本次改动了国服 `resource/base/pipeline/`（如 `每日活动作战_检查开始` 的 `expected`），执行：
     ```sh
     uv run --frozen --no-sync python tools/gen_zh_hant.py
     ```
   - 运行后检查 `git diff resource/zh_hant/`，确认目标活动节点已同步更新；若仅因字典序重排产生了无关文件 diff，可按需只保留实际变更的文件。

## 4. 联动检查与验证

1. **旧版本残留排查**：检索旧活动名称与旧 emoji，确认 `locales/`、`tasks/`、`resource/descs*/`、`resource/Changelog.md` 与 `resource/zh_hant/` 均无遗漏。
2. **按需联动活动资源适配**（仅当本次同时涉及活动玩法/图片更新时，遵循 `mddl-activity-daily-adapt` 核对）：
   - 入口图标 `resource/base/image/activity/entry/main.png`（及备用入口图）；
   - `每日活动作战.json` 中的活动标题、弹窗屏蔽 ROI、关卡入口、按钮 ROI 与点击坐标。
3. **静态检查**：
   - 执行 `yarn run check`，确认版本声明、格式及 Interface/Pipeline Schema 校验通过。
   - 可选执行 `yarn check:maa` 排查是否存在未知图片或未知任务引用（注意忽略仓库既有的重复路由提示，若发现新错误需明确报告）。
4. **遵循仓库红线**：不执行 `yarn dev`，不自动构建测试环境，不修改 `/MFAAvalonia`。
