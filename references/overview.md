# SolidWorks API Documentation Overview

## 文档使用规则

- 优先引用本 skill 整理后的索引和专题文档
- 需要确认 API 细节时，回溯 `source-docs/` 中的原始文档
- 若原始文档未覆盖目标 API 或调用细节，必须显式标注“文档未覆盖”
- 可以补充额外查询得到的建议，但必须与文档结论分开表述

## 版本说明

- `source-docs/` 为 **SOLIDWORKS API 2018** 官方示例文档
- 核心对象模型（SldWorks → ModelDoc2 → 各文档类型 → 特征/草图/组件）在后续版本基本稳定，可直接引用
- 新版本特有内容（新接口、新枚举、.NET 目标框架要求变化等）不在文档覆盖范围内，回答时须标注“文档未覆盖”

## 问题分类

本 skill 主要覆盖以下类型：

- API 查询与对象定位
- C# Add-in / 插件开发
- 外部 exe 程序连接 SOLIDWORKS
- VBA 宏开发
- COM 对象访问与生命周期问题
- 事件绑定与事件不触发排查
- 装配体、工程图、特征、草图相关自动化
- 活动文档、选择集、属性、特征树相关开发与 DEBUG
- 单位制换算（API 米/弧度 vs 文档单位）

## 语言选择原则

- 用户已有 VBA 宏上下文时，优先给 VBA 示例
- 用户已有 C# Add-in / 插件 / 外部程序上下文时，优先给 C# 示例
- 若上下文不明确，则根据问题场景判断更贴近的工程语言
- 若用户明确指定语言，以用户指定为准

## 常见入口

建议先从以下入口判断问题属于哪一类：

- 应用对象与当前会话：`objects/application-and-documents.md`
- 活动文档与文档类型判断：`objects/application-and-documents.md`
- 零件、装配体、工程图对象：`objects/assembly.md`、`objects/drawing.md`
- 特征、选择集、属性：`objects/feature.md`
- 事件与回调：`events/common-event-pitfalls.md`
- Add-in UI / Task Pane / CommandManager：`addins/csharp-addin-overview.md`
- 外部程序连接：`addins/connect-from-external-app.md`
- VBA 宏执行上下文：`macros/vba-macro-overview.md`
- 对象为空、类型不匹配：`debugging/null-nothing-cases.md`
- COM 释放、单位换算：`debugging/com-lifecycle-and-units.md`

## 当前原始文档分类

`source-docs/` 当前保留了 `sw_api_md` 的原始分类：

- `Assembly/`
- `Drawing/`
- `Feature/`
- `Sketch/`
- `Other/`
- `toc.md`
- `index.csv`

其中 `Other/` 包含 Add-in 注册、UI、属性、选择、配合、材料等混合主题；遇到分类不清的问题，先从 `toc.md` 和 `index.csv` 辅助检索。

## 输出建议

默认使用结构化输出：

1. 问题理解
2. 文档依据
3. 实现方案或排查方案
4. 关键 API
5. 示例代码
6. 风险与待确认项

如果问题简单，则自动压缩为：

1. 结论
2. 文档依据
3. 代码或排查步骤
