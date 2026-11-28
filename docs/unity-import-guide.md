# Unity 图片资源导入建议（美术阶段）

本项目以 Windows/macOS 桌面横屏为合理默认，参考画布为 **1920×1080（16:9）**。其他分辨率、超宽屏与移动端需要后续 Unity 接入验证。源图片原生像素、导出画布与界面设计坐标分别记录；任何裁切、留白或缩放都不作为新增模型细节。

当前仅完成 PNG、布局与资源合同。本项目未创建 Unity 工程、Prefab、C# 或场景，没有 Unity 运行验收。以下均为建议。

## 目录和清单

- `assets/common/`：42件按字节复用的共用控件，以及主按钮按下/禁用两件颜色派生状态，共44件PNG。
- `assets/icons-reused/`：7 枚已确认道家风格徽标；与共用控件合计49件原字节复用素材。
- `assets/icons/`：32 枚本次生成图集拆出的经营/系统图标，每枚384×384透明PNG；源对象像素未放大。
- `assets/atlases/`：2件1254×1254 RGBA图标生成源图，同时作为配套图标总览设计保留；每张旁边 `.generation.json` 保存本次内置调用证据。它们不属于已清理的独立控件或Unity SpriteAtlas，不直接按4×4网格导入。
- `assets/backgrounds/`：本次生成的城市日景和地形日景，各1672×941 RGB。两张背景和两张源图集共4件本次生成源图，尺寸均为原生返回像素；1920×1080设计中的显示缩放没有增加原生细节。
- `assets/overlays/`：7件确定性绘制的语义覆盖层：施工有效/无效/悬停、范围圈、路线指示各256×128；模态遮罩和禁用叠色各4×4。逐件来源、Alpha与用途见 `assets/overlays-manifest.json`。
- `assets/fonts/`：未修改的 `NotoSansSC-VF.ttf`、`NotoSerifSC-VF.ttf` 和分别对应的 `Sans-OFL.txt`、`Serif-OFL.txt`；字体哈希、来源及内嵌许可记录见 `font-provenance.json`。
- `assets/common-manifest.json`：共用51件（49复用+2颜色衍生）逐件尺寸、真实Alpha、来源、Border、Pivot。
- `assets/icons-manifest.json`：32枚图标的源图集、源矩形、透明画布偏移与缩放；每件另有 `.provenance.json`。
- `records/reuse-provenance.json` 和 `records/reference-evidence/`：F盘来源与历史生成证据文字快照。

本次实际核验 `assets` 合计94件PNG，分为**92件供后续Unity导入的独立图片**和**2件来源/配套总览设计图集**。其中92件为2张背景、32枚拆分图标、49件原字节复用素材、2件主按钮颜色衍生态、7件语义覆盖层；“供导入”表示交付用途，不代表已在Unity导入验收。整屏设计和状态预览另存，不计入94件。

两款字体及两份OFL文本均已随包，字体文件哈希与 `font-provenance.json` 一致；字体不计入PNG数量。复用美术的来源和本项目关联见 `records/reuse-provenance.json`、`docs/image-reference-associations.md`。本说明不将美术来源追溯等同于新增或统一授予素材许可。

## 导入默认值

| 项目 | 建议值 |
|---|---|
| Texture Type | Sprite (2D and UI) |
| Sprite Mode | Single（独立PNG）|
| Mesh Type | Full Rect |
| Pixels Per Unit | 100（整套一致，UI尺寸由RectTransform决定）|
| Canvas Reference Pixels Per Unit | 100，与Sprite PPU对应；边框和Native Size效果待Unity验证 |
| Pivot | (0.5, 0.5)，除未来特定锚点合同另行约定 |
| Filter / Wrap | Bilinear / Clamp |
| Generate Mip Maps | 关闭 |
| sRGB | 彩色UI开启 |
| Alpha Source / Alpha Is Transparency | RGBA控件用Input Texture Alpha并开启透明边缘处理；RGB背景不创建伪Alpha |
| Compression | 美术验收时None；平台压缩待Unity目视验证 |
| Max Size | 不小于最长源边的下一档，避免Unity自动降采样 |
| Canvas Scaler | Scale With Screen Size；Reference Resolution 1920×1080；Match Width Or Height 0.5起测 |

