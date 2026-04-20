# SolidWorks Plugin Development Skill

Claude Code skill 用于 SolidWorks 二次开发辅助，基于官方 `sw_api_md` 文档提供 API 查询、方案设计、代码生成和 DEBUG 支持。

## 功能

- **API 查询定位**：快速查找 SolidWorks API 对象、方法、属性
- **方案设计**：根据需求给出实现步骤和对象链路
- **代码生成**：提供 C# Add-in 或 VBA 宏示例代码
- **DEBUG/报错排查**：分析 COM 对象为空、类型不匹配、事件不触发等问题
- **文档路由**：内置结构化文档索引，按问题类别自动导航

## 使用场景

### 应使用本 skill 的场景
- SolidWorks API 查询或对象模型分析
- SolidWorks VBA 宏开发
- SolidWorks C# Add-in / 插件开发
- COM 对象访问、事件处理、对象生命周期问题排查
- 零件、装配体、工程图、特征、选择集、属性等自动化开发
- 现有 SolidWorks 二开代码的调试、修复、补全或重构

### 不应使用本 skill 的场景
- 普通 SolidWorks 使用教学
- 非 SolidWorks 编程问题
- 泛 C# / VBA 基础语法教学
- 与 SolidWorks 无关的普通 COM 编程问题

## 核心规则

1. **文档优先**：优先查阅本 skill 自带的 `references/` 文档
2. **方案先行**：先给实现方案，再给代码
3. **明确标注**：文档未覆盖的部分必须明确标注“文档未覆盖”
4. **分离建议**：额外查询的建议必须与文档结论分开说明
5. **自动精简**：简单问题自动使用精简输出结构
6. **语言适配**：根据用户上下文自动选择 C# 或 VBA 示例

## 文档结构

```
solidworks-plugin-dev/
├── SKILL.md              # Claude Code skill 定义文件
├── README.md             # 项目说明
├── evals/                # 测试用例
│   └── evals.json
└── references/           # 结构化文档库
    ├── overview.md       # 总览和使用规则
    ├── api-index.md      # API 索引入口（按问题类别路由）
    ├── source-docs/      # 原始 API 文档（保留原始分类）
    ├── objects/          # 对象模型专题
    ├── events/           # 事件相关
    ├── addins/          # C# Add-in 开发
    ├── macros/          # VBA 宏开发
    └── debugging/       # 调试排查指南
```

## 快速开始

### 在 Claude Code 中安装

1. 将本仓库克隆到本地
2. 复制到 Claude Code 的 skills 目录：
   ```bash
   cp -r solidworks-plugin-dev ~/.claude/skills/
   ```
3. 重启 Claude Code 或重新加载 skills

### 使用示例

在 Claude Code 中直接触发 skill：
```
/solidworks-plugin-dev 我在做 SolidWorks 的 C# Add-in，想获取当前活动文档，判断它是不是装配体...
```

或使用技能前缀：
```
[solidworks-plugin-dev] 我的 VBA 宏中活动模型对象经常是 Nothing...
```

## 响应模式

### 标准响应（中等及以上复杂度）
1. 问题理解
2. 文档依据
3. 实现方案 / 排查方案
4. 关键 API
5. 示例代码
6. 风险与待确认项

### 精简响应（简单问题）
1. 结论
2. 文档依据
3. 代码或排查步骤

## 文档路由逻辑

根据问题类型自动选择文档入口：

- **Application and session** → `references/objects/application-and-documents.md`
- **Documents** → `references/objects/application-and-documents.md` + 类型判断
- **Assembly** → `references/objects/assembly.md` + `references/source-docs/Assembly/`
- **Drawing** → `references/objects/drawing.md` + `references/source-docs/Drawing/`
- **Feature** → `references/objects/feature.md` + `references/source-docs/Feature/`
- **Sketch** → `references/objects/sketch.md` + `references/source-docs/Sketch/`
- **Events** → `references/events/common-event-pitfalls.md`
- **Add-ins** → `references/addins/csharp-addin-overview.md`
- **Macros** → `references/macros/vba-macro-overview.md`
- **Debugging** → `references/debugging/null-nothing-cases.md`

## 测试用例

包含两个代表性测试用例：

1. **C# Add-in 获取活动装配体并遍历一级组件**
2. **VBA 宏活动模型对象为 Nothing 的排查**

测试文件：`evals/evals.json`

## 开发说明

本 skill 的文档基于 SolidWorks 官方 `sw_api_md` 整理，保留了原始分类和示例代码。所有 API 调用必须基于文档依据，未覆盖部分需明确标注。

## 许可证

本项目基于 SolidWorks API 文档整理，仅供学习和开发使用。