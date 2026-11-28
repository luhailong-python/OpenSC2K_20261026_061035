# 美术参考只读核查

核实日期：2026-10-26。本文件记录最初的 F:\work\image 只读资料核查，当时未修改参考文件或生成图片；未从旧 Git、快照或已删除目录恢复素材。后续生产、复用和关联迁移见文末及本项目独立记录。没有执行Git提交或推送。功能参考是 OpenSC2K；本文件中的五行奇谈业务、姓名、数值和地名不作为新项目功能要求。

## 已读取的关键资料

- `AGENTS.md`、`README.md`（含“给接手的 Codex”）。
- `docs/QDAO_ART_DIRECTION.md`、`docs/WUXING_QITAN_HANDOFF.md`；`docs/AI_DESIGN_TOOLS_SETUP.md` 的移机和入口说明。
- `designs/README.md`、`qdao_ui_style_recut_v10/README.md`。
- `designs/mail-ui-v1/README.md`、`UI_SPEC.md`、`unity-slices/README.md` 与 `unity-slices/manifest.json`。
- `designs/team-ui-v2/README.md`、`unity-slices/README.md` 与 `unity-slices/manifest.json`。
- `designs/attribute-panels/v2-painted/unity-slices/README.md` 与 `manifest.json`。
- `designs/gameplay-ui/README.md`、`designs/scene-select-ui-v1/README.md`、`designs/ui-completion-20261021/README.md`。
- `designs/world-map-original-20260925/README.md`、`designs/world-map-scene-select-20260924/README.md`。

## 实际查看的图像

|路径（相对 F:\work\image）|实测尺寸/格式|核查用途|
|---|---|---|
|`designs/mail-ui-v1/01-mail-event.png`|1931×814 PNG RGB|用户指定首要风格，圆润玉绿金边、米白纸面、主次按钮、清楚信息层级|
|`designs/team-ui-v2/team-ui-v2.png`|1931×814 PNG RGB|用户指定首要风格，双栏、大留白、分区标题、列表、头像和状态|
|`designs/attribute-panels/v2-painted/unity-slices/sprite-overview.png`|1600×1738 PNG|31 件当前共用皮肤全貌|
|同目录 `png/window_frame.png`|1546×743 RGBA|干净无字主框，已单独实看|
|同目录 `png/title_plate.png`|655×110 RGBA|干净无字标题，已单独实看|
|`designs/team-ui-v2/unity-slices/contact-sheet.png`|1100×860 PNG|14 件控件现图核查|
|`designs/world-map-original-20260925/world-map-original.png`|1931×814 PNG RGB|山水、圆润建筑、地域图标及地图标签层级；只参考画法，不继承世界观地名|

指定邮件图和组队图均存在，能成功解码，绝非 Git LFS 指针。哈希及 45 件控件实测见 `art-reference-controls-audit.json`。每项含真实路径、画布、RGBA/Alpha 极值、清单 Border、SHA-256、是否匹配源 manifest，以及原加工说明。45 件的 SHA-256 均与当前源清单一致；`paper_tile` 是有意不透明纸纹，其余 44 件 Alpha 极值为 0–255。

## 建议直接复用的共用控件

