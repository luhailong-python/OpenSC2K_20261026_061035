# 云间城记 · 移动物、灾害、交通美术交付

本包完成原始 source renderer 的最小美术覆盖：62 个移动物/灾害源槽位，另有8个原生交通车道具装配48个交通覆盖。原生来源为22次内置 imagegen 返回；原图、调用参数、提示词、引用、SHA和被替换的失败候选均保留。宿主没有实际模型/quality元数据，两个字段保持null。

入口：`assets/world/motion/review.html`；总清单：`assets/world/motion/manifest.json`；有效源sprite索引：`assets/world/motion/sprite-index.json`。277条索引已应用原源最小视图限制。三档210张母件导出包含额外缩小预览，不能据此启用原源不支持的小/中视图。

| 家族 | 源覆盖 | 交付 |
|---|---:|---|
| 飞机/直升机/货船 | 5/5/5 | 静态几何视图；源八方向position/flip表完整保留 |
| 推土机 | 2 | 实际前/后两种斜视；配源水平翻转支持四方向 |
| 火车 | 5 | 平地、转向、真实独立原生陡上/下坡；18变体PNG及8种转轨映射 |
| 帆船 | 2+1 | 两方向船+原创水兽特殊状态 |
| 调遣/特殊救援 | 3+1 | 警/消/军旗标及原创救援机关，不冒称人物动作 |
| 机械怪物 | 12+2+1 | 12肢段、双头开/闭、可选身体；源位元选择及新素材关节注册 |
| 火/烟/爆炸/龙卷风 | 4/4/3/3 | 透明逐帧PNG、固定画布竖条带；火/烟100ms，爆炸/龙卷风按源状态选择 |
| 洪水/毒污/骚动 | 1/1/2 | 透明覆盖；骚动为原创无字牌旗标，100ms双相位 |
| 交通 | 48 | 大中各48，小26；8原生车辆母件，最终道路alpha/mesh路面支撑mask及真实3D路径 |

所有出图使用透明原生PNG。导出仅等格裁切、低alpha清理、统一缩放、整数平移及记录的水平翻转；没有代码绘制最终车、火、肢体或场景像素。火车两个单张坡姿先统一校准采样到原512px单元单位，再按同一家族比例缩小；单张来源和系数逐帧记录。

机械怪物替换素材的透明padding和socket位置与旧索引位图不同。旧`monster_pose_layers`偏移表保存在`source-contract.json`，旧表复现样例也保留；可用的替换美术使用`runtime/vehicle-monster/rig.json`内实际socket链。4组姿态及双头开合共8张合成图已检查连通和完整边界。它们是原生机械部件的数据合成，不是视频生成角色动作。

交通优先使用当前最终road-alpha；坡道按真实mesh的UV采样该alpha，高速/桥梁按真实可行驶三角面生成纯数据mask。实际成对顶点路径保留世界高度，并对被前方道路面遮住的路径样本进行深度筛除。车辆脚点有6px路面支撑净距；车顶不裁剪到地面mask。运行时逐物体深度遮挡仍需在引擎接入时验证。

验证：17家族深浅底逐帧100%PNG已实际查看；62源槽、48交通覆盖及机械socket已查看；210母件导出SHA、RGBA、非空及透明边界通过。Chrome实际加载78图，火/烟/骚动100ms相位推进、暂停像素稳定、恢复推进全部通过，0 JS错误。记录：`records/world-motion-native-export-qa.json`、`records/world-39-traffic-mask-qa.json`、`records/world-motion-browser-qa.json`。

本包的`artProductionAccepted=true`限上述美术源覆盖。Unity导入、真实模拟器移动/调遣/升空/深度遮挡尚未运行验证；不把此包的完成等同整款游戏已发布验证。地震沿用15fps、4秒视口偏移，升空复用建筑静帧+火4+烟4，不虚构60张或90张新画。可选HD扩展5/8fps与源100ms相位明确区分。

共享动画现直接交付于`shared-effects.json`和独立`shared-effects-runtime.js`，无需向未推送的reference克隆挖参数。数据含5个源文件SHA、完整地震pattern及61个偏移（60步后额外零复位）、参数化launch_offsets、7个EXHAUST_TILES、EXHAUST_FRAME_STEP=2、LAUNCH_SHAKE、600source-large-px/s²加速度及火/烟不同时间轴。`liftoff*30/10`决定起飞前帧数，其中前15帧静止，随后按SHAKE循环；飞行最多90帧，append之后若底部越过top可提前结束，不能固定称105帧。提供71帧、114帧两套独立源码期望sample，实际fe原生预览sample为45帧起飞前+25帧飞行=70位移，地面火烟继续至3秒。

`review.html`新增file://可直接离线运行的城市视口地震与fe建筑+火4/烟4发射预览。已实测自然地震复位、发射提前结束、两者暂停像素稳定及精确静帧复位；source数值独立对照和现有原生像素crop一致性记录于`world-motion-shared-effects-data-qa.json`，实际Chrome离线播放记录于`world-motion-shared-effects-browser-qa.json`。预览对已注册原生建筑的内缩石台做了明确的喷焰锚点适配；源码原公式和逻辑tile顺序同时完整保留，不扭曲/重画原生RGB。
