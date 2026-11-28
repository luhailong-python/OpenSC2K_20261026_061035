# 《云间城记》地下资源历史候选阶段

2026-11-12当前地下35源槽及辅助状态已由[基础设施最终交付](infrastructure-final.md)收口，首选为统一实体族和最终三档，入口`assets/world/infrastructure-final/manifest.json`。以下保存早期平面／实体混合候选的真实生产说明与当时未验收项，不能替代当前首选表示。

本批次在 E 项目写入，F 美术仓库只读；未操作 Git、Push 或主世界索引。地下 35 个非空 XUND 源槽与 9 种 normal zone 均有真实内置图像工具原画。**原画覆盖、几何通过、可导出和整款美术验收是不同结论，本包未宣称整款游戏完成。**

## 可直接审阅的文件

- `previews/world-underground-review.html`：自包含真实 PNG 审阅，35 源槽、17 水态、2 个混合层独立显隐、9 区划底面、14 线框。
- `previews/world-underground-volumes.html`：8 个实体坡形的实际 WebGL，显示/隐藏原生土面与转动视角。
- `records/world-underground-manifest.json`：35 主槽与全部辅助输出的文件、SHA256、来源链。
- `records/world-underground-qa.json`：当前哈希绑定 QA 与具体未完成项。
- `assets/world/underground/export-31/{large,medium,small}`：35 主槽的 768、384、192 方形透明 PNG。
- `assets/world/underground/export-32/{large,medium,small}`：68 水态帧、14 线框、9 区划底面、供水覆盖地面 467，共 92 项的三档 PNG。
- `assets/world/underground/volume-31`：8 个真实实体坡形 JSON/OBJ/MTL 与真实原画像素材质。

总计 127 项 × 3 档 = **381 张规范 PNG**。大档逻辑地格 512×256，四角高度每源级 192px，共同枢轴 `(384,512)`；另有未填充的原生组件、材质、源图与历史候选保留在各专用目录。

## 来源与实现

`records/world-31-production.json` 记录地下原画，`records/world-32-aux-production.json` 记录 9 区划原画。每张真实原画保留 `.generation.json`、prompt、参考图和 call receipt；工具未公开实际 model/quality，均写 `null`，配置目标不冒充实际型号。

22 个平面管/轨模块以真实原画作单一均匀相似变换，再抽取同一原画母版的端臂像素统一接口。中心管接头作均匀缩小、定位和 Alpha 裁切；未绘制新的管/轨 RGB。普通地面以真实原画内接裁切、统一缩小、整数等角格平移与 Alpha 加权重叠形成可平铺材质；10 张实际 3×3 重复板均已查看。

8 张最初 AI 坡形未符合源码精确坡高；后来的平面 RGBA 网格也在远向坡上变成薄片。因此保留这些候选并明确未通过，另交真实有厚度的圆管、箍环、固定件、钢轨、枕木与底床几何。几何复用地形源角高投影：格边长 √2，源高度 √3/2，45° yaw、30° pitch。5 种材质为原画内部字节不变裁切；jade/ivory 为原画管段 1:1 均匀旋转后裁切，以保留真实手绘高光与磨损。模型截图和透明 PNG 是实际 WebGL 渲染，**不是新 AI 原画，也不是非均匀扭曲的坡形 PNG**。

水态是授权的 `code-semantic-overlay` 数据状态层，叠在真实管道上。17 个 watered 槽 450–466 各有 4 帧、200ms/帧、800ms 循环，蓝色覆盖与状态脉冲只出现在真实管身内，不声称流体录像或新 AI 管道原画。源 467 为同一真实土面叠加语义供水覆盖层。14 线框也是精确语义数据几何，未冒充 AI 世界原画。

混合槽 1f 的供水为 EW、地铁为 NS；20 相反。供水层从各自真实原画提取，隐藏供水时显示完整未遮挡的同轴原生地铁母版，隐藏地铁时仅显示管道/支架；两层均隐藏时由渲染器显示对应线框。源码 `pipes` 指覆盖状态显示，`mains` 指水主管可见，`subways` 指地铁可见，不能把这三个开关混为一个。空 XUND、piped/watered 与覆盖地面选择仍应按 `painter.rs` 的逻辑接入。

## 当前核验

- 35 主源槽连续覆盖 01–23；真实原画与 generation hash 无失败。
- 381 规范 PNG 全部非空、透明边界、尺寸正确，来源/输出 hash 无失败。
- 22 平面模块的 56 个必要端口最大中心偏差 0.75px；每个模块均有同一个不透明连通组件到达所有必要端口。
- 8 实体坡形共 16 个邻接接口，边界顶点最大缝隙 0，法线长度误差约 2.22e-16。
- 17 水态四帧均不同，68 帧相对干态的几何/Alpha 足迹位移为 0。
- 实际 WebGL 与审阅浏览器记录均无 JS error；模型 `glError=0`。
- 已实际查看原画、平面模块 contact、两套真实 5×5 拼装、全部地面 3×3、混合显隐、水态帧和实体模型/透明导出。

## 尚未达到整款美术验收的部分

1. 8 实体坡形的材质与固定件细节仍比手绘平面模块简单，尚未通过统一风格终稿验收。拟补的 6 材质原生 atlas 调用返回 HTTP429 `usage_limit_reached`，未返回文件；已保留 `records/world-calls/32-underground-materials-01.json`。遵照 root 指示停止新 AI 调用、重试与 API 路由。
2. 平面内部转辙钢轨轨距、管箍拼接在目标游戏缩放下的最终美术验收和列车净空尚未完成。端口数值和不透明连通性并不能证明这些条件。
3. Unity 导入器、碰撞、地铁深度、动态编辑、车流穿越和源渲染层语义接入未运行验证。

## 重建顺序

原图生成不在重建步骤中，需保留已有 native 原图。以下仅确定性处理或实际本地 GPU 渲染：

```text
python tools/register_aux_surfaces32.py
python tools/register_underground31.py
python tools/assemble_underground_ports31.py
python tools/build_underground_wireframes32.py
python tools/finalize_underground_specials32.py
python tools/build_underground_mesh31.py       # 保留失败的平面坡候选证据
python tools/build_underground_volumes31.py
python tools/build_underground_states32.py
node tools/render_underground_export.mjs
python tools/export_underground31.py
python tools/preview_underground31.py
node tools/review_underground_volumes.mjs
node tools/review_underground_browser.mjs
python tools/verify_underground31.py
```

本地 GPU 工具使用独立 headless Chrome 与当前桌面运行时自带 Playwright，未使用用户浏览器资料。Python 需要 NumPy、Pillow、OpenCV。重建会把相应视觉审阅标记重新置为待审；更改像素后应重新查看实际输出，再更新视觉证据，不能只恢复旧通过标记。
