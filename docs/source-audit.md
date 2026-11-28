# OpenSC2K 功能源码核查

核查日期：2026-10-26（America/New_York）。功能参考：<https://github.com/OpenSC2K/OpenSC2K.git>。实际克隆提交：`7b38850dc0520279f60023e7ad41fc461c118f0a`。本地位置：`E:\work\image\OpenSC2K_20261026_061035\reference\OpenSC2K`。未修改、提交或推送此参考仓库。

## 结论与证据边界

这是单人等距城市营造与市政模拟，已有较完整的市政、交通、供电供水、分区生长、财政、灾害、剧本、报纸和 SCURK 美术工具。不能把它当作只有 README 的早期原型；也不能加入没有参考依据的 MMORPG 账号/角色/背包/战斗/组队/聊天等系统。游戏正式名称未指定，本项目使用“云岫城记（暂定）”作为设计占位；这一名称是本任务建议，不是原仓库内容。

本次静态核查读取根 AGENTS.md、AI-POLICY.md、README.md、原作资源格式/HD图集/灾害/调试文档，以及 UI .gd/.tscn、application 调用逻辑、native Rust 工具目录。AGENTS.md 要求保持模拟与展示分离、保存未知字节、不覆写原作文件；本阶段只读研究，参考仓库自己的“常提交”要求被用户本次禁止提交所覆盖。仓库仅发现根 AGENTS.md；E:、E:/work、E:/work/image 未发现上级 AGENTS.md。

实际查看了仓库主菜单、SCURK、Debug 三张截图（image1/5/9）。截图中的像素风仅作为功能/布局资料，最终画法按 F 盘道家 Q 版邮件/组队参考。截图为真实 WebP 文件，不是 LFS 指针。`.gitattributes` 没有 LFS filter，`git lfs ls-files` 为空，扫描 20 个图片文件未发现 LFS 指针。

没有运行本地 Godot 或原生 Rust 构建，没有导入用户的原作文件。本报告的 `source_verified_not_runtime_verified` 表示“源码/场景/调用链已核对”，不表示本机功能测试或 Unity 接入已通过。

## 主要流程

1. 启动 → 检查有效资源包 → 缺资源时导入；图形包未就绪会禁用城市与 SCURK 按钮。
2. 继续/打开城市，或新城市资料与地形生成 → 地形编辑 → 完成 → 城市 HUD。
3. 城市经营循环：分区 → 路网/供电/供水连接 → 建筑成长 → 财政拨款/税率 → 人口健康教育与产业需求 → 图表/地图诊断 → 调整；时间可暂停及变速。
4. 建筑/路网落地先检查资金、占地、地形、解锁与居民反对；道路跨水弹出桥型选择，邻城连接与隧道有费用确认。
5. 灾害 → 警报与地图定位 → 警/消/军派遣 → 结束通知与报纸。灾害功能不是角色技能战斗。
6. 剧本 → 简介/开始 → 目标当前值与期限 → 胜利可继续城市；期限失败/破产进入结束反馈。
7. 保存/另存与自动存档；离开有保存/不保存/取消；SC2升级SC2X提示不可回原作兼容并另存副本。
8. SCURK 独立工具：浏览/绘画/图层与色板/历史/元数据 → 导入导出与项目恢复 → Pick & Copy差异 → 环境预览 → Place & Print → PDF打印。

## 已有功能与补充假设

下表都是当前代码已具备的界面或工具，不以“该类型常见”冒充存在。开发工具在 JSON 中单独标记 `existing_developer_tool`。通用悬停/按下/禁用/选中等视觉状态是本美术交付所需，不代表每项都在原代码里使用独立图片；空/条件不足/错误以实际功能合理呈现，具体未发生的样例值需标注演示。

