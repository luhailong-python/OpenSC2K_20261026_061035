# 云间城记 · 桥隧与高速美术交付

35 个源 ID、4 个匝道 FLIPPED 变体已制作，提供透明 PNG、可编辑 mesh JSON、OBJ、共享 MTL、原生材质来源与逐文件 SHA256。统一入口为本目录 manifest.json；WebGL 实景入口为 previews/world-bridge-highway-final.html。

本批以原生手绘 RGB 材质贴在实际三维几何上完成。PNG 是该三维资产在固定等距镜头的渲染派生，原始 AI 画稿单独保留，不以原画存在证明几何合格，也不把派生图声称为新增原生细节。

| 范围 | ID |
| --- | --- |
| 四向公路隧道 | 3f–42 |
| 四向铁路入地 | 6c–6f |
| 悬索五段 | 51–55 |
| 升降塔 / 普通堤桥 / closed / open | 56 / 57 / 58 / 59 |
| 铁路桥 / 带墩铁路桥 / 水上电力 | 5a / 5b / 5c |
| 匝道及其 FLIPPED | 5d–60，各两种状态 |
| 2×2 坡道 / 弯道 / 立交 / 交替加固桥 | 61–64 / 65–68 / 69 / 6a–6b |

每个 `xbld-XX.png` 的画布为 2048×2048。地面或水面上的格中心 anchor 是自左上计 `[1024,1408]`，Unity 的底部原点归一化 pivot 为 `[0.5,0.3125]`。不要以画布中心替代世界落点。1 格投影 512×256，2×2 复合占地投影 1024×512；单位像素密度为 256。

全部 39 项另有中、小两档，均直接从已有大图等比缩小，大图字节与桥梁 UI 插画保持原样。`medium/` 中图 1024×1024，anchor `[512,704]`、PPU128；`small/` 小图 512×512，anchor `[256,352]`、PPU64。每项 `outputs` 均列出 large / medium / small 的文件、SHA、锚点、PPU 与源码 `sourceSpriteId`。大、中、小源码槽为数值 XBLD code + 1000 / 500 / 0；FLIPPED 变体复用基本项的 `sourceAssetId` 和 sprite 槽，以 `sourceFlippedFlag=true` 区分。共 117 个“sprite ID + FLIPPED flag”组合，缩放审计为 records/world-33-35-three-scale-audit.json。

世界坐标 X 向东、Z 向南、Y 向上，单格边长 √2；镜头 yaw 45°、pitch 30°。一层地形高度 √3/2，投影 192px。普通道路与铁路桥桥面为水面上完整一层；普通高速端点为 96px 高；立交内部升高并留出真实下层净空。58 与 59 共用 pivot，59 是 58 整体垂直升高一层，平台保持水平；切换时不改画布或锚点。

桥梁 canonical PNG 沿 N–S。使用可编辑 mesh 可进行真实世界空间四分之一转向。匝道除基本 PNG 外另有 `xbld-5d-flipped.png` 至 `xbld-60-flipped.png`，包含对应的 JSON 与 OBJ。八种高低端来自 source onramp_orientation_test.gd，已逐项核对，不以简单 PNG 旋转替代。

材质应使用 unlit、double-sided，保留原生 Alpha。JSON UV 原点为 PNG 左上；OBJ 的 vt 已改为底部原点。MTL 的相对路径指向仓库现有原生材质，导入时保留其目录关系。隧道的 `native-darkness-occluder-no-collider` 仅遮蔽已入地内容，禁止自动据此生成阻断通路的碰撞体。

桥梁选择 UI 可用 `xbld-57.png`、`ui-lift.png`、`ui-suspension.png`。后二者分别是 56+58+56 与 51–55 的实际三维连续组合，像素密度为 210、160；世界 anchor 仍为 `[1024,1408]`。UI 缩略图按 manifest 的 alphaBoundingBox 等比缩小并居中内容。

独立审计读取已经保存的 PNG、mesh、OBJ 和原生生成记录，验证有限几何、索引、单位法线、材质 SHA、导出边界与 Alpha、八种匝道、悬索接缝、升降刚体、接口真实宽度与净空。审计文件为 records/world-33-35-infrastructure-independent-audit.json；实际浅深底视检图为 previews/world-33-35-final-light.jpg / dark.jpg。

本批美术生产已闭环。Unity 的导入器、碰撞体、交通遮挡和升降触发仍属于引擎接入工作，本批未声称已在 Unity 运行。

重建流程会重置验收状态：先 `python tools/build_bridge_highway_final.py`，再 `node tools/render_bridge_highway_final.mjs`，再 `python tools/qa_bridge_highway_final.py`；实际打开浅深底图和桥链检查后，才能执行 `python tools/finalize_bridge_highway_art.py --visual-reviewed`。随后执行 `python tools/export_bridge_highway_scales.py` 补齐三档与源码映射，最后执行 `python tools/verify_bridge_highway_delivery.py` 校验完整交付引用。
