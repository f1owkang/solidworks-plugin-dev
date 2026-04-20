---
name: solidworks-plugin-dev
description: Assist with SolidWorks secondary development, API lookup, add-in or macro implementation, COM or event troubleshooting, and code generation using the bundled sw_api_md documentation. Use this skill whenever the user is working on SolidWorks plugin development, VBA macros, C# add-ins, API debugging, object model analysis, event handling, or document-type-specific automation, even if they do not explicitly mention API documentation.
---

# SolidWorks Plugin Dev

用于 SolidWorks 二次开发辅助，包括需求分析、API 查询定位、方案设计、代码生成、DEBUG/报错排查，以及 COM 对象、事件、宏、插件相关分析。

## When to use

当用户在做以下事情时，应使用本 skill：

- SolidWorks API 查询或对象模型分析
- SolidWorks VBA 宏开发
- SolidWorks C# Add-in / 插件开发
- SolidWorks COM 对象访问、事件处理、对象生命周期问题排查
- 围绕零件、装配体、工程图、特征、选择集、属性等进行自动化开发
- 现有 SolidWorks 二开代码的调试、修复、补全或重构

以下场景不应使用本 skill：

- 普通 SolidWorks 使用教学
- 非 SolidWorks 编程问题
- 泛 C# / VBA 基础语法教学
- 与 SolidWorks 无关的普通 COM 编程问题

## Core rules

1. 涉及 SolidWorks API 时，优先查阅本 skill 自带的 `references/` 文档。
2. 先查 `references/overview.md` 和 `references/api-index.md`，再定位到对应专题或对象文档，必要时查看 `references/source-docs/` 原文。
3. 如果文档已覆盖目标 API，则按文档给出对象、方法、属性、参数、返回值和调用关系。
4. 如果文档未覆盖，必须明确标注“文档未覆盖”。
5. 可以补充额外查询得到的建议，但必须显式说明这不是 `sw_api_md` 的文档结论，不能混写成文档事实。
6. 默认先给方案，再给代码。
7. 输出保持结构化，但不要长篇大论；简单问题自动使用精简结构。
8. 示例代码语言优先根据用户上下文自动判断：
   - 用户已有 VBA 宏上下文时，优先给 VBA
   - 用户已有 C# Add-in / 插件上下文时，优先给 C#
   - 若上下文不明确，按用户问题最可能的工程场景选择，并简要说明判断依据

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
- 原始 API 文档：`references/source-docs/`
- 对象模型专题：`references/objects/`
- 事件相关：`references/events/`
- C# Add-in：`references/addins/`
- VBA 宏：`references/macros/`
- 调试排查：`references/debugging/`

## Working style

### For API lookup

- 先确认用户目标对象、动作或当前错误点
- 从索引中定位候选对象、分类或原始示例
- 若文档能支持，给出对象链路、调用方式和注意事项
- 若文档不能支持，明确指出缺口，不要猜测 API 细节

### For implementation

- 先拆解实现步骤，再组织代码
- 保持代码贴近用户现有语言和工程形态
- 优先复用文档里可追溯的对象与调用路径
- 不把经验性建议写成文档事实

### For debugging

- 优先判断是对象获取失败、类型判断错误、事件绑定问题、COM 生命周期问题，还是版本兼容问题
- 给出最短排查链路
- 把“文档支持的结论”和“额外建议”分开写

## Example expectations

### Example 1

用户想在 C# Add-in 中获取当前活动装配体并遍历一级组件。
应先说明对象链路和判断逻辑，再引用文档支持的 API，最后给出 C# 示例。

### Example 2

用户的 VBA 宏中活动模型对象为 `Nothing`。
应先给排查思路，再列出文档能支持的检查点和修正示例；若涉及文档未覆盖的经验性判断，要单独标注。
