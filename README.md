# 二次元角色卡通渲染（UE5）

用 UE5 前向管线复刻鸣潮风格的角色卡通渲染，样本角色为爱弥斯，模型与贴图均来自模之屋。核心思路是 **PBR 打底 + NPR 改造**：衣服与饰件保留完整 PBR 骨架，在每个光照阶段出口用 Ramp 贴图重映射；面部、头发、眼睛走 NPR 路径，配合自定义后期输出。

<p align="center">
<img width="1225" height="749" alt="正面头部" src="images/front_head.png" />
</p>

## 角色渲染技术展示

2026-12-15 更新：爱弥斯人形与机甲形态的 **TA 视角渲染展示**。基于当前角色渲染 Host，在原角色展示场景中使用 UE Movie Pipeline 进行运行时逐帧渲染，加入局部近景、真实主光方向变化、表情、湿态材质与附着特效。

<p align="center">
<a href="https://github.com/Aruvelut111/ue5-toon-rendering/releases/download/character-rendering-20261215/Aimisi_TA_Rendering_Showcase_1440p.mp4"><img width="100%" alt="爱弥斯角色渲染技术展示：裙摆、腿部、面部光照与机甲效果（32 秒节选动图）" src="videos/Aimisi_TA_Preview_20261215.webp" /></a>
</p>

<p align="center"><sub>上图为 32 秒节选动图（960×540 / 8 fps）；点击画面下载完整渲染视频：2 分 18 秒 / 2560×1440 / 30 fps / 约 204 MiB / 无音轨。</sub></p>

