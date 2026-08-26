# Null and Nothing Cases

活动文档为空、对象转换失败、链式调用报错的排查入口。

## 最短排查链路

```text
1. 应用对象取到了吗？
   VBA: swApp Is Nothing?  → Set 写法检查（见 ../macros/vba-macro-overview.md）
   Add-in: ConnectToSW 是否被调用、ThisSW 转换是否成功
2. ActiveDoc 是 Nothing/null 吗？
   → 多数情况：当前根本没有打开的文档，或文档在后台未激活
3. 类型判断对吗？
   GetType() == swDocASSEMBLY / swDocPART / swDocDRAWING
   → 判型前不要强转具体文档接口
4. 转换时机对吗？
   文档刚打开/重建后立即访问可能拿不到完整对象；事件回调里注意文档生命周期
```

## 常见根因清单（额外建议）

| 根因 | 特征 | 处理 |
|---|---|---|
| 没有打开任何文档 | `ActiveDoc` 为 Nothing | 先打开或提示用户 |
| 后台静默打开的文档不是活动文档 | `OpenDoc6` 后 `ActiveDoc` 仍是旧文档 | 用 OpenDoc6 返回值，不要依赖 ActiveDoc |
| 强转类型不匹配 | InvalidCastException | 先 `GetType()` 判型再转 |
| 入口 Sub 不对（VBA） | 宏无反应或直接 91 | 确认从 `Sub main()` 启动 |
| 录制宏缺前置代码 | 缺 `Set swApp = ...` | 补对象获取链 |
| COM 对象提前释放（C#） | 二次访问时报错 | 见 `com-lifecycle-and-units.md` |

## 回答要求

- 先给最短排查链路
- 再列出文档能支持的 API 检查点（判空写法、GetType 判型在 source-docs 示例中普遍存在）
- 文档未覆盖的经验性建议单独标注
