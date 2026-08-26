# Feature

特征遍历与 FeatureManager 相关操作的入口。

## 特征遍历（文档结论）

- `FirstFeature` / `GetNextFeature` 链式遍历特征树：在 118/123 个 source-docs 示例中出现，
  例如 `../source-docs/Feature/Copy_and_Paste_Feature_Example_CSharp.md`。
- `GetTypeName2` 读取特征类型标识：72 个示例中使用。
- 激活特征：`Feature/Activate_Feature_Example_VB.md`。

## 常见主题分流

| 主题 | 示例文件（相对 `../source-docs/`） |
|---|---|
| 复制粘贴特征 | `Feature/Copy_and_Paste_Feature_Example_CSharp.md` |
| 激活特征 | `Feature/Activate_Feature_Example_VB.md` |
| FeatureManager 加页签（ActiveX） | `Feature/Add_ActiveX_Tabs_to_FeatureManager_Design_Tree_Example_CSharp.md`（另有单数 Tab 版本） |
| 宏特征 | `Feature/Assign_Tracking_ID_Using_Macro_Feature_VB.md`、`Feature/Cut_Body_in_Half_using_Macro_Feature_Example_VB.md` |
| 移动面/旋转 | `Feature/Rotate_MoveFace_Feature_Example_VB.md` |

## 使用建议

- 先判断问题是几何特征本身，还是 FeatureManager 树交互（页签、树节点）
- 树交互类问题通常需要同时看 `Feature/` 和 `Other/`
- 文档未明确对象层级时，不要自己补出完整 API 链
- 特征名与类型名的具体枚举值需回溯原文确认，不要凭记忆写死
