# scene-web-design

适用于支持 [Agent Skills](https://agentskills.io/) 规范的 AI 智能体，覆盖网页设计、前端实现与界面评审。根据用户要完成的任务组织信息，沿用项目的视觉体系，并在交付前检查布局、交互和可读性。

例如，给已有的采购系统增加合同审阅页时，Skill 会保留现有字体、颜色和组件。法务需要核对条款时，优先考虑双栏比对。运营需要找出即将到期的合同时，优先考虑可筛选的表格和详情面板。

## 安装

将仓库克隆到所用智能体的技能目录中，保留完整目录结构。

```sh
# 在智能体的技能目录中执行
git clone https://github.com/kinhxx/scene-web-design.git scene-web-design
```

也可以下载 ZIP 并解压。确认目录结构为 `scene-web-design/SKILL.md`，并保留同级的 `references/`。若目标目录已存在，请先备份本地修改。

[SKILL.md](SKILL.md) 是通用入口。核心指令与参考资料不依赖特定模型、SDK 或 API。`agents/openai.yaml` 是可选的客户端配置，其他智能体可以忽略。

## 调用方式

在智能体加载技能后，可直接用自然语言指定技能。自动匹配、安装位置和快捷命令取决于所用客户端。

> 使用 scene-web-design 设计项目管理页面，优先沿用已有组件、配色和交互习惯。

<details>
<summary>Codex 安装与调用示例</summary>

```sh
git clone https://github.com/kinhxx/scene-web-design.git "${CODEX_HOME:-$HOME/.codex}/skills/scene-web-design"
```

在新会话中输入 `$scene-web-design` 可显式调用。

</details>

## 使用示例

**改造已有系统**

> 使用 scene-web-design 优化库存台账。沿用现有组件，让采购员能快速找出低于安全库存的物料，批量标记跟进。保留原有筛选条件。

**比较设计方案**

> 使用 scene-web-design 为同一组合同数据设计两种审阅界面。一种支持连续处理多份合同，另一种方便逐条核对原文。说明各自适合的使用场景。

**设计品牌网站**

> 使用 scene-web-design 为一款桌面音箱设计产品页。首屏突出材料与轮廓，滚动时展示结构细节，减少动态效果时仍能看到完整内容。

**只做评审**

> 使用 scene-web-design 评审当前页面的视觉层级、移动端布局和键盘操作。按影响排序，给出修改建议，暂不改代码。

## 参考资料

| 资料 | 用途 |
| --- | --- |
| [Skill 入口](SKILL.md) | 任务匹配、执行步骤和资料选择 |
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
