# Application and Documents

多数问题的入口层：先取应用对象，再取活动文档并判断类型。

## 对象链路（文档结论）

```text
SldWorks.SldWorks          应用对象，一切 API 的入口
 └─ ActiveDoc              当前活动文档，接口 ModelDoc2
     ├─ GetType()          swDocumentTypes_e：swDocPART / swDocASSEMBLY / swDocDRAWING
     ├─ GetTitle()         文档标题（多个示例中用于 CloseDoc 关闭文档）
     ├─ GetPathName()      文档完整路径
     └─ Extension          ModelDocExtension（选择、保存等扩展操作入口）
```

- 未打开任何文档时 `ActiveDoc` 返回 `Nothing/null`，必须判空后再判型转换。
- 判型后再转换为具体文档接口：`(AssemblyDoc)swModel`、`(DrawingDoc)swModel`、`(PartDoc)swModel`。
- 可回溯的完整链路示例（应用对象 → ActiveDoc → GetActiveConfiguration → GetRootComponent）：
  `../source-docs/Assembly/Get_Transforms_of_Assembly_Components_Example_VB.md`

## 各上下文获取应用对象

| 上下文 | 写法 | 性质 |
|---|---|---|
| VBA 宏内部 | `Set swApp = Application.SldWorks` | 额外建议：宏环境标准入口；source-docs 示例多用下行写法 |
| 新建实例 | `Set swApp = CreateObject("SldWorks.Application")` | 文档结论：见多个 source-docs 示例 |
| C# Add-in | `iSwApp = (SldWorks)ThisSW;`（ConnectToSW 参数） | 文档结论：`../source-docs/Other/Add_Button_to_Context-sensitive_Menu_Example_CSharp.md` |
| 外部 exe 连接已运行实例 | 见 `../addins/connect-from-external-app.md` | 额外建议 |

## 使用建议

- “当前文档为空”“类型转换失败”“活动模型获取不到”优先从本层入手，再查 `../debugging/null-nothing-cases.md`
- 若文档只给了示例代码而没写对象关系，按示例可证实的层级描述即可
- 批处理打开/关闭文档涉及 OpenDoc6/CloseDoc 与 COM 释放，见 `../debugging/com-lifecycle-and-units.md`
