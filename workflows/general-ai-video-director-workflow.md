# General AI Video Director Workflow

Version: 0.1.0
Status: production-tested
Primary use case: reliably turning a video idea into a closed-loop deliverable: concept → script → anchor images / storyboard → video generation → post-production → QA → delivery.

Chinese version: `general-ai-video-director-workflow.zh-CN.md`

## 1. What this workflow is for

Use this workflow for most AI-video production projects:

- narrative shorts, character transformation clips, 15-second ads
- product explainers, B2B SaaS videos, app UI demos
- papers, X articles, and technical essays turned into narrated explainer videos
- multi-character video series
- vintage trading cards, nostalgic illustrations, or old print-style activation
- projects that require AI image generation, AI video generation, and local post-production

This is not just a prompt library. It is a production discipline: define intent and visual anchors first, reduce rework with verifiable intermediate artifacts, then judge completion by actual runtime output and visual QA.

---

## 2. Non-negotiable production principles

### 2.1 Ship executable artifacts, not vague process talk

Default deliverables:

1. creative brief
2. consistency bible
3. reference-image / storyboard prompts
4. video prompts
5. generation commands and QA checklist

Do not stop at “here is what we could do next.” Every step should produce something copyable, executable, and verifiable.

### 2.2 Continue autonomously when the user delegates

When the user says “just start,” “continue,” “drive this yourself,” or “don’t stop,” keep moving through the milestones.

Pause only when:

- the next step publishes externally, deletes/overwrites work, or clearly spends meaningful credits
- critical source material is missing
- a creative variable is genuinely unclear and continuing would likely cause rework
- the user explicitly asked to review first

### 2.3 Create anchor images or storyboards before video

The default workflow is not direct text-to-video.

Recommended sequence:

```text
Creative brief → consistency bible → anchor image / storyboard → review or self-check → video generation → download verification → post-production → final QA
```

Skip human review only when the user explicitly waives it.

### 2.4 A written prompt is not a generated asset

Status reports must distinguish:

- “prompt drafted”
- “anchor image generated”
- “video job submitted”
- “video downloaded and verified with ffprobe”

Never call a video complete just because a job was submitted.

### 2.5 Avoid readable generated text inside images and video

Image and video models frequently create broken Chinese glyphs, fake UI text, and random subtitles.

Stable strategy:

- reference images / storyboards: `no readable text, no subtitles, no logo, no watermark`
- product names, subtitles, selling points, logos: add in post-production
- UI demos: use abstract UI blocks or real screenshots; do not ask the model to invent readable Chinese labels

---

## 3. Tool responsibilities

### 3.1 Image model: decides what the world looks like

Use a high-fidelity image model for:

- character design sheets
- front / side / back turnarounds
- product hero images
- app / UI screenshots
- ordered storyboards
- 3x3, 3x4, or 4x4 contact sheets

The image stage should lock character, costume, props, scene, palette, composition, and action chain.

### 3.2 Video model: decides how the world moves

Use the video model for:

- camera movement
- action rhythm
- continuous pose change from A to B
- transitions between shots
- subtle expressions, cloth, hair, particles, and depth-of-field motion

Do not rely on the video model to invent character identity, product UI, or spatial relationships from scratch.

### 3.3 HTML / CSS motion: controls exact text and UI

Prefer deterministic HTML/CSS/HyperFrames-style motion when the core requirement is:

- accurate Chinese copy
- product-launch style videos
- brand UI aesthetics
- app interface demos
- card-based information motion
- information pages for technical explainer videos

Use AI video generation only for real-world shots, characters, complex scenes, or cinematic atmosphere.

### 3.4 ffmpeg / local post-production: controls the final artifact

Local post-production owns:

- concatenation
- captions, titles, logos, and lower thirds
- voiceover / sound-effect mixing
- resolution, bitrate, and aspect-ratio normalization
- contact-sheet frame sampling
- ffprobe stream verification

---

## 4. Entry decision tree

### 4.1 First classify the video type

| Type | Recommended path |
| --- | --- |
| Character / narrative / action short | character sheet → storyboard → Seedance / Dreamina |
| Product / packaging / logo | hero image → camera movement, stable subject → post-produced text |
| App / UI demo | UI screenshot / HTML motion first; video generation only when useful |
| Technical article / paper / X article | distillation → voiceover script → information cards → TTS → ffmpeg |
| Multi-character series | validate one representative character MVP before scaling |
| Vintage card / old illustration | preserve source DNA first, then lightly animate |

