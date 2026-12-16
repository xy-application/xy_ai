# 📦 秒级建库缺陷检测 (PatchCore)

基于 PatchCore (CVPR 2022) 工业级无监督异常检测算法，利用预训练特征骨干网络 (PDN/WideResNet) 提取多尺度中间层 (Layer2 + Layer3 640D) 特征，结合 K-Center Greedy 核心集 (Coreset) 内存库检索。无需多 Epoch 神经网络训练，仅需少量正品正常样本即可在秒级内完成 Memory Bank 建库与分位数标定，适合少样本快速上线的工业质检场景。

## 输入参数

* `memory_bank` (Path)：包含了 `memory_bank.safetensors` 与 `patchcore_meta.json` 的内存库目录路径
* `backbone_model` (Path)：可选的 Feature Extractor 骨干网络权重路径（默认自动读取 Teacher 权重）
* `image` (Path)：输入的待检测图像文件路径或变量（留空默认截取当前屏幕）
* `mask` (Path)：可选的二值化 ROI 掩码图片路径
* `neighbors_k` (Integer)：$k$-NN 距离检索的邻居节点数量（默认 `9`）
* `defect_threshold` (Real)：归一化异常得分判定门限（0.0 ~ 1.0，默认 `0.35`）
* `noise_floor` (Real)：底噪切除门限（默认 `0.05`）
* `s_min` (Real)：正品标定下界 S_min 分位数（默认自动从标定文件中读取）
* `s_max` (Real)：正品标定上界 S_max 分位数（默认自动从标定文件中读取）
* `max_patches` (Integer)：最大缺陷候选框数量上限保护（默认 `100`）
* `min_area` (Integer)：滤除噪点杂斑的最小像素面积门限（默认 `4`）
* `input_size` (Integer)：模型输入图像分辨率维度（默认 `256`）
* `ep_preference` (Enum)：硬件执行器首选（`auto` 自动 / `cuda` GPU 加速 / `cpu` SIMD 并行）
* `enable_tiled` (Enum)：切片重叠检测模式（`auto` 自动 / `enabled` 开启 / `disabled` 关闭）
* `overlap_ratio` (Real)：切片窗口滑动步长重叠比例（默认 `0.25` 即 25% 重叠）
* `mm_per_pixel` (Real)：像素至物理毫米比例（默认 `0.025` mm/px）

## 测试参数

* `colormap` (Enum)：热力图伪彩色映射方案（`jet` 蓝底红框工业默认 / `viridis`）
* `heatmap_alpha` (Real)：热力图与原图融合透明度比例（0.0 ~ 1.0，默认 `0.5`）

## 输出变量

* `is_defective` (Boolean)：全图是否存在超过阈值的异常缺陷
* `patch_count` (Integer)：检测到的连通域缺陷块数量
* `max_anomaly_score` (Real)：全图最大异常置信度得分 (0.0 ~ 1.0)
* `defects_json` (String)：包含所有缺陷边界框坐标 `[x, y, w, h]`、面积与峰值得分的 JSON 序列化字符串
* `result_object` (Object)：缺陷检测结构化结果对象
