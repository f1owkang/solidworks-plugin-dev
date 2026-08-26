# VBA Macro Overview

VBA 宏入口、执行上下文与常见报错。

## 标准宏骨架（文档结论）

source-docs 多数 VBA 示例的结构
（如 `../source-docs/Assembly/Get_Transforms_of_Assembly_Components_Example_VB.md`）：

```vb
Option Explicit

Sub main()
    Dim swApp   As SldWorks.SldWorks
    Dim swModel As SldWorks.ModelDoc2

    Set swApp = CreateObject("SldWorks.Application")
    Set swModel = swApp.ActiveDoc

    ' 使用前判空
    If Not swModel Is Nothing Then
        Debug.Print swModel.GetPathName
    End If
End Sub
```

- 入口约定为 `Sub main()`；执行起点不对时宏会"看起来什么都没发生"
- 宏内也可用 `Application.SldWorks` 直接取应用对象（宏环境标准入口，额外建议：
  source-docs 示例统一用 CreateObject 写法，两种都可用）
- 对象赋值必须用 `Set`；漏写 `Set` 会得到"对象变量未设置"类错误

## Nothing 判断（文档结论 + 额外建议）

- 判空用 `If Not obj Is Nothing Then ...`（多个示例可证实）
- 报错 91 "Object variable or With block variable not set" 通常意味着
  在 `Nothing` 对象上继续访问成员——沿调用链向上找第一个未赋值的 Set
  （错误语义为通用 VBA 知识，属额外建议；具体排查清单见 `../debugging/null-nothing-cases.md`）

## 查阅路径

1. 先确认用户当前报错点或对象为空的位置
2. 去 `../source-docs/Other/` 查常见入口示例
3. 涉及装配体、工程图、草图、特征时跳到相应原始分类目录
4. 录制的宏缺代码、跑不通时优先核对对象获取链，而不是怀疑 API 本身

## 注意

- VBA 场景更依赖运行时对象状态，排查先看对象获取链
- 文档支持的 API 与经验性排查建议分开写
