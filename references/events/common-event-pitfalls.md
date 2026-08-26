# Common Event Pitfalls

事件未触发、绑定后失效、文档切换后回调丢失的排查入口。

## 官方示例中的事件模式（文档结论）

source-docs 中 Add-in 示例的标准做法
（出自 `../source-docs/Other/Add_Button_to_Context-sensitive_Menu_Example_CSharp.md`）：

1. ConnectToSW 里保存应用对象引用：`SwEventPtr = (SldWorks)iSwApp;`
2. 用 `Hashtable openDocs = new Hashtable();` 字段保存各打开文档的事件处理对象
3. `AttachEventHandlers()` 绑定，`DisconnectFromSW()` 里 `DetachEventHandlers()` 解绑

即官方示例本身就依赖"**把事件接收器存为类字段保活**"这一模式。
相关事件示例可回溯：

- `../source-docs/Assembly/Fire_Notification_When_Changing_a_Table_in_an_Assembly_Document_Example_CSharp.md`
- `../source-docs/Assembly/Fire_Notifications_When_Renaming_Part_Document_Belonging_to_Assembly_Example_CSharp.md`
- `../source-docs/Assembly/Fire_Undo_and_Redo_Pre-_and_Post-notifications_in_Assembly_Document_Example_CSharp.md`
- `../source-docs/Assembly/Fire_Events_When_Dragging_Instant3D_Manipulator_in_an_Assembly_Example_CSharp.md`

## 排查顺序

1. 先确认用户是宏还是 Add-in（两者事件机制不同）
2. 确认绑定对象级别：应用级（SldWorks 通知）还是文档级（ModelDoc2 通知）
3. C# 场景确认事件接收器是否被 GC 回收（见下）
4. 确认文档级事件在关闭/重开文档后是否重新绑定
5. 确认 DisconnectFromSW 是否正确解绑（不解绑会导致重复触发或崩溃）

## 常见根因（额外建议）

- **接收器被 GC**：C# 中把事件处理对象声明为局部变量，委托链被回收后不再回调；
  官方示例用字段 + Hashtable 保活正是为此。把 sink 存成类字段即可。
- **文档级事件只绑了一次**：绑定发生在某个文档上，用户切换/重开文档后旧绑定失效；
  需监听应用级文档变化通知，在新文档上重新挂接文档级事件。
- **宏里绑定事件后宏结束**：VBA 宏作用域结束时对象销毁；需要常驻监听时改用 Add-in 或让对象保持全局引用。
- **重复绑定**：ConnectToSW 被多次调用时先解绑再绑定。

以上四条为社区经验与官方示例模式的归纳，非 sw_api_md 文字结论，回答时须单独标注。

## 回答要求

- 先给事件链路和排查顺序
- 再给文档支持的对象和示例来源
- 超出文档部分单独标注为额外建议
