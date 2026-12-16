# 图像通用分类与防漏检安全网关 (ImageClassification)

基于 MobileNetV4 / ConvNeXt 等轻量神经网络的高性能图像分类与工业二检防漏检安全网关算子。支持本地 ONNX 模型推理与外部 JSON 结果解析双模式，内置防漏检非对称安全网关，解决“反向白名单击穿”痛点。

## 1. 核心特性
- **双模式运行 (Dual-Mode Execution)**：
  - **模式 1 (ONNX 本地推理)**：传入 `image` 与 `model` (`.onnx`)，本地执行高性能神经网络推理；
  - **模式 2 (外部/远端 JSON 解析)**：传入 `classification_results` 字符串（非空），跳过本地推理，直接解析云端/第三方 API 分类结果。
- **防漏检非对称安全网关 (Asymmetric Safety Gatekeeper)**：
  - **真缺陷严拦截 ($\epsilon_{\text{leak}}$)**：若 $P(\text{Defect}) \ge 0.01$（1% 倾向），强行拒绝放行（`silent_pass = false`）；
  - **假阳性高确信下限 ($\theta_{\text{fp}}$)**：最高假阳性类名置信度需 $\ge 0.90$；
  - **空间裕度 Margin ($\Delta_{\text{margin}}$)**：要求 $P(\text{FP}_{\text{max}}) - P(\text{Defect}) \ge 0.85$；
  - **临界伪随机抽样 (Borderline Sampling)**：对 $P \in [0.90, 0.95]$ 的样本按 5% 伪随机抽样送第三道与复核台，驱动 MLOps 数据回流。

## 2. 属性参数说明

| 属性名称 | 内在类型 (Intrinsic Type) | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `image` | `Path` | `""` | 待分类图像路径或变量（模式 1 使用） |
| `model` | `Path` | `""` | 本地 ONNX 分类模型文件路径 |
| `labels` | `Path` | `""` | 包含类别名称清单的文本文件路径 |
| `classification_results` | `String` | `""` | 外部/远端 API 分类结果 JSON 字符串（非空时优先直接解析此 JSON，跳过本地 ONNX 推理） |
| `framework` | `String` | `"onnx"` | 底层推理执行后端 |
| `softmax` | `Boolean` | `true` | 是否对 Logits 执行指数归一化 |
| `enable_asymmetric_gate` | `Boolean` | `true` | 是否开启内置防漏检非对称安全网关计算 |
| `defect_class_name` | `String` | `"true_defect"` | 训练模型中标记“真缺陷”的类别标签名称（如 `"true_defect"` / `"defect"`） |
| `defect_prob_max_limit` | `Number` | `0.01` | 真缺陷允许概率上限 $\epsilon_{\text{leak}}$（超过此概率强行拒绝静默放行） |
| `fp_prob_min_limit` | `Number` | `0.90` | 最高假阳性类别置信度下限 $\theta_{\text{fp}}$ |
| `asymmetric_margin` | `Number` | `0.85` | 要求 $P(\text{FP}_{\text{max}}) - P(\text{Defect}) \ge 0.85$ |
| `sampling_rate_borderline` | `Number` | `0.05` | 对 $[0.90, 0.95]$ 临界放行切片强制抽样送第三道的比例 |

## 3. 输出变量

| 变量名称 | 内在类型 (Intrinsic Type) | 说明 |
| :--- | :--- | :--- |
| `top_class` | `String` | 预测得分最高的类别名称 |
| `top_score` | `Number` | 预测最高得分 (0.0 ~ 1.0) |
| `classification_results` | `String` | 格式化的各类别概率 JSON 数组 |
| `silent_pass` | `Boolean` | 是否静默放行（开启网关时有效，`true` 表示符合白名单，`false` 表示存疑或包含缺陷） |
| `route_to_stage3` | `Boolean` | 是否流转至第三道 PatchCore 开集兜底（`!silent_pass`） |
| `sample_reason` | `String` | 网关判决原因（如 `"passed_whitelist"`, `"rejected_high_defect_prob"`, `"rejected_insufficient_margin"`, `"borderline_random_sampled"`） |
