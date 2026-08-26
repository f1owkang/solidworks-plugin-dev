# C# Add-in Overview

C# Add-in 的标准结构、注册方式与生命周期。以下内容全部可在 source-docs 中回溯。

## 最小骨架（文档结论）

出自 `../source-docs/Other/Add_Button_to_Context-sensitive_Menu_Example_CSharp.md`
（CommandManager 版本见 `Create_CommandManager_Tab_and_Tab_Boxes_Example_CSharp.md`）：

```csharp
using SolidWorks.Interop.sldworks;
using SolidWorks.Interop.swpublished;
using SolidWorks.Interop.swconst;

[Guid("XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"), ComVisible(true)]
[SwAddin(
    Description = "插件描述",
    Title = "插件标题",
    LoadAtStartup = true)]
public class SwAddin : ISwAddin
{
    SldWorks iSwApp;
    int addinID;

    // 官方事件保活字段
    Hashtable openDocs = new Hashtable();
    SldWorks SwEventPtr = null;

    public bool ConnectToSW(object ThisSW, int cookie)
    {
        iSwApp = (SldWorks)ThisSW;
        addinID = cookie;
        iSwApp.SetAddinCallbackInfo2(0, this, addinID);
        SwEventPtr = iSwApp;
        openDocs = new Hashtable();
        AttachEventHandlers();   // 事件见 events/common-event-pitfalls.md
        return true;
    }

    public bool DisconnectFromSW()
    {
        DetachEventHandlers();
        System.Runtime.InteropServices.Marshal.ReleaseComObject(iSwApp);
        iSwApp = null;
        // 官方注释原文：The addin must call GC.Collect() here to retrieve all managed code pointers
        GC.Collect();
        GC.WaitForPendingFinalizers();
        GC.Collect();
        GC.WaitForPendingFinalizers();
        return true;
    }
}
```

要点：

- 接口为 `ISwAddin`（swpublished interop），两个方法签名固定
- `SetAddinCallbackInfo2(0, this, cookie)` 注册菜单/按钮回调的目标对象
- CommandManager 通过 `iSwApp.GetCommandManager(cookie)` 获取，
  再 `ICommandGroup cmdGroup = iCmdMgr.CreateCommandGroup(...)` 建命令组
  （见 Create_CommandManager_Tab 示例）

## COM 注册（文档结论）

同一示例的注册函数写法：

```csharp
[ComRegisterFunctionAttribute]
public static void RegisterFunction(Type t)
{
    // HKLM：声明插件本体
    string keyname = "SOFTWARE\\SolidWorks\\Addins\\{" + t.GUID.ToString() + "}";
    var addinkey = Microsoft.Win32.Registry.LocalMachine.CreateSubKey(keyname);
    addinkey.SetValue(null, 0);                    // 0=不随启动加载；1=随启动加载
    addinkey.SetValue("Description", SWattr.Description);
    addinkey.SetValue("Title", SWattr.Title);

    // HKCU：控制是否随启动加载（对应 LoadAtStartup 特性值）
    keyname = "Software\\SolidWorks\\AddInsStartup\\{" + t.GUID.ToString() + "}";
    addinkey = Microsoft.Win32.Registry.CurrentUser.CreateSubKey(keyname);
    addinkey.SetValue(null, Convert.ToInt32(SWattr.LoadAtStartup),
        Microsoft.Win32.RegistryValueKind.DWord);
}

[ComUnregisterFunctionAttribute]
public static void UnregisterFunction(Type t)
{
    // 删除上述两个键
}
```

排障提示：

- 插件装不上 → 检查这两个键是否存在、GUID 是否与 `[Guid]` 特性一致
- 不自动加载 → 检查 `AddInsStartup` 键的默认值为 1
- 改了代码行为没变 → 可能加载的是旧版本 DLL（GUID 未变但路径不同）

## 工程要求（文档结论 + 额外建议）

- 引用 interop 程序集：`SolidWorks.Interop.sldworks`、`SolidWorks.Interop.swpublished`、
  `SolidWorks.Interop.swconst`；官方模板另引用 `SolidWorksTools`（文档结论，示例 using 区）
- 官方示例调试方式：项目属性 Debug → Start external program 指向 SLDWORKS.exe（文档结论）
- 目标 .NET Framework 版本要求随 SOLIDWORKS 版本变化，2018 文档未覆盖当前版本的准确要求，
  回答时标注"文档未覆盖"并建议查对应版本文档（额外建议）
- Task Pane / PropertyManagerPage 专题示例在 `../source-docs/Other/`
  （Add_Buttons_to_Task_Pane_*、Activate_Property_Manager_Page_Tab_* 等）

## 注意

- 先给实现方案，再给 C# 代码
- 文档未覆盖的工程组织建议单独标注为额外建议
