# 正式UI图片与配套设计

本目录合计94张PNG：**92张正式图片 + 2张配套图标母图设计**。没有Unity工程、Prefab或C#。导入参数是建议，未在Unity实测。

| 目录 | PNG数 | 用途和清单 |
|---|---:|---|
| `common/` | 44 | 框板、按钮、页签、字段、列表、滑杆、勾锁、两态复选框。42件字节复用，2件主按钮确定性颜色派生 |
| `icons-reused/` | 7 | 已确认的道家圆形徽标，字节复用 |
| `icons/` | 32 | 本次图集拆分的经营/系统类别图标，384×384，真实Alpha；主体像素未缩放 |
| `overlays/` | 7 | 工具足迹、范围、路线及遮罩等UI语义图形；不算手绘世界地形 |
| `backgrounds/` | 2 | 城市/地形日景，原生1672×941；适合界面背景，不是可拼接地图 |
| `atlases/` | 2 | 配套设计总览/来源母图，1254×1254；正式Sprite使用已清理的`icons/`，不能把母图当作已打包Unity SpriteAtlas |
| `fonts/` | — | Noto Sans SC、Noto Serif SC未修改可变字体，附各自SIL OFL许可及来源哈希 |

公共51件（`common/`+`icons-reused/`）逐件尺寸、Border **Left/Bottom/Right/Top**、Pivot和原来源在 [common-manifest.json](common-manifest.json)。图标裁切包围盒、画布偏移、原生像素及Alpha检查见 [icons-manifest.json](icons-manifest.json)。覆盖层见 [overlays-manifest.json](overlays-manifest.json)。

正式文字独立于底图，参考 [文案/字体/颜色规范](../docs/art-and-copy-spec.md) 与 [逐项文字位置](../docs/text-layout.json)。不要把整屏设计当成可点击的一张背景；真实布局和业务绑定留待后续Unity阶段。

新生成图片旁的 `.generation.json` 保留模型配置目标、实际提交参数与返回证据；宿主未披露的版本和质量为未确认。每枚切片旁的 `.provenance.json` 记录裁切与清理，不能把裁切、加留白或确定性叠色称为新增模型细节。

完整使用位置见 [功能与资源总清单](../docs/ui-feature-inventory.json) 和 [整屏来源清单](../records/composition-manifest.json)，Unity建议见 [导入说明](../docs/unity-import-guide.md)。世界建筑、地形、路网、移动物和动画缺口仍按 [世界资源合同](../docs/world-art-gap-contract.md) 记录。

F盘美术参考只读；本项目关联在 [本地关联说明](../docs/image-reference-associations.md)。
