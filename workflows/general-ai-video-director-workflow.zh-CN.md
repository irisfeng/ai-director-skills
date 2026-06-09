# 通用 AI 视频导演工作流

版本：0.1.0
状态：生产实战版
主要用途：把一个视频想法稳定推进成“脚本 → 锚点图 / 分镜 → 视频生成 → 后期 → QA → 交付”的闭环产物。

语言版本：简体中文
英文版：`general-ai-video-director-workflow.md`

## 1. 这个工作流解决什么问题

这个工作流适用于多数 AI 视频创作项目：

- 剧情短片 / 角色转化 / 15 秒广告
- 产品介绍片 / B2B SaaS / App UI 演示
- 论文、X 长文、技术文章转中文解说视频
- 多角色系列短片
- 实体卡牌、怀旧插画、旧 IP 气质的轻活化
- 需要 AI 生图 + AI 视频 + 本地后期合成的完整项目

它不是“prompt 模板集合”，而是一套生产纪律：先定义意图和视觉锚点，再用可验证的中间产物降低返工，最后用 runtime 输出和抽帧 QA 判断是否真的完成。

---

## 2. 不可妥协的生产原则

### 2.1 先交付可执行产物，不讲空流程

默认直接产出：

1. 创意确认单
2. 一致性设定
3. 参考图 / 分镜提示词
4. 视频提示词
5. 生成命令与 QA 清单

不要只说“接下来可以怎么做”。每一步都要有可复制、可执行、可验收的东西。

### 2.2 用户放权后连续推进

当用户说“直接开干 / 自主推进 / 别停 / 继续这个项目”时，按里程碑推进，不要每一步都问确认。

但以下情况必须停下来：

- 下一步要公开发布、外发、删除、覆盖或明显烧额度
- 缺少关键素材
- 创意变量不清楚且继续做大概率返工
- 用户明确要求先 review

### 2.3 视频前先有锚点图或分镜

默认流程不是直接跑视频。

推荐顺序：

```text
创意确认 → 一致性圣经 → 锚点图 / 分镜图 → 用户或自检确认 → 视频生成 → 下载验收 → 后期 → 最终 QA
```

只有用户明确说“别等我确认，直接跑”，才跳过人工 review。

### 2.4 写完 prompt 不等于已生成

汇报状态必须说清楚：

- “已写完提示词”
- “已生成锚点图”
- “已提交视频任务”
- “视频已成功下载并通过 ffprobe”

不要把“任务提交成功”说成“视频完成”。

### 2.5 生成画面里尽量不要有可读文字

图像和视频模型容易生成乱码中文、伪 UI、伪字幕。

稳妥策略：

- 参考图 / 分镜图：`no readable text, no subtitles, no logo, no watermark`
- 产品名、字幕、卖点、Logo：后期用本地排版叠加
- 如果是 UI 演示，用抽象 UI 块和真实后期文字，不让模型凭空写中文

---

## 3. 工具分工

### 3.1 图像模型：负责“画什么”

高质量图像模型优先承担：

- 角色定妆图
- front / side / back 三视图
- 产品主视觉
- App / UI 截图
- 连续分镜图
- 3x3 / 3x4 / 4x4 contact sheet

要求：图像阶段锁住角色、服装、道具、场景、色调、构图和动作链。

### 3.2 视频模型：负责“怎么动”

视频模型优先承担：

- 运镜
- 动作节奏
- 角色从 A 姿态到 B 姿态的连续变化
- 镜头间衔接
- 轻微表情、布料、头发、粒子、景深变化

不要把“角色长什么样 / 产品 UI 是什么 / 场景关系是什么”丢给视频模型裸跑。

### 3.3 HTML / CSS 动效：负责精确文字和 UI

如果项目核心是：

- 准确中文文案
- 产品发布片
- 品牌 UI 风格
- App 界面演示
- 卡片式信息动效
- 技术解说视频的信息页

优先考虑 HTML/CSS/HyperFrames 这类确定性动效链路。AI 视频模型只用于真实镜头、角色场景、复杂运镜或氛围素材。

### 3.4 ffmpeg / 本地后期：负责最终可控性

本地后期负责：

- 拼接
- 字幕 / 标题 / Logo / 信息条
- 配音和音效合轨
- 分辨率、码率、比例统一
- contact sheet 抽帧 QA
- ffprobe 验证音视频流

---

## 4. 入口判断树

### 4.1 先判断视频类型

| 类型 | 推荐路径 |
| --- | --- |
| 角色 / 剧情 / 动作短片 | 角色定妆 → 分镜 → Seedance / Dreamina |
| 产品 / 包装 / Logo | 主视觉 → 相机动、主体稳 → 后期加字 |
| App / UI 演示 | UI 截图 / HTML 动效优先，必要时再视频化 |
| 技术文章 / 论文 / X 长文 | 内容提炼 → 口播脚本 → 信息页 / 图解 → TTS → ffmpeg |
| 系列短片 / 多角色 | 先单角色 MVP，跑通后复制模板 |
| 怀旧卡牌 / 旧插画 | 先保原图 DNA，再做轻活化 |

