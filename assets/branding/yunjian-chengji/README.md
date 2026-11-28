# 云间城记 · 正式游戏 Logo

正式游戏名：**云间城记**。单人等距城市建设与经营模拟，道家Q版高清手绘。

“云间”承接仙山云气，“城记”对应建城、市政经营与城市成长。主标识以米白手绘字、玉绿轮廓、暖金细边，结合三座屋顶、石拱城门、云纹与小太极构成。

## 交付文件

- `logo-primary.png`：推荐主资源，1873×819，真RGBA透明；主体像素未放大，仅裁取原生主体并加32px透明护边。
- `logo-1024.png`、`logo-512.png`、`logo-256.png`：明确记录的等比缩小版本，适合不同展示尺寸，不增加原生细节。
- `logo-native.png`：内置生图原字节，实际1860×845。
- `manifest.json`：尺寸、路径、哈希、生成记录和派生来源总索引。
- `logo-native.png.generation.json`及各PNG旁的`.provenance.json`：实际参数、参考图、提示词和后处理说明。

已实际查看[深浅底及256/384/512px预览](../../../previews/branding/logo-review.png)和[主菜单应用](../../../designs/01-main-menu.png)，使用约定见[品牌接入说明](../../../docs/brand-identity.md)。

导入Unity时建议作为单张UI Sprite，保持长宽比，Pivot居中，Border全0，不作九宫格拉伸。相关参数尚未在Unity运行中验证。标题Logo不应被压成正方形；小尺寸使用等比缩小导出。

本次使用内置image_gen，实际附上两张已确认UI参考和现有建筑原画。配置目标与实际返回分别记录；工具未提供型号/质量选择器，也未披露可核实型号及质量，actualModel/actualQuality为null。当前目录名沿用工程标识，旧历史暂名和来源记录未追改。
