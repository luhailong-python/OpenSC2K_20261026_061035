# 美术参考素材关联记录

2026-10-26，按用户要求将误写在 `F:\work\image` 素材 README 中的本项目关联记录迁回本项目。素材来源、实际使用位置、哈希及生成证据按原记录保留。

每节注明迁移前的 README 位置；原文中的“本目录”“本参考仓库”按该来源路径理解，本项目资源与证据的相对路径以本项目根目录为准。核实日期与阶段描述为原记录的时间状态。

---

原记录位置：[designs/attribute-panels/v2-painted/unity-slices/README.md](F:/work/image/designs/attribute-panels/v2-painted/unity-slices/README.md)

<!-- project-association-directory: E:\work\image\OpenSC2K_20261026_061035 -->
### OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）（2026-10-26）

- 项目／任务：**OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）**。功能参考 GitHub：[OpenSC2K/OpenSC2K](https://github.com/OpenSC2K/OpenSC2K.git)；该地址只用于研究城市经营功能与流程。成果 GitHub：**待用户补充**，当前没有提交、推送或发布本次成果。
- 美术参考仓库：`F:\work\image`；本对话正式制作目录：`E:\work\image\OpenSC2K_20261026_061035`。功能参考代码独立克隆于该目录 `reference/OpenSC2K/`，不与美术成果远端混用。
- 核实日期：2026-10-26。本记录只确认真实图片／资源关联；本阶段是本地图片与UI美术，未开展Unity工程、Prefab、C#、场景组装、接口或运行联调。旧项目的Unity验收记录不等于本项目验证。
- 关联类型：**直接复用**。以下22件现存PNG已核对Alpha／尺寸并按原字节复制；源路径以美术仓库根为基准，目标路径以本对话制作目录为基准。逐件哈希、原尺寸、Border L/B/R/T及历史来源文字见本项目 `assets/common-manifest.json` 与 `records/reuse-provenance.json`。

| 参考素材仓库相对路径 | 本项目实际资源路径 |
|---|---|
| `designs/attribute-panels/v2-painted/unity-slices/png/window_frame.png` | `assets/common/panel_main.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/paper_tile.png` | `assets/common/paper_tile.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/title_plate.png` | `assets/common/title_plate.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/button_primary.png` | `assets/common/button_primary.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/button_secondary.png` | `assets/common/button_secondary.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/button_scheme.png` | `assets/common/button_wide.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/dropdown_arrow.png` | `assets/common/dropdown_arrow.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/section_header.png` | `assets/common/section_header.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/close_button.png` | `assets/common/close_button.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/close_tassel.png` | `assets/common/close_tassel.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/step_minus.png` | `assets/common/step_minus.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/step_plus.png` | `assets/common/step_plus.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/step_plate.png` | `assets/common/step_plate.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/slider_track.png` | `assets/common/slider_track.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/slider_fill.png` | `assets/common/slider_fill.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/slider_thumb.png` | `assets/common/slider_thumb.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/notice_icon.png` | `assets/common/notice_icon.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/stat_field.png` | `assets/common/field_value.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/divider.png` | `assets/common/divider_vertical.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/pet_card_normal.png` | `assets/common/list_card_normal.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/pet_card_selected.png` | `assets/common/list_card_selected.png` |
| `designs/attribute-panels/v2-painted/unity-slices/png/portrait_frame.png` | `assets/common/portrait_frame.png` |

- 实际使用位置：本项目 `designs/` 城市经营界面的通用窗口、分栏纸面、标题、操作按钮、卡片／列表／页签、数值与滑杆、设置选择、锁定与提示，以及 `previews/` 状态预览。已渲染页面的逐资源使用位置以 `records/composition-manifest.json` 为准；其余状态件作为正式公共资源库交付，不能据此声称每件已在Unity运行。
- 所有动态标题、资金、人口、日期、数量、操作文案独立排版；没有将本目录原属性／服务器／装备业务转入城市经营系统。九宫格与Pivot在本项目中仍为Unity导入建议，待下一阶段实测。
- **改造使用（确定性颜色状态）**：源主按钮经本项目 `assets/common/button_primary.png` 派生 `button_primary_pressed.png` 和 `button_primary_disabled.png`；376×97画布、定位及Alpha逐像素保持。按下态RGB×0.80，禁用态26%原RGB+74%灰度；这两件未再调用生成模型、未新增原生细节。操作及源哈希见相邻 `.provenance.json`。
<!-- /project-association-directory: OpenSC2K_20261026_061035 -->

---

原记录位置：[designs/equipment-ui-20261008/README.md](F:/work/image/designs/equipment-ui-20261008/README.md)

<!-- project-association-directory: E:\work\image\OpenSC2K_20261026_061035 -->
### OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）（2026-10-26）

- 项目／任务：**OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）**。功能参考 GitHub：[OpenSC2K/OpenSC2K](https://github.com/OpenSC2K/OpenSC2K.git)；该地址只用于研究城市经营功能与流程。成果 GitHub：**待用户补充**，当前没有提交、推送或发布本次成果。
- 美术参考仓库：`F:\work\image`；本对话正式制作目录：`E:\work\image\OpenSC2K_20261026_061035`。功能参考代码独立克隆于该目录 `reference/OpenSC2K/`，不与美术成果远端混用。
- 核实日期：2026-10-26。本记录只确认真实图片／资源关联；本阶段是本地图片与UI美术，未开展Unity工程、Prefab、C#、场景组装、接口或运行联调。旧项目的Unity验收记录不等于本项目验证。
- 关联类型：**直接复用**。以下2件现存PNG已核对Alpha／尺寸并按原字节复制；源路径以美术仓库根为基准，目标路径以本对话制作目录为基准。逐件哈希、原尺寸、Border L/B/R/T及历史来源文字见本项目 `assets/common-manifest.json` 与 `records/reuse-provenance.json`。

| 参考素材仓库相对路径 | 本项目实际资源路径 |
|---|---|
| `designs/equipment-ui-20261008/sprites/checkbox_off.png` | `assets/common/checkbox_off.png` |
| `designs/equipment-ui-20261008/sprites/checkbox_on.png` | `assets/common/checkbox_on.png` |

- 实际使用位置：本项目 `designs/` 城市经营界面的通用窗口、分栏纸面、标题、操作按钮、卡片／列表／页签、数值与滑杆、设置选择、锁定与提示，以及 `previews/` 状态预览。已渲染页面的逐资源使用位置以 `records/composition-manifest.json` 为准；其余状态件作为正式公共资源库交付，不能据此声称每件已在Unity运行。
- 所有动态标题、资金、人口、日期、数量、操作文案独立排版；没有将本目录原属性／服务器／装备业务转入城市经营系统。九宫格与Pivot在本项目中仍为Unity导入建议，待下一阶段实测。
<!-- /project-association-directory: OpenSC2K_20261026_061035 -->

---

原记录位置：[designs/mail-ui-v1/README.md](F:/work/image/designs/mail-ui-v1/README.md)

<!-- project-association-directory: E:\work\image\OpenSC2K_20261026_061035 -->
### OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）（2026-10-26）

- 项目／任务：**OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）**。功能参考 GitHub：[OpenSC2K/OpenSC2K](https://github.com/OpenSC2K/OpenSC2K.git)；该地址只用于研究城市经营功能与流程。成果 GitHub：**待用户补充**，当前没有提交、推送或发布本次成果。
- 美术参考仓库：`F:\work\image`；本对话正式制作目录：`E:\work\image\OpenSC2K_20261026_061035`。功能参考代码独立克隆于该目录 `reference/OpenSC2K/`，不与美术成果远端混用。
- 核实日期：2026-10-26。本记录只确认真实图片／资源关联；本阶段是本地图片与UI美术，未开展Unity工程、Prefab、C#、场景组装、接口或运行联调。旧项目的Unity验收记录不等于本项目验证。
- 参考素材仓库相对路径：`designs/mail-ui-v1/01-mail-event.png`；关联类型：**风格参考**。已实际查看原图，并作为四张新图的实际图片输入：`assets/backgrounds/city-day.png`、`assets/backgrounds/terrain-day.png`、`assets/atlases/construction.png`、`assets/atlases/operations.png`。对应新图旁的 `.generation.json` 保留此参考路径与源SHA-256。
- 实际使用位置：本项目城市与地形界面背景、32枚经营／系统图标，以及基于这些资源合成的 `designs/` 多屏与 `previews/` 状态设计。承接玉绿、象牙米白纸绢、暖金云纹及圆润高清手绘层级。源整屏不作为新项目可点击背景直接复用；不带入原邮件／组队业务、人物示例或“五行奇谈”名称。
- 本项目逐图来源、控件映射和使用位置见 `records/project-associations.json`、`records/composition-manifest.json` 与 `assets/icons-manifest.json`。实际型号／质量未由工具披露的保持未确认。
<!-- /project-association-directory: OpenSC2K_20261026_061035 -->

---

原记录位置：[designs/team-ui-v2/README.md](F:/work/image/designs/team-ui-v2/README.md)

<!-- project-association-directory: E:\work\image\OpenSC2K_20261026_061035 -->
### OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）（2026-10-26）

- 项目／任务：**OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）**。功能参考 GitHub：[OpenSC2K/OpenSC2K](https://github.com/OpenSC2K/OpenSC2K.git)；该地址只用于研究城市经营功能与流程。成果 GitHub：**待用户补充**，当前没有提交、推送或发布本次成果。
- 美术参考仓库：`F:\work\image`；本对话正式制作目录：`E:\work\image\OpenSC2K_20261026_061035`。功能参考代码独立克隆于该目录 `reference/OpenSC2K/`，不与美术成果远端混用。
- 核实日期：2026-10-26。本记录只确认真实图片／资源关联；本阶段是本地图片与UI美术，未开展Unity工程、Prefab、C#、场景组装、接口或运行联调。旧项目的Unity验收记录不等于本项目验证。
- 参考素材仓库相对路径：`designs/team-ui-v2/team-ui-v2.png`；关联类型：**风格参考**。已实际查看原图，并作为四张新图的实际图片输入：`assets/backgrounds/city-day.png`、`assets/backgrounds/terrain-day.png`、`assets/atlases/construction.png`、`assets/atlases/operations.png`。对应新图旁的 `.generation.json` 保留此参考路径与源SHA-256。
- 实际使用位置：本项目城市与地形界面背景、32枚经营／系统图标，以及基于这些资源合成的 `designs/` 多屏与 `previews/` 状态设计。承接玉绿、象牙米白纸绢、暖金云纹及圆润高清手绘层级。源整屏不作为新项目可点击背景直接复用；不带入原邮件／组队业务、人物示例或“五行奇谈”名称。
- 本项目逐图来源、控件映射和使用位置见 `records/project-associations.json`、`records/composition-manifest.json` 与 `assets/icons-manifest.json`。实际型号／质量未由工具披露的保持未确认。
<!-- /project-association-directory: OpenSC2K_20261026_061035 -->

---

原记录位置：[qdao_ui_redesign_v5/components/README.md](F:/work/image/qdao_ui_redesign_v5/components/README.md)

<!-- project-association-directory: E:\work\image\OpenSC2K_20261026_061035 -->
### OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）（2026-10-26）

- 项目／任务：**OpenSC2K 道家Q版城市经营UI（云岫城记，暂定）**。功能参考 GitHub：[OpenSC2K/OpenSC2K](https://github.com/OpenSC2K/OpenSC2K.git)；该地址只用于研究城市经营功能与流程。成果 GitHub：**待用户补充**，当前没有提交、推送或发布本次成果。
- 美术参考仓库：`F:\work\image`；本对话正式制作目录：`E:\work\image\OpenSC2K_20261026_061035`。功能参考代码独立克隆于该目录 `reference/OpenSC2K/`，不与美术成果远端混用。
- 核实日期：2026-10-26。本记录只确认真实图片／资源关联；本阶段是本地图片与UI美术，未开展Unity工程、Prefab、C#、场景组装、接口或运行联调。旧项目的Unity验收记录不等于本项目验证。
- 关联类型：**直接复用**。以下25件现存PNG已核对Alpha／尺寸并按原字节复制；源路径以美术仓库根为基准，目标路径以本对话制作目录为基准。逐件哈希、原尺寸、Border L/B/R/T及历史来源文字见本项目 `assets/common-manifest.json` 与 `records/reuse-provenance.json`。

| 参考素材仓库相对路径 | 本项目实际资源路径 |
|---|---|
| `qdao_ui_redesign_v5/components/png/primary_button_normal.png` | `assets/common/button_large_normal.png` |
| `qdao_ui_redesign_v5/components/png/primary_button_selected.png` | `assets/common/button_large_selected.png` |
| `qdao_ui_redesign_v5/components/png/primary_button_disabled.png` | `assets/common/button_large_disabled.png` |
| `qdao_ui_redesign_v5/components/png/tab_normal.png` | `assets/common/tab_normal.png` |
| `qdao_ui_redesign_v5/components/png/tab_selected.png` | `assets/common/tab_selected.png` |
| `qdao_ui_redesign_v5/components/png/tab_disabled.png` | `assets/common/tab_disabled.png` |
| `qdao_ui_redesign_v5/components/png/list_row_normal.png` | `assets/common/list_row_normal.png` |
| `qdao_ui_redesign_v5/components/png/list_row_selected.png` | `assets/common/list_row_selected.png` |
| `qdao_ui_redesign_v5/components/png/list_row_disabled.png` | `assets/common/list_row_disabled.png` |
| `qdao_ui_redesign_v5/components/png/search_normal.png` | `assets/common/search_normal.png` |
| `qdao_ui_redesign_v5/components/png/search_selected.png` | `assets/common/search_selected.png` |
| `qdao_ui_redesign_v5/components/png/search_disabled.png` | `assets/common/search_disabled.png` |
| `qdao_ui_redesign_v5/components/png/status_dot_green.png` | `assets/common/status_good.png` |
| `qdao_ui_redesign_v5/components/png/status_dot_orange.png` | `assets/common/status_warning.png` |
| `qdao_ui_redesign_v5/components/png/status_dot_gray.png` | `assets/common/status_inactive.png` |
| `qdao_ui_redesign_v5/components/png/check.png` | `assets/common/check.png` |
| `qdao_ui_redesign_v5/components/png/lock.png` | `assets/common/lock.png` |
| `qdao_ui_redesign_v5/components/png/content_panel.png` | `assets/common/panel_content.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_taiji.png` | `assets/icons-reused/icon_taiji.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_pagoda.png` | `assets/icons-reused/icon_pagoda.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_mountain.png` | `assets/icons-reused/icon_mountain.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_water.png` | `assets/icons-reused/icon_water.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_compass.png` | `assets/icons-reused/icon_compass.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_flame.png` | `assets/icons-reused/icon_flame.png` |
| `qdao_ui_redesign_v5/components/png/round_badge_lotus.png` | `assets/icons-reused/icon_lotus.png` |

- 实际使用位置：本项目 `designs/` 城市经营界面的通用窗口、分栏纸面、标题、操作按钮、卡片／列表／页签、数值与滑杆、设置选择、锁定与提示，以及 `previews/` 状态预览。已渲染页面的逐资源使用位置以 `records/composition-manifest.json` 为准；其余状态件作为正式公共资源库交付，不能据此声称每件已在Unity运行。
- 所有动态标题、资金、人口、日期、数量、操作文案独立排版；没有将本目录原属性／服务器／装备业务转入城市经营系统。九宫格与Pivot在本项目中仍为Unity导入建议，待下一阶段实测。
<!-- /project-association-directory: OpenSC2K_20261026_061035 -->
