# AI Director Skills

简体中文 | [English](README.md)

<p align="center">
  <img src="assets/readme-hero-banner.png" alt="AI Director Skills hero image" width="100%">
</p>

可复用的 AI 视频导演工作流、提示词模板与生产验收清单。

这个仓库把真实 AI 视频制作经验沉淀成开放、可版本化的 Markdown 工作流，方便人类创作者、AI agent 和自动化系统共同使用。

## 当前工作流

### 通用 AI 视频导演工作流

这是主工作流，用于把一个 AI 视频想法稳定推进成已验证的交付物：创意确认 → 一致性圣经 → 锚点图 / 分镜 → 视频生成 → 后期 → QA。

文档：

- 中文版：[workflows/general-ai-video-director-workflow.zh-CN.md](workflows/general-ai-video-director-workflow.zh-CN.md)
- English：[workflows/general-ai-video-director-workflow.md](workflows/general-ai-video-director-workflow.md)

包含内容：

- 工具职责分工：图像模型、视频模型、HTML/CSS 动效、ffmpeg
- 剧情、产品、UI、文章解说、系列化、怀旧卡牌视频的入口判断树
- 分镜格式选择：6 格、3x3、3x4、4x4 或多张有序关键帧
- Storyboard Review Board 评审页规范
- Seedance / Dreamina 生成命令
- `ffprobe` 与抽帧 contact sheet runtime 验证
- IP、真人脸、pre-TNS、下载失败、并发超限等降级策略

### 水浒暗黑东方 ARPG 视频工作流

这是一个专项“先分镜、后视频”的工作流，用于基于《水浒传》人物制作暗黑东方 AAA 动作 RPG 风格视频。

文档：

- 中文版：[workflows/water-margin-arpg-video-workflow.zh-CN.md](workflows/water-margin-arpg-video-workflow.zh-CN.md)
- English：[workflows/water-margin-arpg-video-workflow.md](workflows/water-margin-arpg-video-workflow.md)

包含内容：

- 分镜优先的生产纪律
- 场景模块库
- 武松打虎 16 宫格近身搏斗分镜
- 分镜转视频 prompt 模式
- Seedance / Dreamina 生成命令
- 暴力与血腥内容的审核安全写法
- `ffprobe` 与抽帧 contact sheet QA 检查

## 核心原则

把不可控生成拆成可验证的中间产物：先分镜，确认方向，再跑视频；必须下载真实 MP4 并验证 runtime 输出，不能把“任务提交成功”当成“视频生成成功”。

## 仓库结构

```text
README.md                                       # 英文项目入口
README.zh-CN.md                                # 中文项目入口
workflows/
  general-ai-video-director-workflow.md         # 英文通用工作流
  general-ai-video-director-workflow.zh-CN.md   # 中文通用工作流
  water-margin-arpg-video-workflow.md           # 英文水浒专项工作流
  water-margin-arpg-video-workflow.zh-CN.md     # 中文水浒专项工作流
```