### 4.2 Then choose the storyboard format

| Format | Best for | Notes |
| --- | --- | --- |
| 6 panels | 15-second narrative, transformation, emotional arc | establish → advance → turn → impact → result → resolution |
| 3x3 / 9 panels | OPs, music beats, showcase action | helps the model read a complete action direction in one image |
| 3x4 / 12 panels | chase, counterattack, complex combat | clearer action handoff; keep the prompt short and strict |
| 4x4 / 16 panels | multi-round attacks, dual events, complex physical causality | risk: model may treat it as collage; split into two 8-panel sheets if needed |
| Multiple keyframes | sequential story, lip-sync, product segments | each frame should change only one or two major variables |

### 4.3 Product / UI special rule

For products, packaging, logos, and app UI, prefer this constraint:

```text
keep the product/UI appearance completely unchanged,
camera movement only,
no rotation,
no deformation,
no random text,
no readable fake UI labels
```

Start with a 3-5 second test to check whether the subject deforms. Extend only after the subject is stable.

---

## 5. Standard delivery sequence

### 5.1 Creative brief

Capture at least:

- topic
- style reference
- duration
- aspect ratio
- voiceover / subtitles / sound effects
- review expectations

If the user already gave most of this, organize it and proceed instead of asking mechanical follow-up questions.

### 5.2 Consistency bible

For character or world-heavy projects, define:

- protagonist visual anchor
- supporting character / antagonist anchor
- core prop anchor
- core setting anchor
- master style words
- negative constraints

### 5.3 Anchor images / storyboards

Recommended outputs:

- character-driven: character turnaround or canonical portrait before storyboards
- product-driven: product hero image or UI screenshot before video shots
- narrative short: 6-panel storyboard or multiple ordered keyframes
- strong action: choose 3x3 / 3x4 / 4x4 by complexity

Manage storyboards in temporal order:

```text
01_establishing.png
02_advance.png
03_action.png
04_reaction.png
05_turning_point.png
06_resolution.png
```

### 5.4 Storyboard Review Board

When the user needs to review, reorder, revise, or select direction, generate a local HTML Storyboard Review Board.

The board should include:

- shot cards
- clean image path
- shot description
- duration
- action
- camera movement
- risk notes
- keep / redo / undecided state
- final shot-list export area

Important: the images uploaded to the video model should still be clean images with no text. The HTML board is for human decisions.

### 5.5 Video prompts

A video prompt must include:

- each asset’s role
- temporal order or time slices
- camera movement
- emotional / action progression
- consistency constraints
- no text / watermark / logo
- ending frame or stopping behavior

Example pattern:

```text
Use @image1 as the character reference and @image2-@image6 as the ordered storyboard.
Follow the sequence strictly from @image2 to @image6 as one continuous scene.
No time jump, no character reset, no costume change.
Slow cinematic push-in, controlled handheld camera, shallow depth of field.
No readable text, no subtitles, no watermark, no logo.
```

### 5.6 Generation submission

Recommended first pass:

- fast lane
- 720p
- 5-10 seconds
- A/B variants for each segment
- validate direction before chasing final quality

Example command:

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

### 5.7 Download and runtime verification

A generation is complete only after:

1. `query_result` returns success
2. the MP4 is downloaded locally
3. `ffprobe` verifies format, duration, resolution, and streams
4. sampled frames pass visual QA
5. if voiceover or sound effects are required, the MP4 truly contains an audio stream

Example:

```bash
ffprobe -v error \
  -show_entries format=duration \
  -show_entries stream=codec_type,width,height \
  -of default=noprint_wrappers=1 output.mp4

ffmpeg -i output.mp4 -vf "fps=1,scale=240:-1,tile=5x3" contact-sheet.jpg
```

---

## 6. Common scenario workflows

### 6.1 Character / narrative short

```text
One-sentence story
→ character design / turnaround
→ 6-panel storyboard
→ Review Board
→ A/B video generation
→ sampled-frame QA
→ select / rerun / concatenate
```

Key rules:

- every panel has a narrative job
- adjacent panels change only one or two variables
- lock face, costume, weapon, and key light
- action needs physical causality; avoid static pasted figures

### 6.2 Product explainer

