# Search and Routing

当问题描述模糊，或者不知道该查哪个对象时，按下面顺序缩小范围：

1. 先判断问题属于哪类：对象获取、文档类型、装配体、工程图、特征、草图、事件、Add-in、外部连接、宏、DEBUG、单位换算
2. 去 `../api-index.md` 选择对应主题
3. 进入专题入口文件（含 API 链路和出处标注），按"文档结论"条目回溯原文
4. 需要更多细节时去 `../source-docs/` 的原始分类目录找示例
5. 分类看不出来时，用 `../source-docs/toc.md` 和 `../source-docs/index.csv` 补充检索

高频陷阱先走捷径（SKILL.md 的 Pitfall quick reference）：

- 数值差 1000 倍 / 57.3 倍 → `com-lifecycle-and-units.md`（单位）
- 批处理变慢崩溃 → `com-lifecycle-and-units.md`（COM/GDI）
- 事件不触发 → `common-event-pitfalls.md`
- 插件装不上 → `csharp-addin-overview.md`
- 外部连接异常 → `connect-from-external-app.md`
- Nothing / 报错 91 → `null-nothing-cases.md`

输出要求：

- 若已找到原文档依据，就在回答里给出"文档依据"
- 若只能给经验性建议，就明确标注不是文档结论
- 如果连可验证的经验性依据都不够，直接说明信息不足，不要猜 API
