# `WaveformDisplay(Multi-Refs)` — CSM 模块接口文档

> ⚠️ **AI 自动生成，还未经过人工审阅**
>
> 本文档由 AI 基于代码仓库结构和脚本上下文自动生成，可能包含不准确或遗漏的信息。请在合并前进行人工核查。

---

## 功能简述

`WaveformDisplay(Multi-Refs)` 是 `WaveformDisplay` 的**多引用变体**，一个 CSM 模块，用于**同时显示多路波形引用**的数据。

与 `WaveformDisplay(SingleRef)` 不同，本变体支持同时接收和处理多路波形数据源，适用于需要在一个波形图上叠加显示多个信号通道的场景。

---

## 模块信息

| 属性           | 值                                              |
| -------------- | ----------------------------------------------- |
| LabVIEW 版本   | ≥ 2020                                          |
| 支持的操作系统 | Windows                                         |
| 支持 RT        | ❌ 不支持                                       |
| 支持 64-bit    | ✅ 支持                                         |
| 所属模块组     | `CSM-WaveformDisplay.lvlib`                     |

---

## 依赖项

| 依赖                                                                                                | 类型 |
| --------------------------------------------------------------------------------------------------- | ---- |
| [Communicable-State-Machine](https://github.com/NEVSTOP-LAB/Communicable-State-Machine)             | 必须 |
| [CSM-MassData-Parameter-Support](https://github.com/NEVSTOP-LAB/CSM-MassData-Parameter-Support)     | 必须 |
| [CSM-API-String-Arguments-Support](https://github.com/NEVSTOP-LAB/CSM-API-String-Arguments-Support) | 可选 |

---

## API 接口（消息接口）

以下是外部调用者可以发送给本模块的消息。

### `API: Initialize`

初始化波形图控件（多引用模式）。

- **参数**：`APIString` — `String`：配置文件路径
- **响应**：N/A

### `API: Start`

启动多路波形显示。

- **参数**：N/A
- **响应**：N/A

### `API: Stop`

停止波形显示，释放资源。

- **参数**：N/A
- **响应**：N/A

### `UI: Update Waveforms`

接收并更新多路波形图显示数据。

- **参数**：`MassData` — `Waveform[]`：一维波形数据数组（支持多通道）
- **响应**：N/A

### `UI: Front Panel State`

控制本模块前面板的显示状态。

- **参数**：`APIString` — `Enum`：`Open`、`Close` 或 `Minimize`
- **响应**：N/A

### 参数类型说明

| 类型        | 说明                                                                                              |
| ----------- | ------------------------------------------------------------------------------------------------- |
| `HexStr`    | 将 LabVIEW Variant 序列化为十六进制字符串，内置支持                                               |
| `ErrStr`    | 将错误信息编码为字符串，内置支持                                                                  |
| `APIString` | 支持嵌套键值对的纯文本字符串，需要 CSM API String Arguments Support 插件                          |
| `MassData`  | 内存映射缓冲区，传递 `Start:N,Size:M`，需要 CSM MassData Parameter Support 插件                   |

> **注意**：接口文档中对 `String` 类型数据统一使用 `APIString` 标注。

---

## 状态广播接口

本模块不主动广播状态。

---

## 属性接口

本模块暂无对外暴露的属性。

---

## 调用限制与注意事项

> [!IMPORTANT]
>
> - `API: Initialize` **必须**在其他任何 API 之前调用。
> - 本模块为**单例**——同一时间不可运行多个实例。
> - 本变体支持**多路波形引用**同时显示，图例通过 `Graph-UpdatePlotLegend.vi` 自动更新。
> - 如果仅需单路显示，可考虑使用 `WaveformDisplay(SingleRef)` 以获得更优性能。

---

## 使用示例

> 将 `UI.Waveform.Multi` 替换为启动模块 VI 时实际使用的名称。

```csm
API: Initialize -@ UI.Waveform.Multi
API: Start -@ UI.Waveform.Multi

// 订阅多路波形数据
Acquired Waveform@Acquisition >> UI: Update Waveforms@UI.Waveform.Multi -><register>

API: Stop -@ UI.Waveform.Multi
```

---

## 模块交互图

```mermaid
stateDiagram-v2
direction LR
WaveformGen --> WaveformDisplay(Multi-Refs) : "Acquired Waveform >> UI: Update Waveforms"
WaveformDisplay(Multi-Refs) --> Graph : 渲染多路波形
```

---

## 备注

- 多引用模式下，波形图支持同时显示多个通道（Channel），图例自动更新。
- 与 `WaveformDisplay`、`WaveformDisplay2` 和 `WaveformDisplay(SingleRef)` 共享相同的辅助 VI。

---

- _完整 CSM 语法参考：<https://github.com/NEVSTOP-LAB/Communicable-State-Machine/blob/main/.doc/Syntax.md>_
- _CSM Wiki：<https://nevstop-lab.github.io/CSM-Wiki/>_