| ID | 系统/界面 | 适用状态/内容 | 源码证据 |
|---|---|---|---|
| SRC-001 | 启动 · 主菜单与继续城市 | 有上次城市、无上次城市、原作资源未就绪导致禁用、返回主菜单 | `game/src/ui/startup/main_menu_control.gd:15` |
| SRC-002 | 启动 · 资源导入入口与选择 | 选择文件夹/文件、四类资源勾选、无源路径/未选分类禁用 | `game/src/ui/settings/sc2_asset_import_dialog.gd:111` |
| SRC-003 | 启动 · 资源导入进度与结果 | 忙碌禁止重复操作、完成、部分缺失、失败、激活提示 | `game/src/ui/settings/sc2_asset_import_dialog.gd:73` |
| SRC-004 | 启动 · 新城市资料 | 城市名、随机名称、市长名、三档难度、1900/1950/2000/2050起始年、16至4096地图边长、SC2兼容选项 | `game/src/ui/startup/new_city_terrain_dialog.tscn:56` |
| SRC-005 | 启动 · 地形生成配置 | 山丘/水域/树林滑条、海洋/河流、特色地形条件冲突、设置已变更需重新生成、生成中、预览完成 | `game/src/ui/startup/new_city_terrain_dialog.gd:346` |
| SRC-006 | 启动 · 地形编辑工作区 | 整地/抬升/降低/拉伸、海平面升降、河流/树林、再生成、完成开始城市 | `game/src/ui/shell/city_toolbar.gd:25` |
| SRC-007 | 存档 · 打开城市与剧本文件 | 文件列表、过滤SC2/SC2X、读取中、损坏/不兼容文件错误、取消返回 | `game/src/ui/shared/file_dialog_factory.gd:5` |
| SRC-008 | 存档 · 保存与另存 | 保存、另存路径、覆盖确认、写入失败、自动保存目录 | `game/src/application/city_files.gd:194` |
| SRC-009 | 存档 · 离开前保存变更 | 保存、不保存、取消 | `game/src/ui/shared/save_changes_dialog.gd:5` |
| SRC-010 | 存档 · 城市重命名 | 输入、确认、取消、名称校验 | `game/src/ui/shell/city_rename_dialog.gd:7` |
| SRC-011 | 存档 · 升级SC2X | 可升级SC2、已SC2X隐藏入口、不可逆转换说明、另存副本、转换失败 | `game/src/application/city_files.gd:135` |
| SRC-012 | 存档 · 导出城市PNG | 文件位置、detail档位、导出进度、完成、失败 | `game/src/ui/shell/city_png_export_dialog.gd:1` |
| SRC-013 | 资源 · 载入与还原Tile Set | 载入自定义图集、恢复原作图集、载入失败 | `game/src/ui/shell/city_menu_bar.gd:118` |
| SRC-014 | 剧本 · 剧本选择与说明 | 选择剧本、说明与插图、开始剧本、缺少数据包 | `game/src/ui/startup/scenario_intro_dialog.gd:33` |
| SRC-015 | 剧本 · 目标进度 | 目标、要求、当前值、达成、未达成、剩余期限 | `game/src/ui/startup/scenario_intro_dialog.gd:48` |
| SRC-016 | 城市工作区 · 主HUD | 城市名、人口、日期、资金、天气、RCI需求、速度、缩放、方向、工具提示 | `game/src/ui/shell/city_menu_bar.gd:231` |
| SRC-017 | 城市工作区 · 模拟速度与暂停 | 暂停、Turtle、Llama、Cheetah、African Swallow、模态窗口阻止模拟 | `game/src/ui/shell/city_menu_bar.gd:122` |
| SRC-018 | 城市工作区 · 旋转缩放与居中 | 顺/逆时针旋转、放大、缩小、居中、缩放边界 | `game/src/ui/shell/city_toolbar.gd:198` |
| SRC-019 | 城市工作区 · 工具组与子工具 | 18组、77工具项、选中、长按展开、条件不可用 | `game/src/tools/shared/tool_catalog.gd:69` |
| SRC-020 | 城市工作区 · 设施建造预览 | 可建造、资金不足、占地超界、需清除结构、地形不符、技术/奖励未解锁、居民反对 | `game/src/application/current_tool.gd:359` |
| SRC-021 | 城市工作区 · 分区与拆除 | 轻/密住宅、轻/密商业、轻/密工业、拆除、去分区、费用反馈 | `game/src/tools/shared/city_tool_ids.gd:61` |
| SRC-022 | 城市工作区 · 电厂选择与详情 | 九类电厂、成本、输出MW、供给格数、污染、寿命、发明前不可用、禁核条例 | `native/core/sim/src/sim/tools/catalog.rs:214` |
| SRC-023 | 城市工作区 · 生态城选择 | 四类Arcology、成本、奖励/年代条件、选择后落地 | `native/core/sim/src/sim/tools/catalog.rs:110` |
| SRC-024 | 城市工作区 · 桥型选择 | 道路/铁路/供电/高速桥、跨度、总价、单价、选择、取消、Place&Print免费 | `game/src/ui/tools/bridge_selection_dialog.gd:39` |
| SRC-025 | 城市工作区 · 邻城道路与高速连接确认 | 费用1000/1500、建造连接、保留路线、取消 | `game/src/ui/shell/city_dialog_registry.gd:119` |
| SRC-026 | 城市工作区 · 隧道确认 | 可施工、费用、确认、取消、资金不足、地形错误 | `game/src/ui/shell/city_dialog_registry.gd:131` |
| SRC-027 | 城市工作区 · 救灾派遣 | 警察、消防、军队、撤回、无可用单位 | `game/src/tools/shared/city_tool_ids.gd:22` |
| SRC-028 | 城市工作区 · 建筑/格子查询 | 概览、容量/状态、名称、技术字段、移动对象详情、重命名、上下文动作 | `game/src/ui/tools/city_query_dialog.tscn:57` |
| SRC-029 | 城市工作区 · 标牌编辑 | 添加、更改、删除、取消、文本输入 | `game/src/ui/tools/city_sign_dialog.gd:1` |
| SRC-030 | 城市工作区 · 球场队名 | 队名输入、确认、取消 | `game/src/ui/tools/stadium_team_dialog.gd:1` |
| SRC-031 | 视图 · 城市/地下视图与图层 | 城市、地下、深色地下、建筑/路网/水/树/标牌/车辆显隐、管道/干管/地铁/隧道 | `game/src/ui/shell/city_menu_bar.gd:39` |
| SRC-032 | 视图 · 等距数据图层 | 人口密度、增长、交通、污染、犯罪、警力、消防、地价、供水、供电、高度、分区层 | `game/src/view/city_data_view.gd:10` |
| SRC-033 | 视图 · 城市地图窗口 | 九页签、18子模式、点击重定位、等距视图联动、无数据 | `game/src/view/city_map_window_control.gd:12` |
| SRC-034 | 财政 · 预算总览 | 税率、服务拨款、今年累计、年末预测、当前资金、赤字、应用 | `game/src/ui/city_windows/budget_dialog.gd:109` |
| SRC-035 | 财政 · 年度预算结算 | 审阅上年、结算后资金、自动预算开关、确认继续 | `game/src/ui/city_windows/budget_dialog.gd:202` |
| SRC-036 | 财政 · 预算历史 | 类别、月、实际/预测、累计、利率 | `game/src/ui/city_windows/budget_dialog.gd:358` |
| SRC-037 | 财政 · 债券列表 | 本金、利率、年利息、信用、银行利率、下一债券利率、城市价值、无债务 | `game/src/ui/city_windows/budget_dialog.gd:409` |
| SRC-038 | 财政 · 发行与偿还债券 | 发行10000债券、偿还确认、金额/信用条件不足、取消 | `game/src/ui/city_windows/budget_dialog.gd:444` |
| SRC-039 | 财政 · 财政顾问 | 分类建议、债券顾问、关闭返回 | `game/src/ui/city_windows/budget_dialog.gd:426` |
| SRC-040 | 城市报告 · 条例 | 五类20条例、启用/关闭、费用/收入、效果、应用 | `game/src/simulation/economy/ordinance_command.gd:24` |
| SRC-041 | 城市报告 · 人口/健康/教育 | 人口年龄分布、健康、教育、模式切换、无城市 | `game/src/ui/city_windows/city_population_window.tscn:58` |
| SRC-042 | 城市报告 · 产业 | 产业占比、附加税率拖拽、Alt调整全部、需求、产业图标 | `game/src/ui/city_windows/city_industry_window.tscn:59` |
| SRC-043 | 城市报告 · 统计图表 | 16序列多选、一年、十年、百年、图例、无城市 | `game/src/view/city_graph_control.gd:11` |
| SRC-044 | 城市报告 · 邻城与全国信息 | 邻城名称/人口、地图周边、全国人口/GNP/利率 | `game/src/view/simnation_window_control.gd:1` |
| SRC-045 | 城市报告 · 土地利用分析 | 类别、面积英亩、占城市百分比 | `game/src/ui/city_windows/city_analysis_dialog.gd:11` |
| SRC-046 | 城市报告 · 城市报纸 | 不同报刊、新闻正文/插图、订阅、号外、缺少数据不可用 | `game/src/ui/newspaper/newspaper_dialog.gd:99` |
| SRC-047 | 城市报告 · 图书馆阅读与沉思 | 多窗口/多页、翻页、关闭、缺少原始文本 | `game/src/ui/city_windows/library_ruminate_windows.gd:6` |
| SRC-048 | 事件 · 里程碑/发明/庆典/国民警卫队 | 图文通知、可解锁设施、确认、返回地图 | `game/src/ui/shell/city_dialog_registry.gd:195` |
| SRC-049 | 事件 · 居民反对建造 | 抗议插图、反对原因、关闭返回 | `game/src/ui/shell/city_dialog_registry.gd:176` |
| SRC-050 | 事件 · 军事基地提议 | 提议、接受、拒绝、搜索合适地点 | `game/src/ui/shell/city_dialog_registry.gd:210` |
| SRC-051 | 事件 · 灾害菜单与紧急态 | 18类型记录、常规8项、额外灾害、无灾害开关、警报/定位、救灾中、灾害结束 | `game/src/ui/shell/city_menu_bar.gd:47` |
| SRC-052 | 事件 · 剧本完成/失败/破产 | 目标完成可继续城市、期限到期结束、破产市长被罢免、确认返回 | `game/src/application/reports.gd:526` |
| SRC-053 | 设置 · 通用设置 | 市长名、语言、自动存档、自动检查更新、立即检查 | `game/src/ui/settings/app_settings_dialog.tscn:21` |
| SRC-054 | 设置 · 界面设置 | 明/暗主题、半透明、缩放1/1.5/2、全屏 | `game/src/ui/settings/app_settings_dialog.tscn:111` |
| SRC-055 | 设置 · 音频设置 | 音乐音量、音效音量、城市音效频率、后台播放、界面音效、随机音乐、SoundFont路径/失败回退 | `game/src/ui/settings/app_settings_dialog.tscn:186` |
| SRC-056 | 设置 · 画面设置 | GPU/CPU、各缩放级别图像尺寸、高清图集、原作修正、地下暗色、HD效果选项 | `game/src/ui/settings/app_settings_dialog.tscn:332` |
| SRC-057 | 设置 · 操作重绑定 | 操作分组、键鼠绑定、等待按键、冲突、清除、恢复默认确认 | `game/src/ui/settings/controls_binding_list.gd:1` |
| SRC-058 | 设置 · 数据包设置 | 数据/图像/HD/声音/音乐包、路径、浏览、导入、加载名称、无效包错误、保留当前有效包 | `game/src/ui/settings/app_settings_dialog.tscn:607` |
| SRC-059 | 设置 · 模组管理 | 名称/版本/作者/状态、启用/禁用、详情、重载、打开文件夹、无模组、运行失败 | `game/src/ui/settings/mods_settings_panel.gd:14` |
| SRC-060 | 设置 · 更新检查 | 检查中、有新版本、下载/跳过版本、已最新、无法检查 | `game/src/ui/settings/update_check_dialog.gd:27` |
| SRC-061 | 辅助 · 工具帮助与关于 | 当前工具说明、关闭、版本/致谢/版权信息 | `game/src/ui/shell/button_help_dialog.gd:1` |
| SRC-062 | 辅助 · 错误/等待/进度/提示 | 一般提示、错误、正在加载、可取消进度、成功反馈、tooltip | `game/src/ui/shared/progress_overlay.gd:1` |
| SRC-063 | SCURK · 图块资源浏览 | 类别、对象搜索/选择、大中小图预览、无资源 | `game/src/ui/scurk/scurk_tile_browser.gd:1` |
| SRC-064 | SCURK · 精灵编辑器画布 | 画笔/橡皮/线/形状/填充/取色/选择/移动、大小/圆笔/锁透明、网格/等距辅助、缩放、大中小档 | `game/src/ui/scurk/scurk_editor_drawing_controls.gd:1` |
| SRC-065 | SCURK · 色板与纹理 | 索引色、色阶、循环色播放/步进、纹理、当前色 | `game/src/ui/scurk/scurk_editor_palette_panel.gd:1` |
| SRC-066 | SCURK · 图层/印章/历史/元数据 | 新增/删除/排序/显示/锁定/重命名图层、印章间距、历史选择/撤销/重做、属性应用 | `game/src/ui/scurk/scurk_editor_studio.gd:7` |
| SRC-067 | SCURK · 工程文件与恢复 | 打开/保存/另存、自动恢复、忽略恢复、未保存变更、还原/清空确认 | `game/src/ui/scurk/scurk_editor_toolbar.gd:43` |
| SRC-068 | SCURK · 图像导入/导出及视图生成 | 导入预览/偏移、Indexed PNG/GIF/BMP/Animated GIF、大中小视图、生成中小图、未选择目标禁用 | `game/src/ui/scurk/scurk_editor_dialogs.gd:5` |
| SRC-069 | SCURK · Pick & Copy与差异 | 源图集、工作图集、源/目标分组、单个/批量选择、兼容性提示、差异粉色、批量覆盖确认 | `game/src/ui/scurk/scurk_pick_copy_control.gd:1` |
| SRC-070 | SCURK · 环境上下文预览 | 大中小视图、路网显隐、邻接显隐、地形、图集对比 | `game/src/ui/scurk/scurk_editor_studio.gd:144` |
| SRC-071 | SCURK · Place & Print | 对象/编辑工具、免费放置、分区选择、覆盖、地图预览 | `game/src/ui/scurk/scurk_place_print_control.gd:17` |
| SRC-072 | SCURK · 打印与PDF预览 | 放大1/2/4、地上/地下、彩色/黑白、整城/选页、图层、全选/清空、保存PDF | `game/src/ui/scurk/scurk_print_control.tscn:33` |
| SRC-073 | 调试 · Debug主窗口 | Simulation、Metrics、MicroSims、Moving Things、Tile Counts、State、Actions、Steps、Chunks、MISC、Scenario | `game/src/debug/debug_overlay.gd:51` |
| SRC-074 | 调试 · Trip Query出行查询 | 调试未启用隐藏、选起点、可达目的地/路径、成长输入、清除 | `docs/debug-tools.md:9` |
| SRC-075 | 调试 · Tile Inspector | 悬浮、点击固定、再次点击/ESC取消、原始字节/数据层/移动对象/成长输入 | `docs/debug-tools.md:43` |
| SRC-076 | 调试 · 调试图层与性能HUD | 调试模式开关、格子/坐标、数据着色、渲染区域、变化基线、保存核验、灾害预览、截图和状态 | `docs/debug-tools.md:62` |
| SRC-077 | 调试 · 控制台与脚本 | 消息/警告/错误过滤、复制/保存/清除、日志目录、命令/JavaScript、执行文件、重置、Inspector | `game/src/ui/console/console_window.gd:67` |

