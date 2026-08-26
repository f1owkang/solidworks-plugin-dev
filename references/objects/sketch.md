# Sketch

草图自动化入口：2D/3D 草图、尺寸、几何元素。

## 对象入口（文档结论）

- `SketchManager` 是草图操作的主要入口，在 451 个 source-docs 示例中出现，
  具体方法以对应示例为准。
- 3D 草图沿轴加尺寸系列示例：
  - `Sketch/Add_Along_X_Dimension_To_3D_Sketch_Example_CSharp.md`（Y/Z 同理）
- 自动标注所有草图：`Sketch/Autodimension_All_Sketches_Example_CSharp.md`

## 单位提醒（文档结论）

草图尺寸数值一律为米；角度为弧度。
3D 草图示例中明确出现 "1 radian = 180/pi ≈ 57.295779513" 的换算注释
（如 `Sketch/Create_Holes_Using_Hole_Wizard_and_Sketch_Points_Example_CSharp.md`）。

统一单位规则见 `../debugging/com-lifecycle-and-units.md`。

## 使用建议

- 先判断是 2D 还是 3D 草图，两者 API 入口和坐标系含义不同
- 先给草图对象获取与操作顺序，再给代码
- 问题跨到特征或工程图时，明确切换对象层级
- 具体的 SketchManager 方法签名（参数顺序、返回值）务必回溯原文示例确认
