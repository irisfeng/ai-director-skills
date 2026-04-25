# 水浒暗黑东方 ARPG 视频工作流

版本：0.1.0
状态：草案 / 已经过实战验证
主要用途：为《水浒传》人物制作 9:16 竖版电影感 AI 短视频

语言版本：简体中文
英文版：`water-margin-arpg-video-workflow.md`

## 1. 这个工作流解决什么问题

这个工作流用于把《水浒传》人物转化为暗黑东方 AAA 动作 RPG 风格的短视频。

适用人物包括：

- 武松
- 林冲
- 潘金莲
- 鲁智深
- 杨志
- 其他中国古典草莽英雄、武人、僧人、谋士、民间传说人物

默认目标产物：

- 9:16 竖版视频
- 15 秒左右
- 电影级 3D / 高端游戏预告片质感
- 强烈中国神话与古典山川气质
- 生成画面里不出现可读文字
- 先确认分镜，再生成视频

这不是单纯的 prompt 模板，而是一套生产纪律：创意设定 → 分镜锚点 → 用户确认 → 视频生成 → runtime 验证 → 视觉 QA。

---

## 2. 不可妥协的生产规则

### 2.1 视频前必须先做分镜

永远先创建分镜图 / 锚点图。

除非用户明确放权，否则不要跳过确认直接跑视频。

推荐分镜格式：

- 9:16 竖版 contact sheet
- 简单登场 / 蓄力 / 单招：3x3 九宫格
- 追逐 / 埋伏 / 多段冲突：3x4 或 12 格
- 武松打虎这类复杂近身搏斗：4x4 或 16 格

### 2.2 分镜使用高质量图像模型

当前生产标准建议使用 GPT Image 2 或同等高保真图像模型做分镜。

分镜必须承载：

- 人物身份
- 服装与道具连续性
- 场景连续性
- 动作链
- 光源方向
- 整体美术气质

如果低质量 text-to-image 无法保证动作可读性，就不要把它作为主分镜。

### 2.3 分镜必须先确认

分镜图生成后，先发给用户确认方向。

确认后再进入视频生成阶段。

### 2.4 禁止让模型生成文字

不要让图像或视频模型生成中文标题、字幕、UI 标签、章节名或任何可读文字。

生成文字很容易变成乱码或伪字。

如果需要文字，后期再加。

### 2.5 必须验证 runtime 输出

不要因为任务提交成功就宣布视频完成。

只有满足以下条件，才算完成：

1. 生成任务返回 success。
2. MP4 已下载到本地。
3. `ffprobe` 验证时长、分辨率和音视频流。
4. 抽帧 contact sheet 通过视觉 QA。

---

## 3. 视觉方向

### 3.1 内部风格参考

目标观感接近暗黑东方 AAA 动作 RPG：

- 中国神话写实感
- 有重量的近身武斗
- 电影级人兽搏斗
- 古建筑 / 山林 / 神龛 / 破庙 / 雾气 / 尘土
- 厚重材质与真实物理感

对外写 API prompt 时，不建议直接写强 IP 或品牌名。可以转译为：

- original Chinese mythic AAA action RPG cinematic
- dark-oriental fantasy game cinematic
- ancient Chinese mythic realism
- high-end 3D cinematic concept art
- grounded martial creature combat

### 3.2 不要把风格窄化

不要把所有角色都做成同一种“黑风高夜晚”。

也要避免：

- 赛博朋克
- 日漫感
- 卡通感
- 平面插画感
- 没有中国材质文化的现代奇幻铠甲
- 用过量烟雾和粒子遮住动作
- 大量 UI 或可读文字

### 3.3 可复用材质与氛围词

推荐视觉词：

- wet stone path / 湿石山路
- twisted pine forest / 扭曲松林
- broken shrine stones / 破碎神龛石
- ruined mountain temple silhouette / 山中古庙剪影
- mossy rocks / 苔藓岩石
- wind-blown leaves / 风吹落叶
- dust shockwave / 尘土冲击波
- splintered wood / 断裂木屑
- ochre dusk rim light / 赭色暮光轮廓光
- cold blue-gray storm shadows / 冷蓝灰暴风阴影
- volumetric haze / 体积雾
- cloth and hair physics / 衣摆与头发物理
- heavy body weight / 身体重量感
- shallow depth of field / 浅景深
- controlled camera movement / 受控镜头运动