## 工具与资源规模

实读 `native/core/sim/src/sim/tools/catalog.rs`，共18组77工具项：

| 组 | 项数 | 原始工具名称 |
|---|---:|---|
| Bulldozer | 8 | Demolish, Level Terrain, Raise Terrain, Lower Terrain, De-zone, Stretch Terrain, Raise Sea Level, Lower Sea Level |
| Landscape | 4 | Trees, Water, Place Stream, Place Forest |
| Dispatch | 4 | Police, Fire, Military, Cancel Dispatch |
| Power | 11 | Power Lines, Power Plants, Coal Power Plant, Hydroelectric Power Plant, Oil Power Plant, Gas Power Plant, Nuclear Power Plant, Wind Power Plant, Solar Power Plant, Microwave Power Plant, Fusion Power Plant |
| Water | 5 | Water Pipes, Water Pump, Water Tower, Water Treatment Plant, Desalinization Plant |
| Rewards | 9 | Mayor's House, City Hall, Statue, Braun Llama Dome, Arcologies, Plymouth Arcology, Forest Arcology, Darco Arcology, Launch Arcology |
| Roads | 5 | Road, Highway, Tunnel, On-ramp, Bus Depot |
| Rail | 5 | Rail, Subway, Rail Depot, Subway Station, Subway-to-Rail Connection |
| Ports | 2 | Seaport, Airport |
| Residential | 2 | Light Residential, Dense Residential |
| Commercial | 2 | Light Commercial, Dense Commercial |
| Industrial | 2 | Light Industrial, Dense Industrial |
| Education | 4 | School, College, Library, Museum |
| City Services | 4 | Police Station, Fire Station, Hospital, Prison |
| Recreation | 5 | Small Park, Big Park, Zoo, Stadium, Marina |
| Signs | 1 | Place Sign |
| Query | 3 | Query, Trip Query, Tile Inspector |
| Center | 1 | Center View |

