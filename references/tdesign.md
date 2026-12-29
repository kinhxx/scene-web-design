# TDesign 官方方案与组件接入

从 [腾讯官方仓库](https://github.com/Tencent/tdesign) 确认目标端。先查看项目的锁文件、组件封装、注册方式、主题和服务接口。只借鉴规范时，保留项目原有技术栈。用户指定采用组件库时，使用项目现有包管理器和构建约定。

## 从需求找到最接近的示例

先打开与任务对应的入口，读实际页面和示例源码。需要完整流程时查 Starter，单个功能从组件示例开始，无需先下载整个模板。

| 要做的事 | 官方起点 | 重点核对 |
| --- | --- | --- |
| 多步填写与提交 | [Vue 3 分步表单](https://tdesign.tencent.com/starter/vue-next/form/step) · [源码](https://github.com/Tencent/tdesign-vue-next-starter/blob/develop/src/pages/form/step/index.vue) · [React 分步表单](https://tdesign.tencent.com/starter/react/form/step) | 查看 [Steps 指南](https://tdesign.tencent.com/vue-next/components/steps?tab=design)。核对校验、前进、返回、完成。步骤指示与实际表单应使用同一个当前步骤，字段和业务规则取自项目。 |
| 查询、筛选、批量操作 | [Vue 3 基础列表](https://tdesign.tencent.com/starter/vue-next/list/base) · [源码](https://github.com/Tencent/tdesign-vue-next-starter/blob/develop/src/pages/list/base/index.vue) · [Vue 3 筛选列表](https://tdesign.tencent.com/starter/vue-next/list/filter) · [React 筛选列表](https://tdesign.tencent.com/starter/react/list/select) | 核对筛选、分页、行标识与选择事件。全选边界由用户任务与后端能力决定，可对照 [AG Grid 的三种范围](https://www.ag-grid.com/javascript-data-grid/row-selection-multi-row/)。 |
| 查看详情、对照编辑 | [Vue 3 详情页](https://tdesign.tencent.com/starter/vue-next/detail/base) · [Drawer](https://tdesign.tencent.com/vue-next/components/drawer?tab=design) | 需要独立地址和深度阅读时参考详情页。连续处理多条记录时先看抽屉能否保留列表上下文。 |
| 文件、图片、拖放或多选 | [Vue 3 Upload 示例](https://tdesign.tencent.com/vue-next/components/upload) · [React Upload 示例](https://tdesign.tencent.com/react/components/upload) | 查上传功能速查表，按对象、数量、触发方式选已有组合。核对哪些状态组件已经呈现。 |
| 小程序购物与售后 | [微信小程序零售模板](https://github.com/Tencent/tdesign-miniprogram-starter-retail) | 对照商品、购物车、结算与订单之间的数据传递。接入项目真实库存和订单状态，避免沿用模拟响应。 |
| 其他完整页面 | [Vue 3 Starter](https://tdesign.tencent.com/starter/vue-next/) · [React Starter](https://tdesign.tencent.com/starter/react/) | 从导航进入最接近的页面，再查对应的 [Vue 3](https://github.com/Tencent/tdesign-vue-next-starter) 或 [React](https://github.com/Tencent/tdesign-react-starter) 源码。 |

### 复用已有交互

1. 在目标端查找相同任务的官方页面或组件示例。确认起点、触发条件、可取消的步骤、结果和异常路径，区分示例中的固定展示与实际逻辑。
2. 读涉及组件的「指南」、推荐搭配和相似组件，再看示例代码、API 和本地类型。检查默认值、受控状态、事件参数、插槽和主题入口。
3. 对照用户需求与真实接口。已有能力直接复用，差异优先通过配置和组合处理。仅在确有缺口时新增业务逻辑或定制组件。需要借鉴同类产品时打开对应原页，例如 [GOV.UK 提交前核对](https://design-system.service.gov.uk/patterns/check-answers/) 可帮助决定怎样回到某一项修改，再返回核对页。

例如，在 [Vue 3 Upload API](https://tdesign.tencent.com/vue-next/components/upload?tab=api) 和 [React Upload API](https://tdesign.tencent.com/react/components/upload?tab=api) 中，多选文件、合并请求、整批替换分别由 `multiple`、`uploadAllFilesInOneRequest`、`isBatchUpload` 控制。只要求多选时不要擅自改变请求方式。需要准确进度时核实 `useMockProgress` 与真实进度事件。只有业务确有独立处理阶段时，才单独呈现其状态。

## 选对端和入口

首次接入或核对配置时，打开目标端的安装页。下表的框架标识供支持对应端的 TDesign MCP 服务使用。

| 目标 | 依赖 | MCP 框架 | 接入注意点 |
| --- | --- | --- | --- |
| [Vue 3 桌面 Web](https://tdesign.tencent.com/vue-next/getting-started) | `tdesign-vue-next` | `vue-next` | 局部导入、全局注册、自动导入沿用现有方案 |
| [Vue 2 桌面 Web](https://tdesign.tencent.com/vue/getting-started) | `tdesign-vue` | `vue` | 对存量项目核实 Vue 2.6 与 2.7 的版本分支，2.7 查 `naruto` |
| [React 桌面 Web](https://tdesign.tencent.com/react/getting-started) | `tdesign-react` | `react` | React 19 核对适配入口，SSR 项目按框架处理样式加载 |
| [移动 Vue](https://tdesign.tencent.com/mobile-vue/getting-started) / [移动 React](https://tdesign.tencent.com/mobile-react/getting-started) | `tdesign-mobile-vue` / `tdesign-mobile-react` | `mobile-vue` / `mobile-react` | 按对应移动包导入组件及样式，检查软键盘、手势和触控热区 |
| [微信小程序](https://tdesign.tencent.com/miniprogram/getting-started) | `tdesign-miniprogram` | `miniprogram` | 构建 npm 后在页面或全局 usingComponents 注册，如 t-button 对应 tdesign-miniprogram/button/button |
| [uni-app](https://tdesign.tencent.com/uniapp/getting-started) | `@tdesign/uniapp` | `uniapp` | 区分 npm 与 uni_modules，按安装方式选择主题入口和 easycom 路径 |
| [Flutter](https://pub.dev/packages/tdesign_flutter) | `tdesign_flutter` | 查当前服务支持范围 | 使用 pubspec 和 Dart 组件 API，遵循原生平台交互惯例 |

## 容易混淆的组件

下表链接到 Vue 3 指南。其他端从对应组件站进入同名组件，核实平台差异。表中是实践建议，按当前任务取用。

| 设计问题 | 官方指南 | 实现决策 |
| --- | --- | --- |
| 执行动作、跳转还是收纳命令 | [Button](https://tdesign.tencent.com/vue-next/components/button?tab=design) · [Link](https://tdesign.tencent.com/vue-next/components/link?tab=design) · [Dropdown](https://tdesign.tencent.com/vue-next/components/dropdown?tab=design) | 主按钮贴近决策依据，页面通常只突出一个主要动作。跳转保留链接语义，低频命令收进菜单。 |
| 输入条件还是执行命令 | [Form](https://tdesign.tencent.com/vue-next/components/form?tab=design) · [Select](https://tdesign.tencent.com/vue-next/components/select?tab=design) | 有先后依赖的字段纵向排，短筛选可同行。Select 改变值，Dropdown 触发动作。 |
| 比较和操作多条记录 | [Table](https://tdesign.tencent.com/vue-next/components/table?tab=design) | 空间紧张时行内保留一两个高频动作。长内容允许展开或查看详情，触屏和键盘也要能读完整。 |
| 补充资料还是中断决策 | [Drawer](https://tdesign.tencent.com/vue-next/components/drawer?tab=design) · [Dialog](https://tdesign.tencent.com/vue-next/components/dialog?tab=design) · [Popconfirm](https://tdesign.tencent.com/vue-next/components/popconfirm?tab=design) | 需对照列表时用抽屉并保留关键列。必须先决策时用对话框说明后果。轻量就地确认可用气泡。 |
| 等待能否量化 | [Upload](https://tdesign.tencent.com/vue-next/components/upload?tab=design) · [Loading](https://tdesign.tencent.com/vue-next/components/loading?tab=design) · [Progress](https://tdesign.tencent.com/vue-next/components/progress?tab=design) | 仅标记受影响区域。有真实进度才显示百分比。区分传输完成、服务端处理和部分失败。 |
| 信息是否需要保留或操作 | [Message](https://tdesign.tencent.com/vue-next/components/message?tab=design) · [Notification](https://tdesign.tencent.com/vue-next/components/notification?tab=design) · [Alert](https://tdesign.tencent.com/vue-next/components/alert?tab=design) | 短暂结果用 Message。带说明或后续操作的异步通知用 Notification。持续影响当前内容的提示用 Alert。字段错误留在字段旁。 |

## 从设计规范到代码

以下数值是 TDesign 桌面端的起点。项目已有变量、目标端组件样式和实际可用空间决定最终值。

| 阅读入口 | 开发时怎么用 |
| --- | --- |
| [价值观](https://tdesign.tencent.com/design/values) | 将包容、多元、进化、连接落实在组件边界上。复用共同交互，允许品牌与业务扩展，避免复制组件实现。 |
| [色彩](https://tdesign.tencent.com/design/color) | 为品牌、功能状态、灰阶和图表分配不同职责。默认品牌色 #0052D9 只作参考。定制品牌时联动悬停、按下、禁用与浅色选中背景。 |
| [字体](https://tdesign.tencent.com/design/fonts) | 桌面正文可从 14px / 22px 起步，常规与强调可用 400 / 600。数据列使用等宽数字并对齐单位。 |
| [动效](https://tdesign.tencent.com/design/motion) | 方向明确时用轴向过渡，共享内容可做容器转换，无空间关联可淡入淡出。先复用内置过渡，减少动态效果后仍能判断状态。 |
| [图标](https://tdesign.tencent.com/design/icon) · [图标库](https://github.com/Tencent/tdesign-icons) | 查实际导出名，统一线条与视觉重量。绘制栅格和点击热区分别设置。纯图标按钮提供可访问名称。 |
| [布局](https://tdesign.tencent.com/design/layout) · [Grid API](https://tdesign.tencent.com/vue-next/components/grid?tab=api) | 多层导航适合侧栏，内容需要横向空间时考虑顶栏。桌面可从 12 列、16px 槽宽、24px 边距起步，以 8px 为基数，组内可用 4px 或 12px。按内容实际宽度调整断点。 |
| [深色模式](https://tdesign.tencent.com/design/dark) · [主题定制](https://tdesign.tencent.com/vue-next/custom-theme) | 保持内容层级，核对透明文字叠加、焦点环、按钮、选中行、悬浮层和图表对比度。检查弹层挂载点能否继承主题。 |

Web 端优先沿用项目主题入口。引用组件库变量时，用下列语义对应关系连接 [共享主题](colors.md)。已有同义变量时只维护一处定义。

| 项目角色 | TDesign Web 变量 |
| --- | --- |
| 页面 / 面板 | `--td-bg-color-page` / `--td-bg-color-container` |
| 正文 / 次文 | `--td-text-color-primary` / `--td-text-color-secondary` |
| 装饰分隔线 | `--td-border-level-1-color` |
| 品牌 / 悬停 / 按下 | `--td-brand-color` / `--td-brand-color-hover` / `--td-brand-color-active` |
| 正文字体 / 控件间距 | `--td-font-body-medium` / `--td-comp-margin-s` |

内置 Web 主题可在根元素使用 `theme-mode="dark"` 或 `theme-mode="light"`。已有主题管理器时从同一状态同步，避免新建另一套开关。自定义强背景上的文字要按实际底色测对比度，特别检查深色主按钮上的白字。已有主题不达标时，优先调整相关控件的语义变量，并复核悬停、按下和焦点状态。

## 从按钮示例核对代码

- Vue 2 使用 [Vue 指南](https://tdesign.tencent.com/vue/components/button?tab=design)。Vue 3 查 [Vue Next 示例](https://tdesign.tencent.com/vue-next/components/button) 和 [API](https://tdesign.tencent.com/vue-next/components/button?tab=api)，按需导入 `import { Button as TButton } from 'tdesign-vue-next'`。
- React 查 [指南](https://tdesign.tencent.com/react/components/button?tab=design)、[示例](https://tdesign.tencent.com/react/components/button) 和 [API](https://tdesign.tencent.com/react/components/button?tab=api)，按需导入 `import { Button } from 'tdesign-react'`。React 19 先查接入页的适配要求。
- 常规 Web 入口按目标包引入一次公共样式，如 `import 'tdesign-vue-next/es/style/index.css'` 或 `import 'tdesign-react/es/style/index.css'`。已配置自动导入或定制主题时先复用现有入口。
- 区分颜色语义 `theme`、视觉形式 `variant` 和原生行为 `type`。表单统一走提交回调，避免点击与回车重复保存。检查等待中的真实 DOM 和禁用状态。比如 tdesign-react 1.19.1 需要保留原生禁用按钮时可显式指定 `tag="button"`。

## 按需使用官方 MCP

客户端已连接 [TDesign MCP Server](https://cnb.cool/tencent/tdesign/tdesign-mcp-server) 时，先发现工具并读取参数定义。未连接时直接使用官网和本地类型。MCP 补充实现细节，仍需阅读所选原页。

下表为服务 0.2.4 的调用示例。按实际框架替换 `vue-next`。工具名称和参数以当前服务返回值为准。例如该版本的 README 写作 `search-icons`，实际注册名为 `search-icon`。

| 需求 | 工具 | 参数示例 |
| --- | --- | --- |
| 发现组件 | `get-component-list` | `{"framework":"vue-next"}` |
| 查 API 与用例 | `get-component-docs` | `{"framework":"vue-next","names":["button"]}` |
| 核对渲染结构 | `get-component-dom` | `{"framework":"vue-next","names":["button"]}` |
| 排查升级差异 | `get-component-changelog` | `{"framework":"vue-next","names":["button"],"version":"1.20.0"}` |
| 核对图标名 | `search-icon` | `{"keywords":["save"],"limit":2}` |

如需配置支持标准输入输出的客户端，可将以下条目合入其 MCP 设置。示例固定已核对版本，具体配置键按客户端调整。只需配置一次。

```json
{
  "mcpServers": {
    "tdesign-mcp-server": {
      "command": "npx",
      "args": ["-y", "tdesign-mcp-server@0.2.4"]
    }
  }
}
```
