# SolidWorks Plugin Development Skill

Claude Code skill 用于 SolidWorks 二次开发辅助，基于官方 `sw_api_md` 文档提供 API 查询、方案设计、代码生成和 DEBUG 支持。

## 核心功能

- **API 查询定位**：快速查找 SolidWorks API 对象、方法、属性
- **方案设计**：先给实现步骤，再给代码
- **代码生成**：自动适配 C# Add-in 或 VBA 宏上下文
- **DEBUG/报错排查**：分析 COM 对象为空、类型不匹配等问题
- **文档路由**：内置结构化索引，按问题类别自动导航

## 使用场景

**应使用**：SolidWorks API 查询、VBA 宏开发、C# Add-in 开发、COM/事件问题排查、装配体/工程图/特征等自动化开发。

**不应使用**：普通 SolidWorks 使用教学、非 SolidWorks 编程、泛 C#/VBA 语法教学。

## 核心规则

1. **文档优先**：优先查阅 `references/` 文档
2. **方案先行**：先方案，后代码
3. **明确标注**：文档未覆盖时明确标注
4. **分离建议**：额外建议与文档结论分开说明
5. **自动精简**：简单问题自动精简输出
6. **语言适配**：根据上下文选择 C# 或 VBA

## 快速开始

### 安装
```bash
git clone https://github.com/f1owkang/solidworks-plugin-dev ~/.claude/skills/solidworks-plugin-dev
```
重启 Claude Code 或重新加载 skills。

### 使用
在 Claude Code 中：
```
/solidworks-plugin-dev 我在做 SolidWorks 的 C# Add-in...
```
或
```
[solidworks-plugin-dev] 我的 VBA 宏中活动模型对象为 Nothing...
```

## 文档结构

```
references/
├── overview.md       # 总览和使用规则
├── api-index.md      # API 索引入口（按问题类别路由）
├── source-docs/      # 原始 API 文档
├── objects/          # 对象模型专题
├── events/           # 事件相关
├── addins/          # C# Add-in 开发
├── macros/          # VBA 宏开发
└── debugging/       # 调试排查指南
```

## 响应模式

- **标准响应**：问题理解 → 文档依据 → 实现方案 → 关键 API → 示例代码 → 风险与待确认项
- **精简响应**：结论 → 文档依据 → 代码或排查步骤

## 测试用例

包含两个代表性测试：C# Add-in 装配体遍历和 VBA 宏 Nothing 对象排查。

## 许可证

MIT License - 基于 SolidWorks API 文档整理，仅供学习和开发使用。