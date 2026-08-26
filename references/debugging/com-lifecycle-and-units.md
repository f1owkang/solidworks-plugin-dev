# COM Lifecycle and Units（COM 释放与单位制）

两个最高频的隐蔽坑：批处理的 COM/GDI 泄漏，和"尺寸大了 1000 倍"的单位问题。

## 单位制（文档结论）

sw_api_md 多处明确注明，以下为可回溯出处：

> "Most of the SOLIDWORKS API functions operate in meters. Thus, if you pass in
> XValue_Passed = 2.0 and your model units are millimeters, then it appears as a
> 2000.0 in the model. If you need to determine the units used in the model, you can
> use the IModelDoc2::LengthUnit property and perform the appropriate conversion."

出自 `../source-docs/Other/Change_Dimension_Example_CSharp.md`（VB/VBNET 同）。

- **长度：米**；**角度：弧度**；与用户在界面里设置的单位无关
- 弧度换算注释多处出现："1 radian = 180/pi = 57.295779513 or approximately 57.3"
  （如 `../source-docs/Drawing/Rotate_Drawing_View_45_Degrees_Example_CSharp.md`）
- 需要读文档单位时用 `IModelDoc2::LengthUnit` 属性自行换算（同上出处）

回答用户涉及数值输入/输出时，默认提醒一次米/弧度规则。

## COM 释放（文档结论部分）

- 官方 Add-in 示例在 DisconnectFromSW 中调用
  `Marshal.ReleaseComObject(iSwApp)` 并置 null，
  随后 `GC.Collect(); GC.WaitForPendingFinalizers();`（重复两轮）
  ——官方注释原文："The addin must call GC.Collect() here to retrieve all managed code pointers"
  出自 `../source-docs/Other/Add_Button_to_Context-sensitive_Menu_Example_CSharp.md`
- VB.NET 示例中对 iCmdMgr 同样处理
  （`../source-docs/Other/Create_Flyouts_in_the_CommandManager_Example_VBNET.md`）

## COM 释放（额外建议：批处理场景）

以下为社区实践归纳，非 sw_api_md 结论：

批量打开-处理-关闭文件时的推荐模式：

```csharp
ModelDoc2 model = null;
try
{
    model = (ModelDoc2)swApp.OpenDoc6(path, docType, options, config,
        ref errors, ref warnings);
    // ... 处理 ...
}
finally
{
    if (model != null)
    {
        swApp.CloseDoc(model.GetTitle());
        Marshal.ReleaseComObject(model);
        model = null;
    }
}
```

要点：

- **优先静默/不可见打开**：反复可见打开+激活窗口会快速累积 GDI 对象，
  最终导致 SOLIDWORKS 内存访问违规崩溃（社区报告的常见现象）
- 及时关闭已处理完的文档，避免长循环中堆积 ModelDoc2/Feature/Component2 引用
- `Marshal.ReleaseComObject` 只递减一次 RCW 引用计数；同一 COM 对象有多处引用时
  过早强制释放反而危险——只对确认独占的对象使用
- 长循环末尾可用 `GC.Collect(); GC.WaitForPendingFinalizers(); GC.Collect();`
  兜底（该做法有争议，作为最后手段并标注为经验做法）
- Bitmap/Graphics/Font 等 GDI 资源用完即 Dispose

## 排查症状对照

| 症状 | 方向 |
|---|---|
| 尺寸差 1000 倍 / 角度差 57.3 倍 | 单位：米/毫米、弧度/角度混淆 |
| 越跑越慢、内存持续上涨 | COM 引用堆积 |
| 数千个文件后 SOLIDWORKS 崩溃 | GDI 泄漏 + 未释放 COM |
| 断开插件后 SOLIDWORKS 行为异常 | Disconnect 时未解绑事件/未释放对象 |