384图标建议Max Size设512以容纳源图；这不要求将源图改为512像素。图标和装饰等比显示；本项目建议1080p工具图标显示64–96px，大卡片缩略图128–192px，具体可读性待接入验证。384画布保留一致定位，不等于384原生有效物体细节。

## 九宫格约定

Border顺序固定为 **Left, Bottom, Right, Top**，单位为当前PNG源像素。Unity Sprite Editor中填写同名边距。设有非零Border的窗口/按钮可用 `Image.Type=Sliced`；圆徽标、关闭符号、滑块、勾锁和图标用Simple并保持宽高比。标题牌及竖分隔虽然含装饰，按整体等比缩放；不得把太极、流苏或文字拉宽。

切片参数来自本项目采用的素材合同，属于待接入验证值。九宫格四角保持形状、边缘沿各自方向延伸、中心双轴延伸的依据见 [Unity 9-slicing](https://docs.unity3d.com/Manual/sprite/9-slice/9-slicing.html)；该官方说明不代表本表51件控件已在Unity验证。

源清单的部分控件只允许横向拉伸，`resizeAxes=horizontal` 时保持原高度或整套先等比缩小；不能独立压扁四角。`panel_main`和`panel_content`可双轴九宫格。最小目标尺寸应大于左右Border之和与上下Border之和，并为文本保留内容空间。

| 资源ID | PNG画布 | Border L/B/R/T | 用途/拉伸 |
|---|---|---|---|
| `panel_main` | 1546×743 | 97/74/97/99 | 主窗口与通用弹窗；both |
| `paper_tile` | 375×57 | 11/11/11/11 | 正文纸绢纹理；both |
| `title_plate` | 655×110 | 0/0/0/0 | 无字玉绿标题；仅等比；uniform |
| `button_primary` | 376×97 | 66/30/66/30 | 主要确认操作；both |
| `button_secondary` | 271×82 | 30/27/30/27 | 返回、取消、次要操作；both |
| `button_wide` | 389×79 | 30/24/30/24 | 宽次要操作；both |
| `dropdown_arrow` | 36×27 | 0/0/0/0 | 下拉指示；uniform |
| `section_header` | 422×57 | 42/20/42/20 | 分节标题牌；both |
| `close_button` | 81×80 | 0/0/0/0 | 关闭符号；uniform |
| `close_tassel` | 30×81 | 0/0/0/0 | 窗口短流苏装饰；uniform |
| `step_minus` | 66×65 | 0/0/0/0 | 数量、税率和设置减少；uniform |
| `step_plus` | 66×65 | 0/0/0/0 | 数量、税率和设置增加；uniform |
| `step_plate` | 66×65 | 15/15/15/15 | 数值步进底板；both |
| `slider_track` | 324×23 | 7/7/7/7 | 预算、声音、地形滑杆轨道；both |
| `slider_fill` | 60×23 | 7/7/7/7 | 滑杆填充；both |
| `slider_thumb` | 51×51 | 0/0/0/0 | 滑杆滑块；uniform |
| `notice_icon` | 47×47 | 0/0/0/0 | 警告与说明图标；uniform |
| `field_value` | 273×62 | 12/12/12/12 | 无字数值框和输入框；both |
| `divider_vertical` | 34×661 | 0/0/0/0 | 细金竖向分隔；uniform |
| `list_card_normal` | 419×135 | 21/21/21/21 | 城镇、存档、模组等列表卡片普通态；both |
| `list_card_selected` | 419×135 | 21/21/21/21 | 列表卡片选中态；both |
| `portrait_frame` | 134×115 | 11/11/11/11 | 顾问小像或建筑缩略图边框；both |
| `button_large_normal` | 460×112 | 82/34/82/30 | 大型主要按钮三态；horizontal |
| `button_large_selected` | 460×112 | 82/34/82/30 | 大型主要按钮三态；horizontal |
| `button_large_disabled` | 460×112 | 82/34/82/30 | 大型主要按钮三态；horizontal |
| `tab_normal` | 360×114 | 82/34/82/30 | 横向页签三态；horizontal |
| `tab_selected` | 360×114 | 82/34/82/30 | 横向页签三态；horizontal |
| `tab_disabled` | 360×114 | 82/34/82/30 | 横向页签三态；horizontal |
| `list_row_normal` | 360×96 | 82/31/82/27 | 列表行三态；horizontal |
| `list_row_selected` | 360×96 | 82/31/82/27 | 列表行三态；horizontal |
| `list_row_disabled` | 360×96 | 82/31/82/27 | 列表行三态；horizontal |
| `search_normal` | 420×84 | 70/29/64/26 | 搜索框三态；horizontal |
| `search_selected` | 420×84 | 70/29/64/26 | 搜索框三态；horizontal |
| `search_disabled` | 420×84 | 70/29/64/26 | 搜索框三态；horizontal |
| `status_good` | 32×32 | 0/0/0/0 | 状态指示点；uniform |
| `status_warning` | 32×32 | 0/0/0/0 | 状态指示点；uniform |
| `status_inactive` | 32×32 | 0/0/0/0 | 状态指示点；uniform |
| `check` | 48×48 | 0/0/0/0 | check；uniform |
| `lock` | 48×48 | 0/0/0/0 | lock；uniform |
| `panel_content` | 1080×620 | 145/122/145/108 | 内容分区面板；both |
| `checkbox_off` | 98×98 | 0/0/0/0 | 设置复选框两态，固定符号；uniform |
| `checkbox_on` | 98×98 | 0/0/0/0 | 设置复选框两态，固定符号；uniform |
| `icon_taiji` | 120×120 | 0/0/0/0 | 主菜单/城市总览；uniform |
| `icon_pagoda` | 120×120 | 0/0/0/0 | 城市/建筑分类；uniform |
| `icon_mountain` | 120×120 | 0/0/0/0 | 地形/地势；uniform |
| `icon_water` | 120×120 | 0/0/0/0 | 供水/水系；uniform |
| `icon_compass` | 120×120 | 0/0/0/0 | 地图/查询；uniform |
| `icon_flame` | 120×120 | 0/0/0/0 | 消防/灾害；uniform |
| `icon_lotus` | 120×120 | 0/0/0/0 | 环境/公园；uniform |
| `button_primary_pressed` | 376×97 | 66/30/66/30 | 主要按钮按下态；both |
| `button_primary_disabled` | 376×97 | 66/30/66/30 | 主要按钮禁用态；both |

## 控件状态与文字层

- `button_primary`、`button_primary_pressed`、`button_primary_disabled`均376×97，Pivot相同，Alpha逐像素相同。按下态是原RGB×0.80；禁用态是26%原RGB+74%Rec.709灰度。它们属于确定性颜色衍生，没有新模型生成或增加细节。
- `button_large_normal/selected/disabled`均460×112，`tab_normal/selected/disabled`均360×114，`list_row_normal/selected/disabled`均360×96，`search_normal/selected/disabled`均420×84。不同家族不能混用不同尺寸作为同一控件的状态。
- `checkbox_on/off`均98×98；`list_card_normal/selected`均419×135。所有状态以同一RectTransform和Pivot替换。
- disabled/locked必须配合可读原因文案；锁/勾为固定符号，不能仅依赖降低亮度传达业务状态。
- 名称、城市人口、资金、日期、税率、数量、目标、建筑费用等均使用独立文字。底图没有本项目动态文案。本包已带Noto Sans SC、Noto Serif SC两款未修改的可变字体和对应OFL许可；预览使用Sans字重450和Serif字重650。后续从这些字体建立TMP Font Asset，并保留许可文件；可变字体导入支持、字重一致性、CJK动态字库/回退及缺字需在目标Unity版本验证。
- UI预览中文字位置、字号、对齐与颜色由布局/文案清单另行提供；字号随Canvas统一适配，禁止把整屏图作为可点击的单张资源。

## 本次32枚图标切片

两张图集实际为1254×1254 RGBA。图标不严格局限于4×4等分格，部分物件跨格。使用真实Alpha连通域定位16个主体及各自水滴/碎石等辅件，按照距主体的归属分组，保留源Alpha边缘；与前景Alpha>30支持相距超过4px的低Alpha远端噪点被清理。未使用色键或生成假的透明棋盘格。

每件按对象实际包围盒提取，居中放入384×384透明画布。32件全部scale=1，无放大/缩小；画布最外圈均为Alpha0。固定384画布允许Unity同位置切换图标。具体裁切坐标以 `icons-manifest.json` 为准，不使用等分网格坐标重裁。

## 覆盖层与背景

施工菱形、范围圈、路线指示只表达工具语义，不是地形或手绘建筑。按Simple Sprite和原比例使用，Border均为0、Pivot为(0.5,0.5)；其在城市格点上的缩放、投影与定位由下一阶段验证。4×4的`modal_dim`与`disabled_tint`为均匀RGBA色块，可按RectTransform拉伸覆盖目标区域，不需要九宫格。遮罩是否拦截输入属于后续交互实现。

背景用等比填充或带裁切的RawImage/Image呈现；1672×941源图在1920×1080显示属于缩放。不得把其作为可无缝拼接的地形图块或已满足原生1920像素细节的证据。2件源图集用于来源核对和配套图标总览设计，正式UI引用已拆分的32枚图标；后续若需Unity SpriteAtlas，应由独立控件重新打包并验证padding及透明边缘。

## 官方依据与本项目采用值

于2026-10-26实际读取以下官方页面。通用Manual链接当日展示Unity 6.6，Canvas Scaler页面为uGUI 2.0；本项目尚未选定或测试Unity版本。

- [Sprite (2D and UI) Import Settings](https://docs.unity3d.com/Manual/texture-type-sprite.html)：用于核对Single/Multiple、Full Rect、Pivot、Alpha Source及Alpha Is Transparency等属性含义。本包采用独立PNG的Single与Full Rect，透明边缘处理仍需在目标平台目测。
- [Canvas Scaler（uGUI 2.0）](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-CanvasScaler.html)：Reference Resolution对应设计分辨率，Match Width Or Height决定宽高匹配。本项目选1920×1080和Match=0.5作为起测值，并非官方要求的固定数值。
- [9-slicing](https://docs.unity3d.com/Manual/sprite/9-slice/9-slicing.html)：用于核对九宫格各区域的伸缩方式；具体Border、最小尺寸和装饰安全区由本包素材确定。

PPU=100、Bilinear、Clamp、关闭Mipmaps及验收时不压缩为本项目建议；官方属性说明不构成这些具体设置已通过本项目Unity测试的证明。

## 已完成与待接入验证

本地已逐个解码、核对尺寸/哈希/Alpha，检查九宫格边距合法性，实际查看两组联系表和两张原生图集，确认32枚对象无邻格主体串入、没有被格线裁断、透明画布边界无像素贴边。来源记录与当前文件哈希绑定。

后续Unity仍需验证：1920×1080及目标设备布局、九宫格不同目标尺寸效果、压缩透明边缘、字体与长中文、图集打包padding/挤边、实际锚点与交互区域、所有状态和操作反馈、业务数据及无障碍可读性。原F盘其他项目的Unity历史通过记录不能视为本项目验收。