77项包括电厂/生态城选择器、居中相机操作，不能当作77栋建筑。电力组有九种电厂详情，供给能力/污染/寿命/建造条件随类型不同；奖励设施受人口里程碑/发明影响。条例20项、五个类别；统计图表16序列，年/十年/百年尺度；人口页有健康/教育；产业页含占比/税率/需求。等距显示模式13种（城市、地下、11数据层），另有分区显示；城市地图窗口是9类18子模式。

`building_tile_ids.gd` 的XBLD编码是0x00–0xff共256项，包括空地、树、废墟、道路/铁路/供电线的直/弯/坡/交叉/桥等变体、住宅商业工业成长阶段、建造中/废弃、市政/能源/交通建筑。每项还可能对应大中小显示图，另有地形/海岸/瀑布/地下/移动对象/灾害/救灾标记/交通覆盖与动画。SCURK截图示例显示499对象，但不能把截图数字当所有版本的固定Sprite合同。

因此，城市整幅背景和工具图标可作为UI设计与展示资源，却不构成整款经营游戏全部可交互世界美术。后续完整世界资源必须建立实际Sprite ID/逻辑大小/等距脚点/旋转/邻接/动画合同；未取得原作图形包时不能确认所有原始Sprite几何。HD图集文档也说明原作索引图仍负责几何/拾取/遮罩，高清外观不能自动替代这些数据。本任务面向Unity，需要另行按实际引擎布局验证，不能直接宣称该Godot pack格式已经Unity可运行。

