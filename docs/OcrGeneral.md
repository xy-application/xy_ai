# 通用文字识别 (OcrGeneral)

工业级端到端高精度文字识别套件，在底层自动串联文本检测、方向校正与文字识别闭环流水线，并在 Windows 平台支持系统原生 OCR 引擎降级兜底。

## 权限与平台要求
* **平台要求**：全平台通用 (Windows / macOS / Linux)
* **硬件加速**：自适应适配 DirectML (Windows) / CoreML (macOS) / CPU

## 运行参数

| 参数名 | 类型 | 默认值 | 描述 |
| :--- | :--- | :--- | :--- |
| `image` | MixedType (FilePicker) | `""` | 待识别图像路径或当前屏幕截屏变量 |
| `engine` | String | `auto` | 识别引擎：`auto`（跟随全局 OCR 设置）、`tiny` / `small` / `medium`（PP-OCRv6 离线档位）、`default`（系统原生/自动兜底） |
| `enable_angle_cls` | MixedType (Boolean) | `true` | 是否自动检测并纠正倒置、旋转 90°/180°/270° 的文字行 |
| `score_threshold` | MixedType (Real) | `0.5` | 置信度过滤门限 (0.0~1.0) |

## 输出结构示例

输出友好型结构化业务数据：
```json
{
  "full_text": "订单编号: 20260904001\n合计金额: ￥1,280.00",
  "line_count": 2,
  "lines": [
    {
      "text": "订单编号: 20260904001",
      "score": 0.985,
      "rect": [50.0, 120.0, 260.0, 30.0],
      "center": [180.0, 135.0]
    }
  ]
}
```
