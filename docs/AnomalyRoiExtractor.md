# 缺陷 ROI 图像块提取与二次精验 (AnomalyRoiExtractor)

`AnomalyRoiExtractor` 是工业 AI 瑕疵检测双阶段 (Two-Stage Verification) 管线中的“感知上下文裁剪与子流程分发中枢”。接收第一阶段异常检测算法（如 `FeatureAnomalyDetector` / `PatchCoreAnomalyDetector` / `RD4ADAnomalyDetector`）输出的瑕疵候选区域与热力图，自动在原始高分辨率大图上进行上下文扩展外扩（Context Margin Padding），归一化裁剪为指定尺寸的 Patch 图像块，并支持触发子流程 (Subflow) 迭代精验。

## 核心机制与算法原理

1. **第一阶段结果解析与候选选择 (`selection_mode`)**：解析输入的 `AnomalyResult` 领域对象，按选择策略筛选缺陷候选：
   * `First`: 提取综合置信度最大的首个缺陷区域。
   * `MaxScore`: 提取热力图得分峰值最高的异常核心区域。
   * `All`: 提取全量缺陷连通域区域并按批次/循环分发。
2. **感受野上下文外扩 (Context Margin Ratio)**：在原始候选 Bounding Box 基础上按 `context_margin_ratio`（如 0.4 对应 40% 边距）向四周动态外扩，确保包含完整的瑕疵边缘与周围正常基材纹理。
3. **图像双三次插值归一化与引导去噪 (`denoise_filter`)**：使用 Lanczos3 或 Guided Filter 对 Patch 进行高频降噪与分辨率归一化缩放（`target_size`，如 256x256），提升第二阶段二次分类/二分类模型的识别准确率。
4. **子流程循环分发 (Subflow Loop Dispatcher)**：当配置 `callback_subflow` 时，逐个将生成的 Patch 传入子流程进行二次推演。

## 运行参数

* **源大图对象/路径 (`source_image`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 待裁剪的原始高清图像路径或变量引用（如 `${Image_1}`）。
* **第一阶段异常检测结果 (`anomaly_result`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 上游异常检测动作输出的 `AnomalyResult` 对象引用（如 `${FeatureAnomalyDetector_1}`）。
* **缺陷选择策略 (`selection_mode`)**
  * 类型: `enum`
  * 默认值: `"First"`
  * 描述: 缺陷候选提取模式。预设可选值：
    * `First`: 提取首个最显著缺陷。
    * `MaxScore`: 提取分数峰值最高点区域。
    * `All`: 提取全量缺陷候选。
* **感受野外扩比例 (`context_margin_ratio`)**
  * 类型: `number` (Real)
  * 默认值: `"0.4"`
  * 描述: 围绕缺陷框四周外扩背景纹理的比例（0.4 即外扩 40% 边距）。常用预设：`"0.2"`, `"0.4"`, `"0.6"`。
* **目标 Patch 图像尺寸 (`target_size`)**
  * 类型: `number` (Integer)
  * 默认值: `"256"`
  * 描述: 归一化输出给第二阶段分类器的图像块分辨率 (px)。常用预设：`"224"`, `"256"`, `"512"`。
* **高频去噪预滤镜 (`denoise_filter`)**
  * 类型: `enum`
  * 默认值: `"none"`
  * 描述: 预处理去噪算法。预设可选值：`none` (不处理), `guided` (引导滤波去噪)。
* **回调子流程表名 (`callback_subflow`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 可选的子流程表名，对每个提取出的 Patch ROI 依次调用子流程执行二次推理。

## 输出与上下文变量

* **返回值类型**: `Image` (或 Patch 列表对象)
* **返回值描述**: 归一化提取后的瑕疵 Patch 图像对象及对应的 ROI 边界数据。

## 使用示例

### 示例 1：提取最大得分瑕疵 Patch 用于二次精验

```json
{
    "tag": "AnomalyRoiExtractor",
    "source_image": "${captured_frame}",
    "anomaly_result": "${FeatureAnomalyDetector_1}",
    "selection_mode": "MaxScore",
    "context_margin_ratio": "0.4",
    "target_size": "256",
    "denoise_filter": "guided"
}
```

### 示例 2：全量缺陷 ROI 循环分发至子流程

```json
{
    "tag": "AnomalyRoiExtractor",
    "source_image": "${inspect_img}",
    "anomaly_result": "${PatchCoreAnomalyDetector_1}",
    "selection_mode": "All",
    "context_margin_ratio": "0.3",
    "target_size": "224",
    "callback_subflow": "subflow_secondary_classifier"
}
```