### 4.2 再判断分镜格式

| 分镜格式 | 适用场景 | 注意事项 |
| --- | --- | --- |
| 6 格 | 15 秒剧情、角色转化、情绪弧线 | 建立 → 推进 → 转折 → 爆点 → 结果 → 收束 |
| 3x3 / 9 格 | OP、音乐卡点、展示型动作 | 适合让模型一次读懂动作方向 |
| 3x4 / 12 格 | 追逐、反杀、复杂战斗 | 动作接力更清楚，但 prompt 要更短更硬 |
| 4x4 / 16 格 | 多轮攻防、双事件、复杂物理因果 | 风险是视频模型误读为 collage，必要时拆成 2 张 8 格 |
| 多张关键帧 | 连续剧情、口型对白、产品段落 | 每张只改变 1-2 个核心变量 |

### 4.3 产品 / UI 的特殊规则

产品、包装、Logo、App UI 要优先写：

```text
keep the product/UI appearance completely unchanged,
camera movement only,
no rotation,
no deformation,
no random text,
no readable fake UI labels
```

第一段先 3-5 秒验证主体是否变形，确认后再拉长。

---

## 5. 标准交付顺序

### 5.1 创意确认单

最少整理：

- 主题
- 风格参考
- 时长
- 比例
- 是否需要配音 / 字幕 / 音效
- 是否需要人工 review

用户已经给出大部分信息时，不要机械补问，直接整理并继续。

### 5.2 一致性圣经

角色或复杂世界观项目必须写：

- 主角外观锚点
- 配角 / 反派锚点
- 核心道具锚点
- 核心场景锚点
- 风格总控词
- 禁用项

### 5.3 锚点图 / 分镜图

推荐产物：

- 角色驱动：先三视图或标准定妆像，再做分镜
- 产品驱动：先主视觉 / UI 截图，再做视频化镜头
- 剧情短片：优先 6 格或多张连续关键帧
- 强动作：按复杂度选 3x3 / 3x4 / 4x4

分镜必须按时间顺序管理：

```text
01_establishing.png
02_advance.png
03_action.png
04_reaction.png
05_turning_point.png
06_resolution.png
```

### 5.4 Review Board

需要用户审片、排序、改稿或选择方向时，生成本地 HTML Storyboard Review Board。

Review Board 至少包含：

- 镜头卡片
- 干净图路径
- 镜头说明
- 时长
- 动作
- 运镜
- 风险
- 保留 / 重做 / 待定状态位
- 最终 shot list 导出区

注意：上传给视频模型的仍然是无文字干净分镜图。HTML board 是给人决策用。

### 5.5 视频提示词

视频 prompt 必须包含：

- 每个素材的职责
- 时间片或镜头顺序
- 运镜
- 情绪 / 动作推进
- 一致性约束
- 禁止文字 / 水印 / logo
- 停止或收束画面

示例结构：

```text
Use @image1 as the character reference and @image2-@image6 as the ordered storyboard.
Follow the sequence strictly from @image2 to @image6 as one continuous scene.
No time jump, no character reset, no costume change.
Slow cinematic push-in, controlled handheld camera, shallow depth of field.
No readable text, no subtitles, no watermark, no logo.
```

### 5.6 提交生成

第一轮推荐：

- 快速通道
- 720p
- 5-10 秒
- 每段 A/B 两版
- 先验证方向，不追求一次终稿

示例命令：

```bash
dreamina multimodal2video \
  --image 01_establishing.png \
  --image 02_advance.png \
  --image 03_action.png \
  --prompt "<video prompt>" \
  --model_version seedance2.0fast_vip \
  --ratio 9:16 \
  --duration 8 \
  --video_resolution 720p \
  --poll 300
```

### 5.7 下载与 runtime 验收

生成任务只有满足以下条件才算完成：

1. `query_result` 返回 success
2. MP4 已下载到本地
3. `ffprobe` 验证格式、时长、分辨率和音频流
4. 抽帧 contact sheet 可视检查通过
5. 若有音效 / 配音，确认 MP4 内确实存在音频流

示例：

```bash
ffprobe -v error \
  -show_entries format=duration \
  -show_entries stream=codec_type,width,height \
  -of default=noprint_wrappers=1 output.mp4

ffmpeg -i output.mp4 -vf "fps=1,scale=240:-1,tile=5x3" contact-sheet.jpg
```

---

## 6. 常见场景工作流

### 6.1 角色 / 剧情短片

```text
一句话故事
→ 角色定妆 / 三视图
→ 6 格故事板
→ Review Board
→ A/B 视频生成
→ 抽帧 QA
→ 选版 / 重跑 / 拼接
```

关键点：