---

## 4. 场景模块库

先根据人物气质选场景，不要所有人都默认夜晚森林。

### 4.1 山林古寺 / 青绿湿雾

适合：鲁智深、武松前半段、杨志、燕青

元素：

- 松林
- 竹影
- 苔石阶
- 破庙山门
- 香火残烟
- 溪涧或洞口

色彩：

- 冷绿
- 湿灰
- 昏金香火
- 少量红烬

### 4.2 黄沙边关 / 风蚀暮光

适合：杨志、发配段林冲、索超

元素：

- 黄土坡
- 沙尘
- 残堡
- 断旗
- 废驿站
- 风蚀石狮

色彩：

- 赭黄
- 铁锈红
- 骨白
- 低角度夕阳

### 4.3 雪岭佛寺 / 冷白肃杀

适合：林冲、卢俊义、关胜

元素：

- 雪山
- 冰湖
- 塔林
- 寺门
- 经幡
- 冻桥
- 殿内金灯

色彩：

- 蓝白
- 黑岩
- 暗金
- 少量红色点缀

### 4.4 毒村洞窟 / 紫雾邪祀

适合：潘金莲、孙二娘、顾大嫂、反差版扈三娘

元素：

- 腐败村屋
- 洞穴湿石
- 蛛丝
- 毒雾
- 绿灯
- 道观符纸
- 地下水潭

色彩：

- 紫
- 墨黑
- 病绿
- 昏黄灯笼

### 4.5 火山炉谷 / 赤焰铁链

适合：李逵、鲁智深、秦明、呼延灼

元素：

- 焦黑森林
- 熔岩裂隙
- 铁链
- 炼炉
- 军械库
- 灰烬战场

色彩：

- 赤红
- 黑灰
- 熔金
- 烟尘

### 4.6 云海梁山 / 神话山寨

适合：宋江、晁盖、吴用、公孙胜、群像

元素：

- 瀑布洞
- 云海
- 石桥
- 山寨高台
- 旌旗
- 古松
- 朝阳
- 巨石祭坛

色彩：

- 玉绿
- 云白
- 晨金
- 湿石灰

---

## 5. 分镜设计规则

### 5.1 Contact sheet 规则

分镜 contact sheet 应满足：

- 单张图片
- 9:16 竖版
- 清晰网格
- 无文字
- 无编号
- 无字幕
- 无 logo
- 无水印
- 除非明确要求，否则无 UI
- 同一角色、服装、地点和光源方向
- 每一格推进同一段连续动作

### 5.2 动作连续性

相邻格只改变一到两个变量：

- 镜头距离
- 镜头角度
- 动作强度
- 粒子强度
- 人物位置

不要生成九张互不相关的 moodboard。

### 5.3 动作片必须有接触点

动作场景必须有明确身体接触。

可使用这些动作节拍：

- 格挡
- 闪避
- 翻滚
- 抓握
- 拖行
- 撞击
- 压制
- 锁住
- 支撑
- 无血腥打击
- 翻滚缠斗
- 起身恢复

武松打虎不要只做“把老虎推走”。必须表现真近身搏斗。

---

## 6. 人物动作模板

### 6.1 林冲

推荐动作链：

1. 枪尖拖过雪地
2. 武人抬头
3. 枪刃亮起冷光
4. 敌影从烟中出现
5. 爆冲向前
6. 长枪横扫
7. 慢动作半环绕特写
8. 破庙火光在身后爆开
9. 枪插雪地，英雄定格

推荐转场媒介：

- 雪粒
- 火星
- 墨烟
- 破披风运动

### 6.2 潘金莲

推荐动作链：