```text
Reference video / product material
→ extract structure: pain → product name → core capability → system integration → data loop → value close
→ clean no-text storyboard
→ short video test
→ local Chinese copy overlay via PIL / HTML / ffmpeg
→ contact-sheet QA
```

Key rules:

- do not ask the model to generate Chinese selling-point text
- use abstract UI blocks or real screenshots
- move the camera, keep the subject stable
- add captions and logos in post-production

### 6.3 Paper / article / X longform explainer

```text
Extract source text
→ distill 3-5 core ideas
→ Chinese voiceover script
→ information pages / visual cards
→ TTS
→ ffmpeg assembly
→ subtitles / contact sheet / ffprobe
```

Key rules:

- content accuracy beats visual flourish
- page text must be locally rendered
- start with a publishable version under about 3-5 minutes

### 6.4 Multi-character series

```text
Choose one representative character MVP
→ lock visual language
→ generate the first test video
→ add voice / sound / post-production
→ review the template
→ scale to the rest of the cast
```

Key rules:

- do not generate the whole cast in parallel before the method is validated
- scale only after one character closes the loop
- reuse anchors, shot templates, and QA standards

### 6.5 Vintage physical card / old illustration activation

```text
Analyze the source DNA
→ create a master image that still feels like the original card
→ subtle reveal / card awakening
→ slight departure from the flat plane
→ post-produce labels, sticker effects, and aged-print details
```

Key rules:

- preserve face shape, body pose, title-card system, print palette, and worn-card texture
- do not immediately turn it into modern guochao or game-style explosion art
- first review asks only: is it the same character, same visual system, and does it feel like the original card came alive?

---

## 7. Safety and fallback strategies

### 7.1 Real faces, celebrities, and IP risk

Do not directly upload storyboards containing real actors, celebrity likeness, casting references, or strong IP names to a video model.

Safer path:

1. redraw into original characters first
2. use non-realistic, non-celebrity, masked, helmeted, or illustrated styling
3. remove known character names and film IP names
4. if still blocked, move to anime / game / 3D illustration style

### 7.2 pre-TNS / content safety failure

Do not keep retrying the same prompt with tiny wording changes.

Fallback order:

1. lower character density
2. remove strong IP, minor-school, or real-person casting semantics
3. switch to one or two subjects
4. shorten to 5 seconds
5. use image2video or a fast model for an MVP
6. increase complexity gradually only after a successful generation

### 7.3 15-second single-shot failure

If a 15-second i2v / multimodal job fails:

1. split it into three 5-second beats: preparation / climax / resolution
2. generate the segments separately
3. concatenate with ffmpeg
4. sample frames to verify rhythm and continuity

### 7.4 Download failure after successful generation

`query_result --download_dir` may fail with `context deadline exceeded` even when the job succeeded.

Handle it by:

1. querying again without `--download_dir`
2. extracting `video_url`
3. downloading directly with `curl -L`
4. verifying with `file` and `ffprobe`

### 7.5 Concurrency limit

If you see `ExceedConcurrencyLimit`:

1. stop submitting parallel jobs
2. switch to serial execution
3. wait until current querying / generating jobs finish before submitting the next one

---

## 8. Final QA checklist

Before delivery, verify:

- [ ] video file exists locally
- [ ] `ffprobe` can read it
- [ ] duration is correct
- [ ] aspect ratio is correct
- [ ] audio stream presence matches the requirement
- [ ] no broken text, random subtitles, watermark, or logo
- [ ] character / product / UI consistency is acceptable
- [ ] contact sheet has no obvious visual defects
- [ ] concatenated segments have no black frames, stutters, or audio sync issues
- [ ] file size and format fit the delivery platform

---

## 9. Status-report format

Report facts only:

```text
Current stage: anchor image / first video pass / post-production / QA
Completed: explicitly say drafted / generated / downloaded / verified
Next step: one immediate action only
```

Example:

```text
Current stage: first video pass.
Completed: Segment 1 A/B has been submitted and both submit IDs are recorded.
Next step: wait for query_result success, download, then run ffprobe + contact sheet QA.
```

---

## 10. One-line summary

AI video production is not about writing one beautiful prompt. It is about breaking unstable generation into verifiable intermediate artifacts: anchors, storyboards, review boards, A/B generations, runtime downloads, ffprobe checks, contact sheets, and local post-production. Only a real file that exists and passes QA is complete.
