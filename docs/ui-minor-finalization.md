# UI minor 当前复验

日期：2026-10-29，America/New_York。正式游戏名：《云间城记》。

[旧续作报告](../records/ui-continuation-audit.json)剩余的 67 条 minor 已逐件对账并实际查看当前保存的 1920×1080 PNG。本范围实际未解决数量为 **0**。这不是全游戏美术完成、Unity 接入、游戏运行或用户最终验收结论。

| 本轮处理 | 数量 | 证据口径 |
|---|---:|---|
| 当前画面仍有问题，局部修复并前后逐图复看 | 46 | 最终 SHA、具体观察和修复批次 |
| 上批已修改像素，旧 finding 未同步 | 21 | 不重复渲染；逐张实看当前 SHA 后关闭 |
| 默认整屏 / 完整状态图 | 213 / 408 | 文件、尺寸、manifest 和引用资源 SHA 一致 |
| 本轮改变 / 未改变的 UI 图片 | 46 / 713 | 759 图基线，仅目标完整状态 PNG 改变 |

修复集中在具体结果和失败原因、文件选择、施工范围/费用、奖励条件、地下和供给图层、标牌命名、调试器编辑/撤销/日志、债券取消与资金不足。医院按源码改为基础设施的建造条件说明；没有编造年份门槛。MISC 编辑范围和市长住宅的首个奖励条件另核对了源码。

每张最终图的旧 finding SHA、本轮起始 SHA、最终 SHA、观察和结论见[当前逐件复验记录](../records/ui-minor-finalization-review.json)，实际视检笔记见[逐图笔记](../records/ui-minor-review-notes.json)。[修前基线](../records/ui-minor-finalization-before-hashes.json)与[历史报告快照](../records/ui-continuation-audit-pre-minor-finalization.json)保留；没有把旧报告改成“当时已通过”。

功能清单中此前累计陈旧的 266 个状态和 13 个默认图引用已同步为当前 manifest 哈希和资源引用。此项仅为元数据同步；不表示这些额外状态或默认图在本轮重新视检。未重建全部 408 图，也未重建默认图、状态说明联系表或总览。正式品牌 01/53 默认图与其 6 个状态沿用[品牌实看证据](../records/brand-ui-integration-review.json)，本轮确认 SHA 未变。

所有操作结果、文件路径、城市数字与调试日志均为静态原创示例。世界 Sprite、动画、独立新闻/事件插画和引擎联调不在本次 minor 复验范围内。新闻/事件的具体缺口另见[只读审计](ui-news-event-illustration-gaps.md)，不把本次 UI 问题关闭当作插画已制作。
