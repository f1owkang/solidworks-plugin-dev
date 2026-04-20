# SolidWorks API Index

这个索引文件用于把问题快速路由到更合适的文档入口。首版以当前 `source-docs/` 的原始分类为主，并补充按开发任务拆分的阅读建议。

## Application and session

适合问题：
- 获取 SolidWorks 应用对象
- 获取当前活动文档
- 获取当前会话状态
- 插件连接、启动、界面挂载

优先查阅：
- `objects/application-and-documents.md`
- `addins/csharp-addin-overview.md`
- `macros/vba-macro-overview.md`
- `source-docs/Other/`

## Documents

适合问题：
- 判断当前文档类型
- 获取 Part / Assembly / Drawing 当前对象
- 活动文档为空、对象转换失败

优先查阅：
- `objects/application-and-documents.md`
- `objects/assembly.md`
- `objects/drawing.md`
- `debugging/null-nothing-cases.md`
- `source-docs/Other/`

## Assembly

适合问题：
- 装配体遍历
- 组件访问
- 配置、干涉、配合、装配关系

优先查阅：
- `objects/assembly.md`
- `source-docs/Assembly/`

## Drawing

适合问题：
- 工程图视图
- 标注、尺寸、球标、对齐

优先查阅：
- `objects/drawing.md`
- `source-docs/Drawing/`

## Feature

适合问题：
- 特征访问与编辑
- FeatureManager 相关功能
- 特征属性、宏特征、树节点相关开发

优先查阅：
- `objects/feature.md`
- `source-docs/Feature/`
- `source-docs/Other/`

## Sketch

适合问题：
- 草图点线面、约束、尺寸
- 2D/3D 草图自动化

优先查阅：
- `objects/sketch.md`
- `source-docs/Sketch/`

## Events

适合问题：
- 事件绑定
- 事件不触发
- 文档切换、模型变化、界面事件

优先查阅：
- `events/common-event-pitfalls.md`
- `source-docs/Other/`
- `source-docs/toc.md`

## Add-ins

适合问题：
- C# Add-in 结构
- Task Pane
- CommandManager
- PropertyManagerPage
- 插件 UI 与交互

优先查阅：
- `addins/csharp-addin-overview.md`
- `source-docs/Other/`

## Macros

适合问题：
- VBA 宏入口
- 宏执行上下文
- `Nothing`、对象获取失败、简单自动化

优先查阅：
- `macros/vba-macro-overview.md`
- `debugging/null-nothing-cases.md`
- `source-docs/Other/`
- 对应对象分类原文档

## Debugging

适合问题：
- COM 对象为空
- 对象类型不匹配
- 事件不触发
- 版本兼容性不确定
- 文档示例能运行但项目代码失败

优先查阅：
- `debugging/null-nothing-cases.md`
- `debugging/search-and-routing.md`
- `events/common-event-pitfalls.md`
- `source-docs/toc.md`
- `source-docs/index.csv`

## Search strategy

当你不能直接确定 API 时，优先按这个顺序查：

1. `overview.md` 明确问题类别
2. 当前索引选择主题范围
3. 对应专题入口文件（`objects/`、`events/`、`addins/`、`macros/`、`debugging/`）
4. 对应 `source-docs/` 分类目录
5. `source-docs/toc.md` 查全局目录
6. `source-docs/index.csv` 做补充检索

如果仍然没有明确证据支撑 API 细节，则输出“文档未覆盖”，不要自行补全为文档事实。

## Current source categories

当前原始文档主要按以下目录保存：

- `source-docs/Assembly/`
- `source-docs/Drawing/`
- `source-docs/Feature/`
- `source-docs/Sketch/`
- `source-docs/Other/`

其中 `Other/` 是混合区，常见会包含：应用入口、选择、属性、Task Pane、CommandManager、PropertyManagerPage、配合、显示、材料等内容。
若分类不明确，优先回退到 `source-docs/toc.md` 和 `source-docs/index.csv`。

## Representative prompts

- C# Add-in 中获取当前活动装配体并遍历一级组件
- VBA 宏中活动模型对象为 `Nothing` 的排查
- PropertyManagerPage、Task Pane、CommandManager 相关插件问题
- 事件绑定后不触发或切换文档后失效
- FeatureManager 设计树、特征、属性扩展相关问题
- 工程图视图、尺寸、球标相关自动化
- 草图尺寸、3D 草图自动化
- 配合、组件状态、干涉检查等装配体问题
- API 文档能找到示例但项目代码运行失败的排查
- 需要先给方案再给代码的 SolidWorks 二开问题

如果用户只是问普通 CAD 操作、纯 C# 语法、纯 VBA 语法，或者与 SolidWorks 无关，则不应触发本 skill。
