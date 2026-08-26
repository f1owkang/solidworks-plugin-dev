# External Connection（外部程序连接）

外部 exe / 独立程序连接 SOLIDWORKS 的两种方式与典型故障。
**本文件整体属于额外建议**：source-docs 中没有独立程序连接主题的覆盖，
以下内容来自官方编程指南与社区实践，回答时须按"额外建议"标注。

## 两种获取方式对比

| 写法 | 行为 | 典型用途 |
|---|---|---|
| `Activator.CreateInstance(Type.GetTypeFromProgID("SldWorks.Application"))`<br>（VBA/VB6 即 `CreateObject`） | 启动**新**实例；若已在运行则可能产生一个**隐形实例** | 批处理后台自动化 |
| `Marshal.GetActiveObject("SldWorks.Application")`<br>（VB.NET 同名） | 连接到**已运行**的实例；无运行实例时抛 COMException | 操作用户当前会话 |

## 典型故障

### 隐形 ghost instance

现象：任务管理器里有 SLDWORKS.exe 但界面不出现。
原因：用 `CreateObject`/`CreateInstance` 时已有实例在运行，新实例以不可见方式创建。
处理：先 `GetActiveObject` 尝试连接，失败（无实例）再 `CreateInstance` 创建，
并在创建后显式设置 `Visible = true`。

```csharp
SldWorks swApp;
try
{
    swApp = (SldWorks)Marshal.GetActiveObject("SldWorks.Application");
}
catch (COMException)   // MK_E_UNAVAILABLE 0x800401E3：没有运行中的实例
{
    swApp = (SldWorks)Activator.CreateInstance(
        Type.GetTypeFromProgID("SldWorks.Application"));
    swApp.Visible = true;
}
```

### GetActiveObject 报 "Operation unavailable" (0x800401E3)

含义：ROT（Running Object Table）中没有注册该名字，通常就是没有运行中的 SOLIDWORKS，
或权限不一致（如管理员/普通权限混合启动）导致 ROT 不可见。

### .NET 5+ / .NET Core 移除了 Marshal.GetActiveObject

.NET Framework 项目可直接使用；迁移到 .NET 5+ 后需自行 P/Invoke
GetActiveObject（oleaut32.dll）或走 ROT 枚举。具体实现超出本文档范围，标注"文档未覆盖"。

## 与 Add-in 相关的行为差异（来自官方编程指南，非 source-docs）

- 以编程方式新建 SOLIDWORKS 会话时，即使插件设置了随启动加载（Start Up）也**不会**自动加载，
  必须调用 `ISldWorks::LoadAddIn` 显式加载
- Add-in 进程内运行性能优于外部程序（跨进程 COM 编组有开销）；
  外部程序的优势是开发调试简单、崩溃互不影响

## 选型建议（额外建议）

- 需要嵌入 UI（Task Pane、菜单、命令条）→ Add-in
- 批量文件处理、后台导出 → 外部程序 + 静默打开
- 只想操作用户当前打开的模型 → 外部程序 + GetActiveObject