以下第一组目录为 `F:\work\image\designs\attribute-panels\v2-painted\unity-slices\png\`。尺寸是现存导出画布，不能冒称新生成或新增原生细节。九宫格顺序为 Left、Bottom、Right、Top，单位像素。

|文件|尺寸|Border|建议位置|
|---|---|---|---|
|`window_frame.png`|1546×743|97,74,97,99|常规大窗、设置、帮助、读档、建筑目录|
|`title_plate.png`|655×110|0,0,0,0|固定比例无字窗标题，按比例缩放|
|`button_primary.png`|376×97|66,30,66,30|确认、开始、应用、建造|
|`button_secondary.png`|271×82|30,27,30,27|返回、取消|
|`button_scheme.png`|389×79|30,24,30,24|较宽次操作|
|`tab_horizontal.png`|279×71|27,24,27,24|横向页签或状态底板|
|`section_header.png`|422×57|42,20,42,20|分类小标题|
|`stat_field.png`|273×62|12,12,12,12|城市名、金额、输入/数值栏|
|`step_plate.png`|66×65|15,15,15,15|小方形按钮底板|
|`step_minus.png`、`step_plus.png`|66×65|0,0,0,0|固定减加图标，保持比例|
|`slider_track.png`|324×23|7,7,7,7|音量、透明度、模拟速度等滑杆轨道|
|`slider_fill.png`|60×23|7,7,7,7|滑杆填充|
|`slider_thumb.png`|51×51|0,0,0,0|滑杆把手|
|`close_button.png`|81×80|0,0,0,0|窗关闭|
|`notice_icon.png`|47×47|0,0,0,0|提示、异常/条件说明|
|`dropdown_arrow.png`|36×27|0,0,0,0|下拉箭头|
|`pet_card_normal.png`、`pet_card_selected.png`|419×135|21,21,21,21|无字普通/选中卡，可改名为通用卡使用|
|`paper_tile.png`|375×57|11,11,11,11|不透明纸面填充；不是遮罩或空心框|

第二组可选目录为 `F:\work\image\designs\team-ui-v2\unity-slices\png\`。

|文件|尺寸|Border|说明|
|---|---|---|---|
|`member_row.png`|851×97|24,19,24,19|无字纸面列表行|
|`application_card.png`|631×198|27,24,27,24|无字详情卡|
|`section_plate.png`|433×72|76,16,72,21|小型玉绿分区牌；实图中有横向清字纹理，需按最终用途视觉评审|
|`portrait_frame.png`|91×91|0,0,0,0|透明圆环|
|`empty_slot.png`|91×91|0,0,0,0|带固定加号的圆控件|
|`close.png`|82×82|0,0,0,0|玉绿圆形固定叉号|

不优先复用组队 `main_frame.png`、`title_plate.png`、`button_primary.png`：在实际联系表中可见清字/九段重建的矩形色块与水平接痕；前述属性组的干净主框、标题和按钮更适合本套交付。组队原清单通过哈希与 Alpha 并不能代替本次视觉验收。

## 缺失和陈旧信息

1. `qdao_ui_redesign_v5/UI_SPEC.md` 缺失。以 `rg --files -g '*UI_SPEC*'` 检查当前仓库，仅找到邮件和社交两份 UI_SPEC，未找到该第 2 节的现存副本。未从 Git 历史补回。本任务依据当前用户明确风格合同、根 AGENTS 及两张指定成图继续。
2. `designs/README.md` 声称指定邮件 PNG 缺失，并指向旧 D 盘路径；与当前像素文件不符。不得采用该陈旧缺失判断或把旧 JPG 视为同一文件。
3. `designs/world-map-scene-select-20260924/README.md` 已明确被原创山海舆图取代；其中两张 map PNG 当前也不在目录，只有来源文字记录。无需恢复。
4. `qdao_ui_style_recut_v10` 的原画/暂存路径属于历史生产链；README 已警示素材清理。应直接读取当前正式切片，不执行旧全量发布或恢复脚本。
5. 未在 `designs` 当前文件名/资料入口中核实与 OpenSC2K 对应的预算、经营、施工目录整屏，亦未核实独立设置/暂停/通用确认整屏；需本任务重新排版制作，不能把 MMO 属性/任务界面冒充同功能已确认稿。
6. 当前源 Unity 报告仅证明旧五行奇谈指定哈希的接入；本任务尚未在 Unity 实测，导入配置只能沿用为建议。

## 引用与后续记录

新项目可按字节复制以上已核实正式资源，另建本项目来源清单并记录实际使用位置。复制不算 AI 编辑，不得按当前配置回填旧模型版本。本项目 5 段关联现已迁回 [本项目美术来源关联](image-reference-associations.md)，记录本项目目录、OpenSC2K 功能参考地址、风格/直接复用类型、实际位置与成果远端待提供；F 盘对应 README 中的新增段已移除，后续关联继续在本项目维护。