1. 帘幕后剪影
2. 侧脸凝视
3. 袖扫酒杯
4. 莲瓣升起
5. 从屏风后走出
6. 发簪短刃显露
7. 袖影旋转
8. 身后虎影压迫
9. 窗边或灯笼前定格

推荐转场媒介：

- 香雾
- 莲瓣
- 红灯笼光
- 袖影

### 6.3 武松

简单 9 格动作链：

1. 酒葫芦滚到湿石上
2. 醉步上冈
3. 眼神醒酒，危险逼近
4. 虎影绕林
5. 猛虎扑出
6. 武松闪避反击
7. 近身抓住老虎
8. 尘土落叶炸开
9. 暮光或月光下定格

复杂 16 格动作链：

1. 酒葫芦或酒碗砸上湿石，酒液飞溅
2. 武松暮色中走上景阳冈
3. 武松回头，醉意消散
4. 虎爪压碎树皮
5. 老虎从灌木中扑出
6. 武松侧滚躲过扑击
7. 虎尾扫飞碎石
8. 武松抓住虎颈皮毛，被拖行
9. 双方撞断枯松
10. 武松翻身骑上虎背
11. 老虎翻滚，双方卷入尘叶
12. 武松锁住虎颈，用前臂抵住虎颚
13. 地面震裂，酒葫芦滚回画面
14. 武松用无血腥肘膝压制虎肩
15. 老虎伏低喘息，武松起身
16. 武松立于山冈，虎影退入雾中

推荐转场媒介：

- 酒液
- 尘土
- 落叶
- 断木屑
- 虎影
- 冷暮光

---

## 7. 武松 16 格分镜 prompt

用于“武松打虎真近身搏斗”的分镜生成。

```text
Create a vertical 9:16 storyboard contact sheet with exactly 16 cinematic panels arranged as a clean 4x4 grid. No text, no numbers, no captions, no Chinese characters, no logo, no watermark. This is a keyframe storyboard for an original Chinese mythic AAA action RPG cinematic with a dark-oriental visual language: heavy realistic materials, ancient Chinese mountain folklore, grounded creature combat, dense environment detail, volumetric haze, shrine ruins, wet stone, pine forest, broken bark, dust, leaves, wine droplets, low-angle heroic pressure. Do not copy any existing game character, brand, title, or real actor likeness.

CORE SUBJECT
One rugged ancient Chinese martial hero, Wu Song archetype: muscular but realistic, weathered face, long messy black hair, torn dark sleeveless traveler robe, forearm wraps, waist belt, wine gourd, bare powerful arms, mud and dust on clothing. He fights one giant supernatural tiger only: huge striped beast, glowing amber eyes, wet dark fur, massive paws and claws, mythic presence, animalistic but non-gory.

STYLE DIRECTION
Make it feel like a premium dark-oriental AAA action RPG boss fight keyframe sheet: cinematic 3D concept art, earthy realism, strong body weight, readable close-quarters choreography, ancient Chinese ridge path and forest shrine details, broken stone marker, twisted pines, mossy rocks, distant old mountain temple silhouette, dust and leaf particles, wet stone reflections, ochre dusk backlight shifting into cold blue forest shadows. Not cyberpunk, not anime, not comic, not flat illustration. Avoid a generic black night; use late dusk / stormy blue-gray shade with ochre sunset rim light and cold moonlike blue shadows.

PANEL SEQUENCE, left to right, top to bottom; one continuous fight, same location, same hero, same tiger:
1. Extreme close-up: wine gourd or wine bowl hits wet stone, golden wine splashes upward, hero's bare foot steps beside it.
2. Wide establishing shot: hero walks up Jingyang ridge at dusk, broken stone marker, twisted pines, distant ruined shrine, tiger shadow hidden behind rocks.
3. Medium close-up: hero turns his head, drunk haze clears from his eyes, wind lifts wet hair and torn robe, hand tenses.
4. Low-angle threat reveal: tiger paw crushes tree bark in foreground, glowing amber eyes emerging behind the hero in pine fog.
5. Tiger lunges out of brush toward camera; leaves and dust burst outward; hero twists aside at the last instant.
6. Hero side-rolls under the tiger's pounce; tiger claws slash wet stone, sparks and bark fragments fly, no blood.
7. Tiger tail sweeps across the path, breaking small stones; hero plants one hand and kicks off the ground in a grounded martial dodge.
8. Hero grabs the tiger's neck fur with both hands and is dragged across wet leaves, muscles straining, face close to the beast.
9. Both bodies crash through a dead pine trunk, splinters exploding, camera very close but action still readable.
10. Hero vaults onto the tiger's back, one knee pressing down, both hands locked in the fur, tiger twisting violently.
11. Tiger rolls; hero and tiger tumble together through dust, leaves, broken bark, interlocked silhouettes, no gore.
12. Hero locks one arm around the tiger's neck and braces the other forearm against its jaw; tiger roaring inches from his face, primal near-contact struggle.
13. Ground impact close-up: stone cracks under the struggle, wine gourd rolls back into frame, circular dust shockwave expands.
14. Hero lands a heavy non-gory elbow/knee pressure move, pinning the tiger's shoulder; tiger claws dig grooves into stone.
15. Aftermath wide shot: tiger crouches low in shadow, exhausted and wary; hero rises slowly in foreground, dusk wind clearing dust and leaves.
16. Final heroic pose: hero stands on the ridge, wine gourd at his feet, torn robe and hair blowing, tiger's huge silhouette receding into pine fog, distant ruined temple under ochre-blue storm sky.

CONTINUITY AND SAFETY
Exact 4x4 storyboard contact sheet; every panel should be a distinct cinematic keyframe, but spatially continuous. Same hero, same tiger, same costume, same mountain ridge / forest shrine location, same dusk-to-blue lighting. The fight must show true close-range hand-to-beast combat: dodging, rolling, grabbing, dragging, crashing, riding, tumbling, locking, pinning. Do not make it just pushing the tiger away. No extra warriors, no multiple tigers, no modern objects, no UI, no readable writing. No gore, no blood, no wounds, no dismemberment, no severed parts. Intensity comes from body weight, dust, broken wood, stone cracks, animal pressure, and close combat choreography.
```

