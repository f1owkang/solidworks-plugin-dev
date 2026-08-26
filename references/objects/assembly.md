# Assembly

装配体遍历与组件访问的标准链路如下，全部可在 source-docs 中回溯。

## 遍历组件（文档结论）

```text
ModelDoc2 (GetType == swDocASSEMBLY)
 └─ GetActiveConfiguration()      → configuration
     └─ GetRootComponent()        → Component2（根组件）
         └─ GetChildren()         → Variant / Component2[] 子组件数组
```

已证实的组件成员访问，出自
`../source-docs/Assembly/Get_Transforms_of_Assembly_Components_Example_VB.md`：

- `Component2.Name2` 组件全名
- `Component2.ReferencedConfiguration` 引用的配置名
- `Component2.IsSuppressed` 是否压缩
- `Component2.IsHidden(False)` 是否隐藏
- `Component2.Transform2` → MathTransform；`.ArrayData` 返回 13 元素数组：
  - 索引 0–8：旋转矩阵（3x3 行优先）
  - 索引 9–11：平移向量
  - 索引 12：缩放因子

原文注意事项（该示例 Notes 部分）：

- 根组件没有名字（Root component does not have a name）
- 根组件 Transform2 为 NULL（无旋转/平移/缩放）
- 子组件变换相对其父级根组件

递归遍历子装配体：对每个子 Component2 继续 `GetChildren()` 并递归即可（同上示例）。

### C# 遍历示例（按上述文档结论的 VB 链路整理）

```csharp
dynamic swModel = iSwApp.ActiveDoc;
if (swModel == null ||
    (int)swModel.GetType() != (int)swDocumentTypes_e.swDocASSEMBLY)
    return;   // 判空 + 判型后再转 AssemblyDoc

AssemblyDoc swAssy = (AssemblyDoc)swModel;
Configuration swConf = (Configuration)swAssy.GetActiveConfiguration();
Component2 swRootComp = (Component2)swConf.GetRootComponent();

object[] children = (object[])swRootComp.GetChildren();
foreach (Component2 comp in children)
    Debug.WriteLine(comp.Name2);
```

注意：此代码块是由上述可回溯 VB 示例翻译的整理版，方法名与链路均有出处；
具体返回类型细节（如 GetChildren 的数组形态）以运行环境为准。

## 其他装配体主题的原文入口

| 主题 | 示例文件（相对 `../source-docs/`） |
|---|---|
| 干涉检查 | `Assembly/Check_Interference_using_AssemblyDoc_ToolsCheckInterference2_Example_VB.md` |
| 包围盒 | `Assembly/Get_Assembly_Bounding_Box_Using_Assembly_Example_CSharp.md`（另有 Using_Components 版本） |
| 复制组件及配合 | `Assembly/Copy_Components_With_Mates_To_Assembly_Example_CSharp.md` |
| 子装配体阵列 | `Assembly/Create_Linear_Pattern_of_Subassembly_Example_CSharp.md`、`Assembly/Create_Circular_Pattern_of_Subassembly_Example_CSharp.md` |
| BOM 表 | `Assembly/Insert_and_Show_BOM_Table_in_Assembly_Example_CSharp.md` |
| 添加组件与配合 | `Other/Add_Component_and_Mate_Example_CSharp.md` |
| 组件间对象对应 | `Assembly/Get_Corresponding_Objects_in_Assembly_Component_Example_CSharp.md` |
| 组件质量属性 | `Assembly/Get_Mass_Properties_of_Assembly_Component_Example_VB.md` |

## 使用建议

- 先确认当前活动文档确实是装配体（判型），再做 AssemblyDoc 转换
- 大装配体遍历时的轻量化加载状态与性能属经验范畴，见 `../debugging/com-lifecycle-and-units.md`（额外建议）
