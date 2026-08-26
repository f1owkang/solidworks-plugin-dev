---
name: solidworks-plugin-dev
description: Use when developing or debugging SolidWorks secondary development code - SolidWorks API lookup or object model analysis, VBA macros, C# add-ins, standalone programs connecting to SOLIDWORKS, COM object lifecycle issues, events that do not fire, null/Nothing active document objects, automation of parts/assemblies/drawings/features/sketches, or add-in registration problems. Use even if the user does not explicitly mention API documentation or the bundled sw_api_md docs.
---

# SolidWorks Plugin Dev

用于 SolidWorks 二次开发辅助：需求分析、API 查询定位、方案设计、代码生成、DEBUG 排查，以及 COM 对象、事件、宏、插件相关分析。

## When to use

当用户在做以下事情时，应使用本 skill：

- SolidWorks API 查询或对象模型分析
- SolidWorks VBA 宏开发
- SolidWorks C# Add-in / 插件开发
- 外部 exe 程序连接或驱动 SOLIDWORKS
- SolidWorks COM 对象访问、事件处理、对象生命周期问题排查
- 围绕零件、装配体、工程图、特征、选择集、属性等进行自动化开发
- 现有 SolidWorks 二开代码的调试、修复、补全或重构

以下场景不应使用本 skill：

- 普通 SolidWorks 使用教学
- 非 SolidWorks 编程问题
- 泛 C# / VBA 基础语法教学
- 与 SolidWorks 无关的普通 COM 编程问题

## Version note

- `references/source-docs/` 为 **SOLIDWORKS API 2018** 官方示例文档；核心对象模型与 API 在后续版本基本保持稳定，可正常引用。
- 涉及新版本特有 API、.NET 目标框架要求等超出 2018 文档的内容时，必须标注“文档未覆盖”，不得写成文档事实。

## Core rules

1. 涉及 SolidWorks API 时，优先查阅本 skill 自带的 `references/` 文档。
2. 先查 `references/api-index.md` 定位专题，再回溯 `references/source-docs/` 原文证实细节。
3. 文档已覆盖的 API，按文档给出对象、方法、属性、参数、返回值和调用关系。
4. 文档未覆盖时必须明确标注“文档未覆盖”。
5. 补充的经验性建议必须显式与文档结论分开表述。
6. 默认先给方案，再给代码。
7. 输出保持结构化但精简；简单问题自动压缩结构。
8. 示例代码语言按用户上下文自动判断：
   - 用户已有 VBA 宏上下文时，优先给 VBA
   - 用户已有 C# Add-in / 插件 / 外部程序上下文时，优先给 C#
   - 若上下文不明确，按最可能的工程场景选择并简要说明依据

## Pitfall quick reference（高频陷阱速查）

| 症状 | 最常见原因 | 深入阅读 |
|---|---|---|
| 尺寸大了/小了 1000 倍 | API 一律用米和弧度，与文档单位无关 | `debugging/com-lifecycle-and-units.md` |
| 批处理越跑越慢甚至崩溃 | COM 引用未释放 / GDI 泄漏 | `debugging/com-lifecycle-and-units.md` |
| C# 事件绑定后不再触发 | 事件接收器被 GC 或切换文档后未重绑 | `events/common-event-pitfalls.md` |
| Add-in 装不上 / 不自动加载 | 注册表键缺失或 GUID 变化 | `addins/csharp-addin-overview.md` |
| 外部 exe 出现隐形 SOLIDWORKS 实例 | CreateObject 与 GetActiveObject 用法混淆 | `addins/connect-from-external-app.md` |
| VBA 报错 91 / 对象为 Nothing | 应用对象或活动文档链未取到 | `debugging/null-nothing-cases.md` |

## Response pattern

### Standard response

适用于中等及以上复杂度问题：

1. 问题理解
2. 文档依据
3. 实现方案 / 排查方案
4. 关键 API
5. 示例代码
6. 风险与待确认项

### Compact response

适用于简单问题：

1. 结论
2. 文档依据
3. 代码或排查步骤

## Documentation routing

根据问题类型优先查阅：

- 总览和使用规则：`references/overview.md`
- API 索引入口：`references/api-index.md`
- 应用对象与文档类型：`references/objects/application-and-documents.md`
- 装配体：`references/objects/assembly.md`
- 工程图：`references/objects/drawing.md`
- 特征与 FeatureManager：`references/objects/feature.md`
- 草图：`references/objects/sketch.md`
- 事件：`references/events/common-event-pitfalls.md`
- C# Add-in 结构与注册：`references/addins/csharp-addin-overview.md`
- 外部程序连接 SOLIDWORKS：`references/addins/connect-from-external-app.md`
- VBA 宏：`references/macros/vba-macro-overview.md`
- Null/Nothing 排查：`references/debugging/null-nothing-cases.md`
- COM 释放与单位制：`references/debugging/com-lifecycle-and-units.md`
- 模糊问题路由策略：`references/debugging/search-and-routing.md`
- 原始 API 文档：`references/source-docs/`

## Working style

### For API lookup

- 先确认目标对象、动作或当前错误点
- 从索引定位候选对象、分类或原始示例
- 文档能支撑时给出对象链路、调用方式和注意事项
- 文档不能支撑时明确指出缺口，不猜测 API 细节

### For implementation

- 先拆解实现步骤，再组织代码
- 保持代码贴近用户现有语言和工程形态
- 优先复用文档里可追溯的对象与调用路径
- 不把经验性建议写成文档事实

### For debugging

- 先分类：对象获取失败 / 类型判断错误 / 事件绑定 / COM 生命周期 / 单位换算 / 版本兼容
- 给出最短排查链路
- 把“文档支持的结论”和“额外建议”分开写

## Example expectations

### Example 1

用户想在 C# Add-in 中获取当前活动装配体并遍历一级组件。
应先说明对象链路（ActiveDoc → 判型 → AssemblyDoc → GetActiveConfiguration → GetRootComponent → GetChildren），
再引用文档支持的 API，最后给出 C# 示例。

### Example 2

用户的 VBA 宏中活动模型对象为 `Nothing`。
应先给排查思路，再列出文档能支持的检查点和修正示例；若涉及文档未覆盖的经验性判断，要单独标注。