- 每格承担明确叙事功能
- 相邻分镜只改 1-2 个变量
- 角色脸、服装、武器、主光方向锁死
- 动作要有物理因果，不要呆滞贴图

### 6.2 产品介绍片

```text
参考视频 / 产品资料
→ 拆结构：痛点 → 产品命名 → 核心能力 → 系统接入 → 数据闭环 → 价值收束
→ 无字干净分镜
→ 短段视频验证
→ PIL / HTML / ffmpeg 后期加中文卖点
→ contact sheet QA
```

关键点：

- 不让模型生成中文卖点文字
- UI 用抽象块或真实截图
- 镜头动，主体稳
- 字幕和 Logo 后期加

### 6.3 文章 / 论文 / X 长文转解说视频

```text
抓取正文
→ 提炼 3-5 个核心观点
→ 中文口播脚本
→ 信息页 / 图解卡片
→ TTS
→ ffmpeg 合成
→ 字幕 / contact sheet / ffprobe
```

关键点：

- 内容可信度优先于视觉花活
- 信息页文字必须本地排版
- 先做 3-5 分钟以内可发布版

### 6.4 多角色系列

```text
选择代表性角色 MVP
→ 锁定视觉语言
→ 生成首条测试视频
→ 声画合成
→ 复盘模板
→ 扩展到其他角色
```

关键点：

- 不要一开始全角色并行烧额度
- 单角色闭环跑通后再规模化
- 统一角色锚点、镜头模板、QA 标准

### 6.5 怀旧实体卡 / 旧插画活化

```text
拆参考物 DNA
→ 先生成“更像原卡本体”的母版
→ 轻微显影 / 卡面苏醒
→ 小幅脱离平面
→ 后期补字 / 贴纸 / 年代感
```

关键点：

- 保人物脸型、体态、题签系统、印刷色相、纸卡磨损感
- 不要一上来做现代国潮 / 游戏破壁爆裂
- 第一轮只看：是不是原卡那个人、那套视觉系统、像不像原卡活过来

---

## 7. 风控与降级策略

### 7.1 真人脸 / 名人 / IP 风险

不要直接上传含真人演员、明星脸、casting reference、强 IP 名称的 storyboard 给视频模型。

稳妥做法：

1. 先重绘成原创角色
2. 使用非写实、非明星相、遮脸 / 面具 / 头盔 / 插画化风格
3. 去掉知名角色名和影视 IP 名
4. 若仍不过审，改为动漫 / 游戏 / 3D 插画风格

### 7.2 pre-TNS / 内容安全失败

不要反复原 prompt 微调几个词硬顶。

处理顺序：

1. 降低人物密度
2. 去掉强 IP / 未成年校园 / 真人 casting 语义
3. 改成单主体或双主体
4. 缩短到 5 秒
5. 切 `image2video` 或 fast 模型做 MVP
6. 成功后再逐步抬复杂度

### 7.3 15 秒单条失败

如果 15 秒 i2v / multimodal 失败：

1. 拆成 3 个 5 秒 beat：准备 / 高潮 / 收束
2. 分段生成
3. ffmpeg 拼接
4. 抽帧确认三段节奏和角色一致性

### 7.4 下载失败但任务成功

`query_result --download_dir` 报 `context deadline exceeded` 不一定代表生成失败。

处理方式：

1. 不带 download_dir 再查一次
2. 找到 `video_url`
3. 用 `curl -L` 直链下载
4. 用 `file` / `ffprobe` 验证

### 7.5 并发超限

出现 `ExceedConcurrencyLimit`：

1. 停止并发提交
2. 改串行
3. 等当前 querying / generating 任务结束再提下一条

---

## 8. 最终 QA 清单

交付前必须检查：

- [ ] 视频文件真实存在
- [ ] `ffprobe` 能读取
- [ ] 时长正确
- [ ] 比例正确
- [ ] 有无音频流符合需求
- [ ] 无乱码、随机字幕、水印、Logo
- [ ] 角色 / 产品 / UI 一致性可接受
- [ ] 抽帧 contact sheet 没有明显穿帮
- [ ] 若是多段拼接，段落间无明显黑帧 / 卡顿 / 声画错位
- [ ] 若要交付到平台，文件大小和格式符合平台限制

---

## 9. 汇报格式

每次回音只说事实：

```text
当前阶段：锚点图 / 首轮视频 / 后期 / QA
已完成：明确说“已写完 / 已生成 / 已下载 / 已验证”
下一步：只写一个最近动作
```

示例：

```text
当前阶段：首轮视频。
已完成：Segment 1 A/B 已提交，两个 submit_id 已记录。
下一步：等 query_result 成功后下载并做 ffprobe + contact sheet。
```

---

## 10. 一句话总结

AI 视频工作流的核心不是“写一个漂亮 prompt”，而是把不可控生成拆成可验证的中间产物：锚点图、分镜、Review Board、A/B 生成、runtime 下载、ffprobe、contact sheet、后期合成。只有最终文件真实存在并通过 QA，才算完成。