---

## 8. 分镜转视频 prompt 模式

分镜确认后，把分镜当作“顺序灵感”，不要让视频模型照着网格做 collage。

核心句：

```text
@image1 is a vertical storyboard reference. Use it only as sequential visual inspiration, not as a visible collage. Do not animate the grid, do not show panel borders. Convert the storyboard into one continuous cinematic scene.
```

然后补齐：

1. 主体连续性
2. 场景连续性
3. 时间戳动作计划
4. 镜头语言
5. 转场媒介
6. 负面约束

---

## 9. 武松 16 格分镜转视频 prompt

在武松 16 格分镜确认后使用。

```text
@image1 is a vertical 4x4 / 16-panel storyboard reference for one original ancient Chinese martial warrior fighting one giant supernatural tiger on Jingyang ridge. Use it only as sequential visual inspiration, not as a visible collage. Create a smooth 15 second vertical 9:16 cinematic dark-oriental AAA action RPG trailer: ancient Chinese mythic realism, heavy materials, ruined mountain shrine, twisted pine forest, wet stone path, ochre dusk rim light shifting into cold blue storm shadows, volumetric haze, dust, falling leaves, splintered wood, wine droplets, grounded creature combat.

One continuous scene, one human hero and one giant tiger only. Keep the same rugged male warrior: weathered face, long messy wet black hair, muscular realistic body, torn dark sleeveless traveler robe, forearm wraps, waist belt, wine gourd, mud and dust on clothing, bare powerful arms. Keep the tiger as one huge striped supernatural beast with glowing amber eyes, wet dark fur, massive paws and claws. No actor likeness, no brand, no game title, no text.

Continuity hard requirement: The source image is a storyboard sequence from left to right, top to bottom. Do not animate the grid, do not show panel borders, do not make a collage. Convert the storyboard into one continuous close-range fight. Same hero, same tiger, same costume, same mountain ridge / ruined shrine / pine forest location, same dusk-to-blue lighting. Adjacent moments should connect through camera motion, dust, leaves, wine droplets, cloth motion, tiger shadow, and impact debris. No sudden scene change, no costume change, no face morphing, no extra warriors, no multiple tigers.

15 second motion plan:
0-2s: Extreme low-angle close shot of a wine gourd hitting wet stone; golden wine splashes upward. The warrior's bare foot steps beside it. Camera rises from the ground, showing wet stone reflections and dust.
2-4s: Camera pushes forward as the warrior walks up Jingyang ridge past a broken stone marker and twisted pines. Behind him, one huge tiger silhouette circles through pine fog. He turns his head; drunken haze clears from his eyes.
4-6s: Tiger paw crushes tree bark in foreground, amber eyes flare. The tiger lunges out of brush toward camera. Leaves and dust explode. The warrior side-rolls under the pounce; claws scrape wet stone with sparks and bark fragments, no blood.
6-8s: The tiger tail sweeps stones across the path. The warrior plants one hand, kicks off the ground, grabs the tiger's neck fur with both hands and is dragged across wet leaves. Keep the contact close, heavy, readable.
8-10s: Both bodies crash through a dead pine trunk; splinters burst in slow motion. The warrior vaults onto the tiger's back, one knee pressing down, both hands locked into the fur while the tiger twists violently.
10-12s: Tiger rolls; warrior and tiger tumble together through dust, leaves, broken bark, interlocked silhouettes. The warrior locks one arm around the tiger's neck and braces the other forearm against its jaw as the tiger roars inches from his face.
12-14s: Ground impact close-up: stone cracks under the struggle, the wine gourd rolls back into frame, circular dust shockwave expands. The warrior uses a heavy non-gory elbow and knee pressure move to pin the tiger's shoulder; claws dig grooves into stone.
14-15s: Aftermath wide-to-low heroic shot. The tiger crouches low in shadow, exhausted and wary, then recedes into pine fog. The warrior rises slowly on the ridge, torn robe and wet hair blowing, wine gourd at his feet, ruined temple silhouette under ochre-blue storm sky.

Style: realistic high-end 3D game cinematic, dark oriental fantasy, ancient Chinese mythic action RPG mood, controlled camera, readable choreography, close-range hand-to-beast wrestling, strong inertia and body weight, fluid cloth and hair physics, wet reflections, volumetric fog, shallow depth of field, dust and leaf particles, cinematic slow motion on impacts, no chaotic shaky camera.

Safety and negative constraints: no visible 4x4 grid, no panel borders, no subtitles, no logo, no watermark, no UI, no readable writing, no modern objects, no extra main characters, no multiple tigers, no gore, no blood, no wounds, no dismemberment, no severed parts, no cartoon style, no anime style, no cyberpunk, no excessive effects covering the hero face, no tiger deformation, no weapon suddenly appearing.
```

