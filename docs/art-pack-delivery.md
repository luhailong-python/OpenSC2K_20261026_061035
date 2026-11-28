# 《云间城记》全量美术资源交付

游戏名为《云间城记》，玩法为城市经营与市政模拟，视觉延续道家Q版、青玉屋瓦、暖白石材与纸面UI。正式Logo、独立世界资源、完整UI状态、移动物、灾害和消息插画统一由[总包清单](../assets/art-pack-manifest.json)关联；最终制作门禁见[当前状态](all-art-current-status.md)，预览从[全量美术总览](../previews/art-pack.html)进入。

| 范围 | 采用入口 |
|---|---|
| Logo、透明主版与缩小版 | `assets/branding/yunjian-chengji/manifest.json` |
| 213默认整屏、408完整状态 | `records/composition-manifest.json`、`records/full-state-manifest.json`；当前检查以`records/ui-current-acceptance.json`为准 |
| 354逻辑槽／325规范外观 | `assets/world/manifest.json`的`sourceSlots`和逐件`deliveryManifest` |
| 151建筑、成长状态与自然物 | `assets/world/standing/manifest.json`；453个大中小输出 |
| 139地表网络、地形、地下 | `assets/world/infrastructure-final/manifest.json`；417输出，另2个源码标志变体6图 |
| 35桥隧高速、4匝道标志变体 | `assets/world/networks/final-33-35/manifest.json`；39项三档117输出 |
| 62移动／灾害源槽、交通8车母件 | `assets/world/motion/manifest.json`；210母件输出、277有效源码sprite索引 |
| 48交通覆盖、共享地震／发射数据 | motion清单中的`trafficManifest`与`sharedEffects`入口；小档交通26项 |
| 18独立原创场景、68新闻路由 | `assets/illustrations/news-picture-policy.json`及`records/ui-illustration-36-review.json` |

字母数字ID采用十六进制，例如`xbld-70`是0x70。地形64有效逻辑码共用35静态外观，`canonicalObjectSlot`保留这种关系；共享外观不会删除各逻辑码的坡角数据。三档通常是1、0.5、0.25等比关系；`sourceSpriteId`保留源码槽，FLIPPED变体复用槽并附标志。移动物的有效最小视图已过滤，不能用额外缩小预览开启源码未支持的视图。

固定相机为45°方位／30°俯视，大档名义单格512×256，源码一级高度投影192像素。各表示使用不同画布和脚点：standing通常为每边768×占地边长，Pivot(0.5,0.25)、PPU256；基础设施平面图可能512×256／Pivot(0.5,0.5)，真实网格渲染图通常768²／Pivot(0.5,0.25)；桥隧高速大图2048²、世界原点(1024,1408)，对应Unity Pivot(0.5,0.3125)。读取每件清单，不能把画布中心、内容中心和世界脚点混用。

完整建筑采用固定相机的原生手绘透明Sprite；精确坡面、管轨、桥隧采用真实mesh JSON／OBJ／MTL和原生采样纹理，并附真实渲染PNG。两者都按实际表示记录，没有把非等比扭曲PNG标作原生画或任意相机3D模型。装饰石台保留手绘透视，逻辑2:1占地由地形和脚点定义；树冠与楼体可遮住后方地格，根部与地面占地分别检查。

独立辅助美术由基础设施清单的`auxiliaryManifests`关联：九种分区地面、14种线框、17种供水状态68帧、已供水地面467、断电标记386/886/1386、独立水面遮罩和水纹／瀑布流动。供水与断电标识明确属于语义覆盖层。水电c6/c7采用两个真实轴和192像素落差，水纹由高向低流动。码头采用去水原生版本，让统一水面从码头和船之间透出。

移动物保留真实多视角、原生相位及源码允许的水平翻转；火／烟／骚动按100ms相位，飞机静态视角不会当作动作条带播放。机械怪物由独立原生部件和实际socket数据装配。地震交付60次偏移加零复位，发射交付参数化轨迹、喷焰／烟雾时序及样例，复用既有fe建筑与火烟原画；没有虚构60或90张新画。实际播放、暂停、复位与车辆支撑点检查有独立回执。

预览、联系图和QA截图不是运行资源；灰度交通mask是数据，不是缺少RGBA的美术图。请使用各清单的首选版本，历史失败或未采用候选仅作为来源证据保留。所有新原图使用内置图像工具，原始PNG、提示词、引用、时间及SHA保留；工具未披露的实际模型和质量为null，配置目标不冒充实际返回。

制作验收包含源槽映射、实际PNG／网格／素材来源、透明边、脚点、三档、连接高差、状态与动画数据、静态视觉和离线播放；UI检查逐件保留全尺寸或联系图尺度。Unity导入器、材质、遮挡／排序、碰撞、业务数据、实时模拟与设备性能属于下一阶段。本包完成不表示已经有可运行游戏。

成果仓库为[luhailong-python/OpenSC2K_20261026_061035](https://github.com/luhailong-python/OpenSC2K_20261026_061035)。用户已授权全量美术完成后提交并Push。功能参考克隆`reference/OpenSC2K/`、临时目录`.work/`和缓存不提交；F盘素材库只读。上游固定源码版本为`7b38850dc0520279f60023e7ad41fc461c118f0a`，没有复制原作商业媒体。

2026-11-28补充复查：从固定源码重新核对renderer、SCURK、有效缩放和辅助状态。最终供水142张大档输入补出284张中小档，含68全帧、68透明覆盖、467两层与四种混合隐藏层；原大图不变，三档源槽、脚点、PPU与时序见`records/water-states-three-scales-20261128.json`。世界清单的旧未制作字段、UI审阅状态、动态页内嵌状态与390宽溢出已修。

本轮人工位置入口：[复查总览](../previews/re-audit-20261128.html)；[21项代表性实际抽查](../previews/re-audit-20261128/visual-review.html)；[431张原生记录的实际参考图索引](../previews/native-reference-review-20261128.html)。索引保留未采用历史尝试；原生记录未改写，无历史参考SHA时不冒称已验证生成时字节。新增13张参考副本为原字节归档，12条后续更新的工作路径由既有不可变快照精确核实。

最新制作检查由`records/art-pack-reaudit-20261128.json`汇总，最终封口见`records/art-pack-finalization.json`，原11月12日回执保存在`records/history/art-pack-finalization-20261112.json`。本轮无新生图；用户最终视觉签收与整款发布仍待确认，F盘母库继续只读。
