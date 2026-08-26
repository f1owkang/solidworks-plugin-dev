# Drawing

工程图文档访问、视图遍历与标注自动化的入口。

## 视图遍历（文档结论）

- 视图遍历使用 `GetFirstView()` / `GetNextView()` 链式推进；
  在 25 个 `../source-docs/Drawing/` 示例中出现，如
  `Drawing/List_Center_Marks_in_Drawing_Example_VB.md`。
- 注意：第一个"视图"通常是图纸（Sheet）本身。

## 单位与角度（文档结论）

工程图中旋转等角度参数一律用弧度。原文注释明确给出换算：

- "Convert degrees to radians, the default system unit. 1 radian = 180/pi = 57.295779513 or approximately 57.3"
  出自 `Drawing/Rotate_Drawing_View_45_Degrees_Example_CSharp.md`（VB/VBNET 同）。
- `Create_Detail_View_Example_VB.md` 也注明长度和角度分别用米和弧度。

更多单位规则统一见 `../debugging/com-lifecycle-and-units.md`。

## DXF 导入（文档结论）

- `Drawing/Import_DXF_File_to_Drawing_Example_VB.md`：
  通过 `importData.LengthUnit("")` 设置导入单位（swLengthUnit_e）；不设置则由 SOLIDWORKS 自行判断。
- `Drawing/Insert_and_Position_DXF_File_in_Drawing_Example_CSharp.md`：定位插入 DXF。

## 其他主题的原文入口

| 主题 | 示例文件（相对 `../source-docs/`） |
|---|---|
| 球标 | `Other/Add_Balloon_to_Stacked_Balloon_Example_CSharp.md` |
| 自动零件序号 | `Other/Add_Autoballoon_to_Face_Example_CSharp.md` |
| 逐视图激活 | `Other/Activate_Each_View_on_Current_Sheet_Example_VB.md` |
| 详细视图 | `Other/Create_Detail_View_Example_VB.md` |

## 使用建议

- 先确认当前文档是否为工程图（GetType == swDocDRAWING），再做 DrawingDoc 转换
- 问题混合模型和工程图对象时，先拆出文档层级再回答
