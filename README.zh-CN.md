# AI Director Skills

简体中文 | [English](README.md)

<p align="center">
  <img src="assets/readme-hero-banner.png" alt="AI Director Skills hero image" width="100%">
</p>

可复用的 AI 视频导演工作流、提示词模板与生产验收清单。

这个仓库把真实 AI 视频制作经验沉淀成开放、可版本化的 Markdown 工作流，方便人类创作者、AI agent 和自动化系统共同使用。

## 当前工作流

### 水浒暗黑东方 ARPG 视频工作流

这是一个“先分镜、后视频”的工作流，用于基于《水浒传》人物制作暗黑东方 AAA 动作 RPG 风格视频。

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

先分镜，确认方向，再跑视频。

必须验证 runtime 输出，不能把“任务提交成功”当成“视频生成成功”。

## 仓库结构

```text
README.md                                      # 英文项目入口
README.zh-CN.md                               # 中文项目入口
workflows/
  water-margin-arpg-video-workflow.md         # 英文工作流
  water-margin-arpg-video-workflow.zh-CN.md   # 中文工作流
```