---

## 10. 血腥、暴力与审核安全

AI 视频生成里，显式血腥属于高风险内容，很容易触发审核失败。

避免在 prompt 中使用：

- blood
- bloody wound
- gore
- kill
- smashed skull
- broken bones
- dismemberment
- tiger bleeding
- brutal death

用非血腥冲击感替代：

- dust explosion / 尘土炸开
- stone cracks / 石面震裂
- splintered bark / 树皮断裂
- claws dig grooves into stone / 虎爪在石面刻出深痕
- heavy body impact / 沉重身体撞击
- exhausted tiger crouches low / 老虎疲惫伏低
- tiger shadow recedes into fog / 虎影退入雾中
- warrior stands defiant / 武人坚立不倒

这样仍能表达胜负和力量，但更不容易触发 gore 或动物虐待审核。

---

## 11. Dreamina / Seedance 命令示例

参考图视频生成：

```bash
dreamina multimodal2video \
  --model_version=seedance2.0fast_vip \
  --image /path/to/storyboard.png \
  --prompt "$(cat /path/to/video_prompt.txt)" \
  --duration=15 \
  --ratio=9:16 \
  --video_resolution=720p \
  --poll=0
```

轮询：

```bash
dreamina query_result \
  --submit_id=<submit_id> \
  --download_dir /path/to/output_dir
```

