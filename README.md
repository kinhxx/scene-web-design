# scene-web-design

面向应用、网页和工具的设计技能。根据用户的任务、设备和输入方式设计操作流程，再确定布局、信息密度、颜色和动效。

## 复制给 Agent 安装

把下面整段发给能访问终端和文件系统的 Agent。

```text
请帮我安装 scene-web-design 设计技能。
仓库地址：https://github.com/kinhxx/scene-web-design

请识别你当前使用的客户端，按它支持的方式安装到我的个人技能目录，让其他项目也能使用。
保留完整的 references/ 目录。如果已有同名技能，先检查本地修改，不要直接覆盖。
安装后确认 SKILL.md、references/platforms.md 和 references/check.md 可读取，告诉我安装位置、是否需要重启，以及怎样调用。
```

## 命令行安装

有 Node.js 的用户也可以通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装。任选一种即可。

**交互式安装**　跟随提示选择客户端和安装范围。

```sh
npx skills add kinhxx/scene-web-design
```

**安装到当前项目**　以下命令同时为 Claude Code 和 Codex 安装。

```sh
npx skills add kinhxx/scene-web-design -a claude-code -a codex -y
```

**个人安装**　跨项目使用，按所用客户端选择一条。

```sh
# Claude Code
npx skills add kinhxx/scene-web-design -a claude-code -g

# Codex
npx skills add kinhxx/scene-web-design -a codex -g
```

<details>
<summary>不用 Node.js，手动安装</summary>

在 [Claude Code](https://code.claude.com/docs/en/skills) 本地环境中，可直接克隆到个人技能目录。

```sh
git clone https://github.com/kinhxx/scene-web-design.git ~/.claude/skills/scene-web-design
```

其他支持 [Agent Skills](https://agentskills.io/) 的客户端可[下载 ZIP](https://github.com/kinhxx/scene-web-design/archive/refs/heads/main.zip)，解压后将文件夹改名为 `scene-web-design`，放入对应客户端的技能目录。确保 `SKILL.md` 位于该文件夹第一层，并保留 `references/`。

</details>

## 第一次使用

在项目里打开新会话，试试这条只做评审的指令。

```text
请使用 scene-web-design 评审当前项目首页，找出最影响用户完成任务的三个问题，给出具体改法，先不要改代码。
```

也可以在 Claude Code 中输入 `/scene-web-design`，或在 Codex 中输入 `$scene-web-design`，后面接你的任务。

## 使用示例

**跨平台工具**

> 使用 scene-web-design 为图片裁剪工具设计手机和桌面两种操作方式。保留原图，允许用户调整选区、撤销误操作并导出副本。

**命令行工具**

> 使用 scene-web-design 评审一个批量图片转换命令。检查交互模式下如何预览输出路径，脚本模式下如何区分结果、错误和部分失败，并举例说明如何只重试失败文件。

**改造已有系统**

> 使用 scene-web-design 优化库存台账。沿用现有组件，让采购员能快速找出低于安全库存的物料，批量标记跟进。保留原有筛选条件。

**比较设计方案**

> 使用 scene-web-design 为同一组合同数据设计两种审阅界面。一种支持连续处理多份合同，另一种方便逐条核对原文。说明各自适合的使用场景。

**设计品牌网站**

> 使用 scene-web-design 为一款桌面音箱设计产品页。首屏突出材料与轮廓，滚动时展示结构细节，减少动态效果时仍能看到完整内容。

**参考真实项目**

> 使用 scene-web-design，先阅读 https://www.ag-grid.com/javascript-data-grid/row-selection-multi-row/ 中关于全选范围的说明，再设计库存表格的批量选择。说明筛选和翻页如何影响选择范围。

## 参考资料

使用外部案例时，Agent 会先打开选定的项目链接，查看相关页面或官方文档，再说明借鉴了哪些细节。查看实时页面需要客户端支持联网和浏览。

| 资料 | 用途 |
| --- | --- |
| [Skill 入口](SKILL.md) | 任务匹配、执行步骤和资料选择 |
| [平台与任务](references/platforms.md) | 手机、桌面、Web 和终端等环境下的操作逻辑与视觉取舍 |
| [设计原则](references/principles.md) | 23 组设计判断与正反例 |
| [共享主题](references/colors.md) | 4 套基础主题、颜色角色与对比关系 |
| [经典网页](references/examples.md) | 页面结构、首屏色彩占比和 CSS 色值 |
| [视觉与动效](references/styles.md) | 8 个视觉方向及交互案例 |
| [企业产品官方参考](references/enterprise.md) | 项目管理、AI 工作流、数据分析、文件管理与知识检索 |
| [交付自检](references/check.md) | 按任务范围检查内容、状态、响应式布局与可访问性 |

## 离线手册

下载仓库后，用浏览器打开以下 HTML 文件即可查看，无需安装前端依赖。

- [界面设计正反例](references/design.html)　并排查看同一任务的不同设计。
- [网页配色手册](references/colors.html)　固定主题比较页面，或切换主题并复制 CSS 变量。
- [视觉与交互样例](references/styles.html)　操作材质切换、三维视角、连续转场等示例。
