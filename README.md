# SolidWorks Plugin Development Skill

SolidWorks 二次开发辅助 skill，基于官方 `sw_api_md`（SOLIDWORKS API 2018 示例）文档提供 API 查询、方案设计、代码生成和 DEBUG 支持。

## 核心功能

- **API 查询定位**：快速查找 SolidWorks API 对象、方法、属性
- **方案设计**：先给实现步骤，再给代码
- **代码生成**：自动适配 C# Add-in 或 VBA 宏上下文
- **DEBUG 排查**：COM 对象为空、事件不触发、单位换算、批处理泄漏等问题
- **文档路由**：专题文档含可回溯的 API 链路，按问题类别自动导航

## 使用场景

**应使用**：SolidWorks API 查询、VBA 宏开发、C# Add-in 开发、外部程序连接 SOLIDWORKS、COM/事件问题排查、装配体/工程图/特征/草图自动化开发。

**不应使用**：普通 SolidWorks 使用教学、非 SolidWorks 编程、泛 C#/VBA 语法教学。

## 核心规则

1. **文档优先**：优先查阅 `references/` 文档，细节回溯 `source-docs/` 原文
2. **方案先行**：先方案，后代码
3. **明确标注**：文档未覆盖时明确标注"文档未覆盖"
4. **分离建议**：额外建议与文档结论分开说明（专题文档内两类条目均有出处标注）
5. **自动精简**：简单问题自动精简输出
6. **语言适配**：根据上下文选择 C# 或 VBA
7. **版本意识**：内置文档为 2018 版示例；新版本特有内容须标注

## 快速开始

### 安装

```bash
git clone https://github.com/f1owkang/solidworks-plugin-dev ~/.claude/skills/solidworks-plugin-dev
```

重启 Claude Code / opencode 或重新加载 skills。

## 文档结构

```
SKILL.md                  # 主入口（含高频陷阱速查表）
references/
├── overview.md           # 总览和使用规则（含版本说明）
├── api-index.md          # API 索引入口（按问题类别路由）
├── objects/              # 对象模型专题（含 API 链路和原文出处）
│   ├── application-and-documents.md
│   ├── assembly.md
│   ├── drawing.md
│   ├── feature.md
│   └── sketch.md
├── events/
│   └── common-event-pitfalls.md      # 事件排查 + 保活模式
├── addins/
│   ├── csharp-addin-overview.md      # ISwAddin 骨架 + 注册表注册
│   └── connect-from-external-app.md  # 外部 exe 连接（GetActiveObject 等）
├── macros/
│   └── vba-macro-overview.md         # 宏骨架 + Nothing 判断
├── debugging/
│   ├── null-nothing-cases.md         # 空对象排查链路
│   ├── com-lifecycle-and-units.md    # COM 释放 + 米/弧度单位制
│   └── search-and-routing.md         # 模糊问题路由策略
└── source-docs/          # 原始 API 文档（Assembly/Drawing/Feature/Sketch/Other）
```

## 内容可信度标注

专题文档中的条目分两类，回答时保持同样的区分：

- **文档结论**：可在 `source-docs/` 中回溯到具体示例文件
- **额外建议**：社区经验与官方编程指南归纳，非 sw_api_md 文字结论

## 响应模式

- **标准响应**：问题理解 → 文档依据 → 实现方案 → 关键 API → 示例代码 → 风险与待确认项
- **精简响应**：结论 → 文档依据 → 代码或排查步骤

## 测试用例

`evals/evals.json` 包含四个代表性测试：

1. C# Add-in 装配体遍历（方案先行 + 文档依据）
2. VBA 宏 Nothing 对象排查（排查链路 + 来源分离）
3. 尺寸单位错误诊断（米/弧度陷阱）
4. 外部 exe 隐形实例排查（连接方式选型）

## 许可证

MIT License - 基于 SolidWorks API 文档整理，仅供学习和开发使用。