[观看或下载完整角色渲染技术展示](https://github.com/Aruvelut111/ue5-toon-rendering/releases/download/character-rendering-20261215/Aimisi_TA_Rendering_Showcase_1440p.mp4) · [视频发布页](https://github.com/Aruvelut111/ue5-toon-rendering/releases/tag/character-rendering-20261215)

| 时间 | 展示内容 |
| --- | --- |
| 00:00–00:24 | 人形全身、360° 环绕与背面、头发动态材质及附着效果 |
| 00:24–00:45 | 裙摆正反面与内外层、腿部饰件、靴子近景 |
| 00:45–01:03 | 固定人物和相机，主光方位与高度扫描，观察面部阴影变化 |
| 01:03–01:22 | 闭眼微笑、身体与服装的光向响应、源动作短手势 |
| 01:22–01:39 | 干湿同机位对照、裙摆与腿部湿态细节 |
| 01:39–02:18 | 机甲转换、全身与背面环绕、装甲近景、WingRun / WingEnergy 效果组 |

视频内带简短技术标注和章节。人物基础朝向固定，环绕由摄像机完成；扫光段移动实际方向光，运行时同步材质光方向。湿态采用显式展示输入，水滴为现有角色侧 Niagara 候选。

## 特效展示

AI 从 EffectsLab 目标工程既有预览中截取剪辑的 720p 低分辨率特效示意，不是游戏实机录屏或新渲染。视频由多个独立预览片段组成，未连贯呈现完整技能过程，也未覆盖全部特效。

<p align="center">
<a href="videos/Aimisi_Effects_Showcase_20261213.mp4"><img width="100%" alt="Aimisi 特效展示长预览（GIF）" src="videos/Aimisi_Effects_Preview_20261213.gif" /></a>
</p>

<p align="center"><sub>上方动图覆盖整段约105秒视频（360×202 / 4 fps）；点击画面下载 1280×720 MP4。Yinfu 音阶和 FloorEnd 等分支来自独立预览录制，不构成一条同步的完整技能时间线。</sub></p>

[观看 105 秒 Aimisi 特效展示 MP4](videos/Aimisi_Effects_Showcase_20261213.mp4)
## 武器渲染展示

Aimisi 专武与默认摩托的独立 WeaponLab 样本渲染展示。视频由已保存的视口画面剪辑并添加平移/推近运镜，不是游戏实机录屏或官方效果等价验证；摩托只展示一种默认外观。

<p align="center">
<a href="videos/WuWa_Weapon_Render_Showcase_20261202.mp4">观看 37.5 秒武器渲染展示（1920×1080 / 24 fps / 4.44 MB / 无音轨）</a>
</p>

## 世界渲染展示

自建 UE5 工程中的小岛环境阶段展示：海岸建筑、植被、远景城区，以及日光、黄昏、夜景和受控雨态。

<p align="center">
<a href="showcases/world-rendering/WuWa_World_Rendering_Showcase.mp4"><img width="100%" alt="UE5 世界渲染阶段展示：小岛、海岸、远景和环境状态截图剪辑" src="showcases/world-rendering/preview.webp" /></a>
</p>

48 秒 / 1920×1080 / 24 fps / 约 7.53 MiB / 无音轨。由 2026 年 11 月保存的八张 UE5 实际运行截图剪辑并添加轻微推近；这是静态画面展示，并非本次实时录屏。水体、岸线与部分光照差异仍在研究。

[观看或下载视频](showcases/world-rendering/WuWa_World_Rendering_Showcase.mp4) · [截图拼图与来源说明](showcases/world-rendering/README.md)

## 近景效果

正面头部细节（面部 SDF 阴影、虹膜高光、头环亮边）：

<p align="center">
<img width="1225" height="749" alt="正面头部细节" src="images/front_head_detail.png" />
</p>

侧面 / 背面（发束分片、前发对脸的遮挡、后发分束明暗）：

<p align="center">
<img width="32%" alt="侧面头部" src="images/side_head.png" />
<img width="32%" alt="背面头部" src="images/rear_head.png" />
</p>

## 方案总结

整体是**同一套光照框架，按材质分派两种计算路径**：

| 光照阶段 | PBR 类材质（衣服/饰件/皮肤） | NPR 类材质（脸/头发/眼睛） |
| --- | --- | --- |
| 直接光漫反射 | NdotL → Ramp 色阶采样 | SDF 面部阴影 / NdotL → Ramp |
| 环境漫反射 | 球谐采样 + 归一化 | 同左 |
| 直接光高光 | GGX → Ramp 调制 | 高光贴图 / MatCap |
| 环境高光 | Ramp 菲涅尔（背光侧增强） | 同左 |

Ramp 贴图是整个管线的核心控制手段：色阶过渡直接画在贴图行里，着色器只负责把光照量映射到 UV，改色不用碰代码。

## 实现要点

### 衣服与皮肤

保留完整 PBR 骨架（F0、GGX NDF、Smith G、Schlick F），每个阶段出口用 Ramp 重映射。皮肤按部位拆分 SSS 输入（面/颈/臂等），用厚度贴图近似次表面散射的暖色渗透。

### 面部

- **SDF 阴影**：一张 SDF 贴图按光照方向做阈值比较，得到亮/暗面软过渡，比单纯 NdotL 更接近赛璐珞硬边阴影；
- **局部高光**：SDF 其他通道标记鼻尖、唇角等位置，配合光照方向做高光掩码；
- **虹膜**：视角相关的 UV 视差偏移 + 双层叠加（底层眼球 + 上层高光/压暗）。

### 头发

前发与后发分开处理，共用一套光照。高光使用随模型附带的分布贴图，采样 UV 随视角方向做切向偏移，模拟发丝高光随头转动的流动感；前发对面部/眉毛/眼睛的遮挡与半透用**模板缓冲多 Pass** 实现，投影位置跟随主光方向偏移。

### 描边

法线外扩方案，顶点色预存平滑法线解决硬边截断；外扩在裁剪空间进行并做宽高比矫正与透视补偿（预乘 clip.w）。背面观察时描边随光照方向做明暗面区分。

### 后期

画面最终经自定义 Pass 做色彩分级与色调映射，叠加 Bloom 合成输出。

## 独立项目模块：玩家 UI

玩家 UI 是复刻工程中的独立功能模块。本展示页汇总官方来源 UI、模块自有原生 Host 运行切片，以及通用的人类 / AI 共用接口设计。

![玩家 UI 模块成果预览](showcases/player-ui-module/player-ui-module-preview.webp)

[玩家 UI 模块展示说明](showcases/player-ui-module/README.md)

画面来自模块研究与受控检查输入；黑色背景是隔离检查场景，不能视为完整产品 HUD 或已接入所有生产状态发布端。研究来源文件仍保存在独立的 Player UI 模块资料包中。