# AI Director Skills

[简体中文](README.zh-CN.md) | English

<p align="center">
  <img src="assets/readme-hero-banner.png" alt="AI Director Skills hero image" width="100%">
</p>

Reusable AI-video director workflows, prompts, and production checklists.

This repository turns practical AI video production experience into open, versioned Markdown workflows that can be used by humans, agents, and automation systems.

## Current workflows

### General AI Video Director Workflow

The main production workflow for turning an AI-video idea into a verified deliverable: creative brief → consistency bible → anchor images / storyboard → video generation → post-production → QA.

Documents:

- English: [workflows/general-ai-video-director-workflow.md](workflows/general-ai-video-director-workflow.md)
- 简体中文: [workflows/general-ai-video-director-workflow.zh-CN.md](workflows/general-ai-video-director-workflow.zh-CN.md)

Includes:

- tool responsibility split: image model vs. video model vs. HTML/CSS motion vs. ffmpeg
- decision tree for narrative, product, UI, article explainer, series, and vintage-card videos
- storyboard format selection: 6-panel, 3x3, 3x4, 4x4, or ordered keyframes
- Storyboard Review Board guidance
- Seedance/Dreamina generation commands
- runtime verification with `ffprobe` and contact sheets
- safety and fallback strategies for IP, real faces, pre-TNS failures, download failures, and concurrency limits

### Water Margin Dark-Oriental ARPG Video Workflow

A specialized storyboard-first workflow for creating dark-oriental AAA action-RPG videos based on Water Margin characters.

Documents:

- English: [workflows/water-margin-arpg-video-workflow.md](workflows/water-margin-arpg-video-workflow.md)
- 简体中文: [workflows/water-margin-arpg-video-workflow.zh-CN.md](workflows/water-margin-arpg-video-workflow.zh-CN.md)

Includes:

- storyboard-first production discipline
- scene module library
- 16-panel Wu Song fight choreography
- storyboard-to-video prompt patterns
- Seedance/Dreamina generation commands
- review-safety guidance for violence and gore
- `ffprobe` and contact-sheet QA checks

## Core principle

Break unstable generation into verifiable intermediate artifacts. Storyboard first, confirm direction, generate video, download the real MP4, then verify runtime output before declaring success.

## Repository layout
```text
README.md                                       # English project entry
README.zh-CN.md                                # Chinese project entry
workflows/
  general-ai-video-director-workflow.md         # English general workflow
  general-ai-video-director-workflow.zh-CN.md   # Chinese general workflow
  water-margin-arpg-video-workflow.md           # English Water Margin workflow
  water-margin-arpg-video-workflow.zh-CN.md     # Chinese Water Margin workflow
```

