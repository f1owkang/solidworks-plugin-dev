# SolidWorks API Index

这个索引用于把问题快速路由到合适的文档入口。专题文档已含可回溯的 API 链路，需要更多细节时再下钻 `source-docs/`。

## Application and session

适合问题：
- 获取 SolidWorks 应用对象
- 获取当前活动文档
- 判断当前文档类型
- 插件连接、启动、界面挂载

优先查阅：
- `objects/application-and-documents.md`
- `addins/csharp-addin-overview.md`（Add-in 场景）
- `addins/connect-from-external-app.md`（外部 exe 场景）
- `macros/vba-macro-overview.md`（宏场景）

## Documents

适合问题：
- 判断当前文档类型
- 获取 Part / Assembly / Drawing 当前对象
- 活动文档为空、对象转换失败

优先查阅：
- `objects/application-and-documents.md`
- `debugging/null-nothing-cases.md`

## Assembly

适合问题：
- 装配体遍历
- 组件访问（名称、配置、压缩状态、变换矩阵）
- 配置、干涉、配合、组件状态

优先查阅：
- `objects/assembly.md`
- `source-docs/Assembly/`

## Drawing

适合问题：
- 工程图视图遍历与操作
- 标注、尺寸、球标、对齐
- DXF 导入工程图

优先查阅：
- `objects/drawing.md`
- `source-docs/Drawing/`

## Feature

适合问题：
- 特征遍历与编辑
- FeatureManager 相关功能
- 宏特征、特征树节点相关开发

优先查阅：
- `objects/feature.md`
- `source-docs/Feature/`

## Sketch

适合问题：
- 草图点线面、约束、尺寸
- 2D/3D 草图自动化

优先查阅：
- `objects/sketch.md`
- `source-docs/Sketch/`

## Events

适合问题：
- 事件绑定后不触发
- 文档切换后事件失效
- C# 事件接收器被回收
- 应用级事件与文档级事件混淆

优先查阅：
- `events/common-event-pitfalls.md`
- `source-docs/Assembly/` 中 `Fire_Notification_*` / `Fire_Events_*` 系列示例

## Add-ins

适合问题：
- C# Add-in 工程结构（ISwAddin、ConnectToSW）
- 注册表注册（ComRegisterFunction）
- CommandManager / Task Pane / PropertyManagerPage
- 插件装不上、不自动加载

优先查阅：
- `addins/csharp-addin-overview.md`
- `source-docs/Other/Add_Button_to_Context-sensitive_Menu_Example_CSharp.md`
- `source-docs/Other/Create_CommandManager_Tab_and_Tab_Boxes_Example_CSharp.md`

## External connection（外部程序连接）

适合问题：
- 外部 exe 连接已运行的 SOLIDWORKS
- 出现隐形的 SOLIDWORKS 实例
- 连接报错 MK_E_UNAVAILABLE (0x800401E3)

优先查阅：
- `addins/connect-from-external-app.md`

## Macros

适合问题：
- VBA 宏入口与执行上下文
- `Nothing`、对象获取失败
- 运行时错误 91

优先查阅：
- `macros/vba-macro-overview.md`
- `debugging/null-nothing-cases.md`

## Units and COM lifecycle（单位制与 COM 生命周期）

适合问题：
- 尺寸值大了/小了 1000 倍或角度不对
- 批处理越跑越慢、内存/GDI 泄漏
- Marshal.ReleaseComObject 使用时机

优先查阅：
- `debugging/com-lifecycle-and-units.md`

## Debugging

适合问题：
- COM 对象为空
- 对象类型不匹配
- 事件不触发
- 版本兼容性不确定
- 文档示例能运行但项目代码失败

优先查阅：
- `debugging/null-nothing-cases.md`
- `debugging/com-lifecycle-and-units.md`
- `events/common-event-pitfalls.md`
- `debugging/search-and-routing.md`

## Search strategy

当你不能直接确定 API 时，按这个顺序查：

1. 本索引选择主题范围
2. 对应专题入口文件（含可回溯的 API 链路和出处标注）
3. 对应 `source-docs/` 分类目录找原始示例
4. `source-docs/toc.md` 查全局目录；`source-docs/index.csv` 补充检索

注意区分两类内容：专题文档中标注“**文档结论**”的条目有 source-docs 出处可查；标注“**额外建议**”的条目是经验性补充，回答用户时必须保持同样的标注区分。

如果仍然没有明确证据支撑 API 细节，则输出“文档未覆盖”，不要自行补全为文档事实。

## Current source categories

当前原始文档主要按以下目录保存：

- `source-docs/Assembly/`
- `source-docs/Drawing/`
- `source-docs/Feature/`
- `source-docs/Sketch/`
- `source-docs/Other/`

其中 `Other/` 是混合区，常见包含：Add-in 注册与 UI、选择、属性、Task Pane、CommandManager、PropertyManagerPage、配合、显示、材料等内容。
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
- 尺寸单位换算错误（米 vs 毫米、弧度 vs 角度）
- 批处理打开/关闭文件时的 COM 释放
- 外部 exe 连接 SOLIDWORKS 失败或产生隐形实例
- API 文档能找到示例但项目代码运行失败的排查
- 需要先给方案再给代码的 SolidWorks 二开问题

如果用户只是问普通 CAD 操作、纯 C# 语法、纯 VBA 语法，或者与 SolidWorks 无关，则不应触发本 skill。
