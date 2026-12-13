# 二次元角色卡通渲染（UE5）

用 UE5 前向管线复刻鸣潮风格的角色卡通渲染，样本角色为爱弥斯，模型与贴图均来自模之屋。核心思路是 **PBR 打底 + NPR 改造**：衣服与饰件保留完整 PBR 骨架，在每个光照阶段出口用 Ramp 贴图重映射；面部、头发、眼睛走 NPR 路径，配合自定义后期输出。

<p align="center">
<img width="1225" height="749" alt="正面头部" src="images/front_head.png" />
</p>

## 效果展示

24 秒实机运镜录屏，2560×1440 / 30 fps，三段直接切接：全身展示 → 头发与头环近景 → 背面转 3/4 侧。PIE 实机逐帧采集，原生分辨率输出，未做补帧或放大。

<p align="center">
<a href="https://github.com/Aruvelut111/ue5-toon-rendering/raw/master/videos/Aimisi_Showcase50.mp4"><img width="100%" alt="24 秒实机运镜展示（动图预览）" src="videos/preview_showcase50.webp" /></a>
</p>

<p align="center"><sub>上图为 10 fps 动图预览，点击画面下载原片（2560×1440 / 30 fps / 35 MB / 无音轨）</sub></p>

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