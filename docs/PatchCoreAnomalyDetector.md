# 记忆银行 PatchCore 异常检测 (PatchCoreAnomalyDetector)

`PatchCoreAnomalyDetector` 是工业界高精确度的“记忆银行（Memory Bank）无监督缺陷检测中枢”。通过构建正常样本的局部特征向量记忆表，使用 K-近邻（K-NN）检索测量输入图像与正常样本之间的距离偏差，专治极度微小、高隐蔽性的工业微瑕疵。

## 核心机制与算法原理

1. **局部 Patch 特征记忆银行 (Memory Bank)**：利用预训练骨干网络（如 ResNet / WideResNet）提取正常样本图像的层次化 Patch 局部特征，构建核心记忆表。
2. **K-NN 欧氏距离最近邻检索 (`neighbors_k`)**：在推理阶段提取待检图像的局部 Patch 特征，检索 Memory Bank 中最接近的 $K$ 个正常特征，以欧氏距离作为瑕疵异常得分。
3. **精准微瑕定位与热力图输出**：由于 Memory Bank 覆盖了全量的正常纹理细节，能够以极高敏锐度捕获极微小的点状黑斑、裂纹与变色。

## 运行参数

* **Memory Bank 目录与模型 (`memory_bank`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 预先构建的 Memory Bank 特征目录及索引文件。
* **特征提取骨干权重 (`backbone_model`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: ResNet/WideResNet 特征提取骨干 ONNX 模型路径。
* **输入图像路径 (`image`)**
  * 类型: `string`
  * 默认值: `"screen"`
  * 描述: 待检测图像路径或 `"screen"`。
* **K-NN 检索邻居数 (`neighbors_k`)**
  * 类型: `number` (Integer)
  * 默认值: `"9"`
  * 描述: 距离匹配时检索的近邻样本数 $K$。常用预设：`"5"`, `"9"`, `"15"`。
* **缺陷判定阈值 (`defect_threshold`)**
  * 类型: `number` (Real)
  * 默认值: `"0.35"`
  * 描述: 判定为缺陷的最小得分阈值。常用预设：`"0.35"`, `"0.50"`, `"0.70"`。
* **最小缺陷面积 (`min_area`)**
  * 类型: `number` (Integer)
  * 默认值: `"4"`
  * 描述: 判定为有效瑕疵的最小像素面积。

## 输出与上下文变量

* **返回值类型**: `AnomalyResult` (Object)
* **返回值描述**: 包含 PatchCore 置信度得分、异常热力图与缺陷框坐标的 `AnomalyResult` 对象。

## 使用示例

### 示例 1：基于 Memory Bank 精确微瑕检测

```json
{
    "tag": "PatchCoreAnomalyDetector",
    "memory_bank": "C:/models/patchcore_bank/",
    "backbone_model": "C:/models/wide_resnet50.onnx",
    "image": "screen",
    "neighbors_k": 9,
    "defect_threshold": "0.35"
}
```
