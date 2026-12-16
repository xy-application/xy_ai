# 快速特征无监督异常检测 (FeatureAnomalyDetector)

`FeatureAnomalyDetector` 是基于 EfficientAD 网络的“极速无监督瑕疵检测中枢”。仅需少量正常无瑕疵样本进行训练标定，即可在工业生产线上对划痕、污渍、缺角、异物等未知缺陷进行毫秒级检测，生成缺陷热力图（Heatmap）并标出瑕疵连通域边界。

## 核心机制与算法原理

1. **教师-学生特征金字塔网路 (Student-Teacher Network)**：通过比较预训练教师网络与学生网络对图像局部特征的预测偏差。当输入正常无瑕疵图像时两者特征高度一致；当遇到未见过的瑕疵区域时偏差剧烈增大。
2. **像素级热力图与连通域提取**：将偏差矩阵转换为灰度热力图（Heatmap），通过 `noise_floor` 扣除底层杂讯，应用 `defect_threshold` 进行二值化分割，自动提取面积大于 `min_area` 的缺陷连通域。
3. **标定分位数映射与 Mask 掩膜屏蔽**：应用 `s_min` 与 `s_max` 标定区间将原始异常响应归一化至 $[0.0, 1.0]$ 置信度；同时支持叠加二值化 Mask 掩膜，自动屏蔽非待检区域（如背景夹具）。

## 运行参数

* **EfficientAD 模型路径 (`model`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: EfficientAD-S 特征异常检测 ONNX 模型文件路径。
* **输入图像/截图 (`image`)**
  * 类型: `string`
  * 默认值: `"screen"`
  * 描述: 待检测图像路径或 `"screen"` 表示捕获当前屏幕。
* **检测屏蔽掩膜 (`mask`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 可选的二值化屏蔽 Mask 图像路径，黑底白花用于排除无需检测的背景干扰。
* **缺陷判定阈值 (`defect_threshold`)**
  * 类型: `number` (Real)
  * 默认值: `"0.35"`
  * 描述: 判定为缺陷的最小热力得分阈值（0.0~1.0）。常用预设：`"0.35"`, `"0.50"`, `"0.70"`。
* **底噪切除阈值 (`noise_floor`)**
  * 类型: `number` (Real)
  * 默认值: `"0.05"`
  * 描述: 滤除微弱背景杂讯的底噪声门槛。常用预设：`"0.05"`, `"0.10"`。
* **最小缺陷面积 (`min_area`)**
  * 类型: `number` (Integer)
  * 默认值: `"4"`
  * 描述: 判定为有效瑕疵的最小连通域像素面积。常用预设：`"4"`, `"10"`, `"25"`。
* **伪彩热力图颜色 (`colormap`)**
  * 类型: `enum`
  * 默认值: `"jet"`
  * 描述: 输出调试热力图的色彩映射规则。预设可选值：`jet`, `viridis`。

## 输出与上下文变量

* **返回值类型**: `AnomalyResult` (Object)
* **返回值描述**: 包含全局异常得分、缺陷连通域数量、热力图图像及全量瑕疵 Bounding Box 列表的领域对象。

## 使用示例

### 示例 1：默认高效异常检测与热力图输出

```json
{
    "tag": "FeatureAnomalyDetector",
    "model": "C:/models/efficientad_s.onnx",
    "image": "screen",
    "defect_threshold": "0.35",
    "noise_floor": "0.05",
    "min_area": 4,
    "colormap": "jet"
}
```
