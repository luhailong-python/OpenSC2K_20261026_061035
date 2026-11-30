# 头像框补全与套叠验收

2026-11-30，仅图像制作、机械切图及图片验收；未编写程序、配置脚本，未编译或进行游戏测试。

新增成品：`avatars/avatar_frame_commander.png`，384×384、8 位 RGBA PNG-32。生成入口为内置 image_gen；工具未披露实际模型版本与质量档，不由提示词推定。

原生输出：`C:\Users\luyua\.codex\generated_images\01a22b0b-596d-7c90-bc75-a45092f5c05f\exec-e45c495d-adde-4eaa-8aa2-e75b9a4f1ca2.png`。

已保留原生副本：`_sources/avatars/avatar_frame_commander-native.png`。

实际查看并附入的参考图：

- `E:\work\image\designs\yunjian-multiplayer-defense-ui\_sources\avatars\avatar_frame_owner-native.png`：同批框体、卷云、金玉手绘材质。
- `E:\work\image\designs\yunjian-multiplayer-defense-ui\_sources\avatars\avatar_frame_visitor-native.png`：同批基础圆环、头像露空与云头结构。

## 最终生成提示词

Use case: stylized-concept. 为《云间城记》同套头像框新作守城联防队长身份框 avatar_frame_commander。两张输入仅为本批家族的既有头像框风格与结构参照：严格保留同一玉绿环体、暖金细边、米白如意云头、精细圆润道家Q版手绘材质，不能另起皮肤。单个完整圆形头像框，透明方形PNG，后续384×384。圆环内孔必须真正完全透明Alpha0，不含人物、背景盘、纸面或实填；外部和最外圈也完全透明。环孔的几何中心在画布正中，内孔直径约为画布的70%，环体是正圆而不是椭圆，边框主体与现有两图同尺寸。队长身份识别：顶部以一枚克制的无字小护盾与背后交叉双剑代替城楼，左右小卷云，下方极小阵眼玉珠。突出主战指挥但不比城主框奢华，双剑不能伸入头像露空区。整个轮廓四周留透明安全边，完整不裁切。严禁文字、数字、伪字、刻字、书写符文、标签、水印、光晕、粒子和光雾。不画场景或角色，输出一个框而不是展示拼版。

## 机械处理与复核

原生图先清除极低 Alpha 尾值、裁去透明空边，再等比缩小并留透明外边。未用程序绘制替代原画，未把重采样称为新增原生细节。

三个身份框的既有导出已另存 `_sources/avatars/*-before-registration.png`。通过现成图像工具等比缩放和平移，将三框露空圆环对齐到画布中心；没有改动八张头像。

| 文件 | 最终尺寸 | 有效外接框 | 透明内孔外接范围（10% Alpha 分界） |
|---|---|---|---|
| avatar_frame_visitor.png | 384×384 | 333×309+27+37 | 259×260+62+62 |
| avatar_frame_owner.png | 384×384 | 358×347+14+5 | 259×255+62+64 |
| avatar_frame_commander.png | 384×384 | 348×335+19+8 | 259×258+62+63 |

三框中心像素 Alpha 均为 0；以画布中心为圆心、直径 220px 的完整中央区域实测最大 Alpha=0。侧云头属于实物边框，会在圆环侧边少量内收。框外边缘没有触及画布最外圈。成品无文字、数字或人物底盘。

套叠预览：`_review/avatars-frame-overlay.png`。预览分别使用头像02+访客框、头像01+城主框、头像07+队长框；预览中的头像等比适配到296px并作圆形裁切，正式八张384px头像未改变。已实际查看，人物脸部完整、框孔对齐，三种身份能由基础云环、城楼、双剑护盾辨识。

全组透明联系表：`_review/avatars-and-frames.png`，八头像与三身份框按正式资源原尺寸排布，未在图上添加文字数字。