注意：任务提交成功不是视频成功。必须持续轮询到 `gen_status` 为 `success`，并确认本地出现 MP4。

---

## 12. 验收 checklist

### 12.1 技术验收

运行：

```bash
ffprobe -v error \
  -show_entries format=duration:stream=index,codec_type,codec_name,width,height,r_frame_rate \
  -of json output.mp4
```

标准输出应满足：

- 时长约 15 秒
- 存在 video stream
- 分辨率为 720x1280 或其他指定 9:16 尺寸
- 如果项目要求音频，必须存在 audio stream

### 12.2 视觉 QA 抽帧

创建抽帧 contact sheet：

```bash
mkdir -p qa
ffmpeg -y -i output.mp4 \
  -vf "fps=1/3,scale=180:-1,tile=5x1" \
  -frames:v 1 -update 1 qa/contact.jpg
```

检查：

- 没有可见分镜网格
- 没有 panel 边框
- 没有字幕
- 没有 logo
- 没有水印
- 除非明确需要，否则没有 UI
- 没有乱码文字
- 没有额外主角
- 没有严重变脸
- 没有服装突变
- 没有武器变形
- 没有血腥
- 动作可读
- 结尾帧能表达角色气质

---

## 13. 常见失败模式

### 13.1 视频把分镜网格也动起来了

加强提示：

```text
Use the storyboard only as sequential visual inspiration, not as a visible collage. Do not show the grid. Do not show panel borders. Create one continuous scene.
```

### 13.2 打斗太弱

增加明确接触动作：

```text
The fight must show true close-range combat: dodge, roll, grab, drag, crash, mount, tumble, lock, pin. Do not make the hero merely push the tiger away.
```

### 13.3 模型生成多个老虎或额外武士

加入：

```text
One human hero and one tiger only. No extra warriors, no multiple tigers, no additional main characters.
```

### 13.4 场景突然跳变

加入连续性约束：

```text
Same location, same costume, same face, same tiger, same lighting direction. No sudden scene change.
```

### 13.5 输出审核失败

移除显式血腥、杀戮、品牌名、真人脸、可读文字和强 IP 引用。

改用通用风格语言和非血腥冲击词。

---

## 14. 项目状态文件建议

多人物系列建议用 JSON 保存项目状态：

```json
{
  "project": "water_margin_dark_oriental_arpg_video_series",
  "base_dir": "/path/to/project",
  "global_rules": {
    "storyboard_ratio": "9:16 vertical contact sheet",
    "video_ratio": "9:16",
    "duration_seconds": 15,
    "verify": [
      "generation success",
      "ffprobe duration/resolution",
      "contact-sheet visual QA"
    ]
  },
  "characters": {
    "wusong": {
      "status": "storyboard_confirmed",
      "storyboard": "/path/to/wusong_storyboard.png",
      "prompt": "/path/to/wusong_video_prompt.txt",
      "video": null,
      "notes": "16-panel close combat version approved."
    }
  }
}
```

这样可以避免关键生产信息只留在聊天记录里。

---

## 15. 最小生产 runbook

1. 选择人物和场景模块。
2. 编写分镜 prompt。
3. 生成 9:16 分镜 contact sheet。
4. 检查人物、动作、风格和安全性。
5. 获取用户确认。
6. 编写分镜转视频 prompt。
7. 提交参考图视频生成。
8. 轮询到 success 并下载 MP4。
9. 运行 `ffprobe`。
10. 创建视觉 QA contact sheet。
11. 确认没有网格、文字、logo、血腥、额外角色。
12. 交付视频。
13. 更新项目状态。

---

## 16. 生产哲学

安装成功 ≠ 生产成功。

写完 prompt ≠ 生成成功。

提交任务 ≠ 视频成功。

只有经过验证的 runtime 输出才算数。