## 缺失、实验与非适用项目

- 当前仓库不包含原版SimCity2000图形、文本、声音、音乐、剧本媒体，用户须从自有游戏导入；本任务只研究代码与公开截图，不复制原作像素美术进正式成果。
- 当前README没有把上述核心系统列为将来路线图。源码入口存在，功能仍只做静态核验。旧SCLG（SC2X v1–v3）是实验历史格式，只加载并转换为v4；不是新功能制作目标。
- Trip Query 与 Tile Inspector 需要 Debug 模式，不能误列为普通玩家默认工具。
- 在线登录/服务器/创建战斗角色、装备背包技能、宠物坐骑、副本帮会、好友聊天邮件、抽卡签到排行榜等不适用，不机械叠加。
- 登录前的“公告”可由更新检查/版本说明及通用通知覆盖；线上活动/维护公告没有源证据，不冒充现有系统。
- 参考仓库与成果仓库分开。当前成果远端已明确为`https://github.com/luhailong-python/OpenSC2K_20261026_061035`，用户授权全量美术完成后提交与Push；整个`reference/OpenSC2K/`克隆排除提交。早期只读源码核查不代表禁止当前成果提交。

机器可读清单：`ui-feature-inventory.json`。其中77个功能条目的`designPath`/`assetPaths`/制作与验收状态等待主制作流程真实回填；不能因本研究报告完成而标记美术完成。
