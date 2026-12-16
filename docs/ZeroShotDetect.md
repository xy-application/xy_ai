# ZeroShotDetect - 零 Shot 开放词汇目标检测

基于 YOLOE-26 开放词汇视觉推理引擎，无需提前截取示例样本小图，直接使用自然语言描述（如 `"红色关闭按钮"`、`"购物车图标"`）即可精准定位屏幕物体与 UI 控件。

## 参数说明

* `image` (FilePicker/String)：输入的源图像路径或变量（留空默认截取当前活跃全屏）
* `prompt` (String)：自然语言目标描述 Prompt（如 `"红色关闭按钮"`、`"搜索框"`；留空或 `*` 返回所有 YOLOE-26 检出目标）
* `model_type` (String)：开放词汇推理引擎（`Auto` 自动 / `YOLOE-26` 实时开放词汇 / `MobileSAM` 扣图分割 / `Florence2-VLM` 多模态）
* `confidence` (Real)：置信度门限（默认 0.35）
* `search_region` (String)：搜索区域 ROI（`x, y, w, h`）
* `output_path` (String)：可选红框高亮标注调试图存盘路径

## 输出变量

* `last_vision_status` (Boolean)：开放词汇检测是否查找到符合描述的目标
* `last_vision_elapsed_ms` (Real)：AI 模型推理耗时（毫秒）
* `last_vision_point` (Point)：最佳匹配目标的中心点坐标
* `last_vision_points` (List<Point>)：所有匹配目标的中心点坐标列表
* `last_vision_rect` (Rect)：最佳匹配目标的外接矩形框
* `last_vision_rects` (List<Rect>)：所有匹配目标的外接矩形框列表
* `last_vision_score` (Real)：AI 匹配匹配置信度得分 (0.0~1.0)
* `last_vision_count` (Number)：找到的符合描述的目标数量
