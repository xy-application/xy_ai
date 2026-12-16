# 🎯 精细重构缺陷检测 (RD4AD)

基于 RD4AD (CVPR 2022) 反向蒸馏无监督异常检测算法，利用预训练 Teacher 编码器提取多尺度特征，通过单类瓶颈层 (OCBE) 与 Reverse Student 解码器进行反向重构，通过计算多尺度重构特征的余弦相似度与 MSE 差异生成高精度像素级缺陷热力图。对复杂纹理、高反光咬花与非对齐件微小缺陷具有极高的定位精度。

## 输入参数

* `model` (Path)：包含了 `rd4ad_model.safetensors` 的模型文件或目录路径
* `image` (Path)：输入的待检测图像文件路径或变量（留空默认截取当前屏幕）
* `mask` (Path)：可选的二值化 ROI 掩码图片路径
* `defect_threshold` (Real)：归一化异常得分判定门限（0.0 ~ 1.0，默认 `0.35`）
* `noise_floor` (Real)：底噪切除门限（默认 `0.05`）
* `s_min` (Real)：正品标定下界 S_min 分位数（默认 `0.0`）
* `s_max` (Real)：正品标定上界 S_max 分位数（默认 `1.0`）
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
