# 云间城记 · 整款游戏美术制作范围

- 正式游戏名：云间城记。[透明主 Logo](../assets/branding/yunjian-chengji/logo-primary.png)、[品牌接入约定](brand-identity.md)及[当前品牌数据](brand-identity.json)随包交付。旧暂名“云岫城记（暂定）”在历史报告中保留；示例城市名不是品牌，不改写。
- 功能参考：https://github.com/OpenSC2K/OpenSC2K.git；克隆于 reference/OpenSC2K，已核实提交 `7b38850dc0520279f60023e7ad41fc461c118f0a`。
- 美术参考：F:/work/image，指定 designs/mail-ui-v1/01-mail-event.png 和 designs/team-ui-v2/team-ui-v2.png。
- 成果根目录：E:/work/image/OpenSC2K_20261026_061035。
- 成果 GitHub：[luhailong-python/OpenSC2K_20261026_061035](https://github.com/luhailong-python/OpenSC2K_20261026_061035)。E盘已有独立Git；用户已授权整款美术完成并验收后提交、Push。本轮尚未执行提交和推送，不操作F盘共享Git或功能参考仓库。
- 当前阶段：按用户2026-10-28要求，持续完成整款游戏全部美术，包括静态 UI 整屏、状态及流程图片、独立 PNG、世界建筑成长/设施、地形岸坡、路网桥隧、地下网、交通与灾害动画、消息插图及其切片/脚点/来源/验收记录。Unity 工程与运行验收留待下一阶段。
- 2026-11-12全量美术制作验收已通过，当前覆盖以[动态状态](all-art-current-status.md)和[交付说明](art-pack-delivery.md)为准。354有效世界逻辑槽／325规范外观、动态／灾害／交通及辅助状态均已齐套；独立复验8382项、0未解阻塞。下方迁移断点和早期模型核查保留历史语境。
- 平台假设：桌面端鼠标键盘；参考布局 1920×1080，主界面安全边距24px，宽屏适配待Unity验证。生成图片保留实际原生像素，预览合成或缩放不冒称模型原生尺寸。
- 完整功能范围由 docs/ui-feature-inventory.json 和 docs/source-audit.md 核实后维护。城市经营适用；未见依据的角色/背包/战斗/抽卡/登录/多人社交不机械加入。
- 2026-10-26最新工作区规则：F盘美术参考仓库只读。关联、来源、脚本、图片和验收记录仅保存在本项目；迁回的关联见 `docs/image-reference-associations.md`。历史操作日志保留，不重复迁移或写回，不触碰共享Git状态。

## 2026-10-28 迁移后真实生产断点

沿用本目录续作，不建立第二套工程。原低阶四民居已找到原生RGBA输出，必须先恢复和核验，不重复调用。中等四民居已逐栋使用内置入口新生成并导出；新增输出各有实际原生尺寸和记录，裁切、注册画布与导入缩小分别记录。可见地垫的投影不等于所有世界邻接通过；后缘被建筑遮挡，严格2:1与共用地面衔接仍需审阅。

世界逻辑与最小变体依据见 `world-production-catalog.md` 和 `../records/world-catalog-audit.json`：XTER64有效码对应35静态外观槽，XBLD256码含空、自然物、网络、成长与设施，XUND35个非空非unused码；这些是源码映射而非成品数。动画、交通遮罩与灾害动作仍应独立验收。

现有213整屏/408状态保持；旧67项minor已按当前SHA逐件复核关闭，其中46项返修、21项旧修新核，本范围实际未解0。详见 ui-minor-finalization.md；不能直接引用旧67条作为当前缺陷数。最终用户验收与Unity运行验证仍未完成。

## 资料缺项

F:/work/image/qdao_ui_redesign_v5/UI_SPEC.md 当前不存在。未从旧Git或已删除目录恢复。依据本次用户完整风格要求、两张已确认原图和现存专项规范继续制作。designs/README.md 关于邮件PNG缺失的描述已过时，指定PNG当前实际存在。

## 图像设置核查

2026-10-26首批实际读取官方GPT Image2.5 Sunburst模型页与指南，配置目标当时为2.5/max。2026-11-12补图已按当次只读配置快照使用2.6/max目标并核对[对应官方模型页](https://developers.openai.com/api/docs/models/gpt-image-2.6-sunburst)；旧图不回填新配置。内置image_gen无model/quality参数，实际参数与未披露的实际返回均为null，官方页面不证明本次实际锁定型号或质量。

- https://developers.openai.com/api/docs/models/gpt-image-2.5-sunburst
- https://developers.openai.com/api/docs/guides/image-generation
- https://developers.openai.com/api/docs/guides/image-prompting
