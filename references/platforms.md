# 平台与任务

按平台选择输入与导航惯例，再按任务选择操作方式。只读当前问题涉及的行。

## 平台决定输入、导航和空间

| 运行环境 | 操作决策 | 视觉取舍 | 原始指南 |
| --- | --- | --- | --- |
| 手机原生应用 | 常用动作放在易触达处，保留系统返回，关键手势有可见入口。处理中断、软键盘与草稿恢复 | 放大文字时优先保留任务名称、关键数值和操作。热区可大于图标 | [iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios) · [Android 触控](https://developer.android.com/design/ui/mobile/guides/foundations/accessibility) |
| 平板、折叠屏、可变窗口 | 以可用宽度决定列表与详情能否并排。缩窄时保留选中对象，返回能找到原列表位置 | 让新增空间承载详情或工具面板。分栏后仍有足够宽度阅读 | [Android 自适应布局](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts) · [iPadOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ipados) |
| 桌面原生应用 | 让命令可从菜单找到，常用动作支持快捷键。区分当前窗口、文档、焦点与选区 | 编辑区优先。窗口收窄时保留常用命令，将次要命令移入更多菜单 | [macOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-macos/) · [Windows 命令栏](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar) · [GNOME 侧栏](https://developer.gnome.org/hig/patterns/nav/sidebars.html) |
| 网页与 Web 应用 | 明确哪些状态应可分享、刷新恢复或浏览器后退。模态框打开时管理焦点，关闭后回到触发点或合理的下一步 | 标题层级对应文档结构。窄屏重排，固定区域别挡住焦点 | [WAI 网页结构](https://www.w3.org/WAI/tutorials/page-structure/) · [模态框模式](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |
| 手表 | 首屏支持快速判断或一次简短操作 | 优先显示当前状态，减少并列信息 | [watchOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos) |
| 电视 | 用方向键检查能否到达和离开每个区域 | 强化远距可读性，区分焦点和已选状态 | [Android TV 焦点](https://developer.android.com/design/ui/tv/guides/styles/focus-system) |
| 终端与脚本 | 交互模式提供可发现的帮助和恢复路径。脚本模式用参数明确输入与范围，结果、诊断及退出状态分开 | 终端对齐列和单位，窄窗口保留标识。管道输出使用稳定格式，避免进度动画混入数据 | [命令行设计指南](https://clig.dev/) · [GitHub CLI 输出字段](https://cli.github.com/manual/gh_pr_list) |

同一设备可能同时适用多条。例如平板浏览器里的编辑器既要支持浏览器返回与键盘焦点，也要适配触控和分屏。窗口变小时保留用户选中的文档和未提交修改。

## 任务决定主次和反馈

| 用户当下的目标 | 决定结构的关键问题 | 参考 |
| --- | --- | --- |
| 查找、阅读、学习 | 用户需要定位某一节，还是连续阅读？前者强化检索、锚点与返回位置，后者控制行长、段落节奏与干扰 | [网页结构](https://www.w3.org/WAI/tutorials/page-structure/) · [字体与文字缩放](https://developer.apple.com/design/human-interface-guidelines/typography) |
| 探索、比较、选择 | 用户依据哪些属性做决定？同一基线比较，选项变化联动价格、限制和可用状态。品牌画面可主导探索阶段 | [视觉方向](styles.md) · [经典网站](examples.md) |
| 填写、预订、提交 | 哪一步产生实际后果？提交前按需核对，错误后保留输入并指向修正位置，超时先确认结果再重试 | [提交前核对](https://design-system.service.gov.uk/patterns/check-answers/) · [GOV.UK 校验](https://design-system.service.gov.uk/patterns/validation/) |
| 快速查询或转换 | 能否直接输入、得到结果、复制或导出？保留原输入和单位，次要设置按需展开。离线时标出仍可使用的功能 | [Google Maps 离线地图](https://support.google.com/maps/answer/6291838?hl=en) |
| 持续编辑、创作 | 正在编辑哪个对象、使用哪个工具？让画布保持主导，区分撤销一步、恢复版本与另存副本 | [VS Code 命令面板](https://code.visualstudio.com/docs/editing/getting-started/userinterface) · [Blender 撤销历史](https://docs.blender.org/manual/en/latest/interface/undo_redo.html) · [Figma 版本](https://help.figma.com/hc/en-us/articles/360038006754-View-a-file-s-version-history) |
| 批量处理、自动化、AI 协作 | 动作会影响哪些对象？可否预览、修改、终止、只重试失败部分？区分建议、已确认和实际执行 | [按操作查找官方案例](enterprise.md) |

## 官方方案覆盖不到的操作

先找项目中相邻任务如何处理，再参考执行相同操作的产品。只推导仍然缺少的行为。

- **进入与判断**。用户从哪里进入？需要对照哪份内容？区分查看、选中和执行，确保作用对象可辨认。
- **执行与反馈**。什么操作真正改变数据？依据接口返回更新状态。等待时间未知时说明正在做什么，可量化时再显示完成比例。
- **恢复与退出**。中断后哪些输入、选择或进度仍然有效？根据实际能力提供取消、撤销或重试。恢复不确定时先查结果。

## 如何评估

按 [ISO 9241-11](https://www.iso.org/standard/63500.html) 区分任务完成是否正确、完成成本和用户感受。结合 [ISO 9241-110](https://www.iso.org/standard/75258.html) 和 [Nielsen 可用性原则](https://www.nngroup.com/articles/ten-usability-heuristics/) 检查可预测性、控制和错误恢复。美学另看内容焦点、排版、密度和品牌一致性。

例如“把照片裁成正方形并导出副本”。成功条件是副本正确且原图保留。手机检查切到后台再回来能否继续，桌面检查误裁后能否撤销并再次导出，终端检查输出路径冲突时是否能定位受影响文件。实际评估可以观察完成情况、返工和求助，再询问用户是否确信原图安全。只有界面走查时，把结论写成可验证的风险。参阅 [GOV.UK 任务观察方法](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)。
