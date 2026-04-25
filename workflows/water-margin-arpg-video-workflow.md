# Water Margin Dark-Oriental ARPG Video Workflow

Version: 0.1.0
Status: draft / production-tested
Primary use case: 9:16 short-form cinematic AI videos for Water Margin characters

## 1. What this workflow is for

This workflow turns classical Water Margin characters into short cinematic videos with a dark-oriental AAA action-RPG visual language.

It is designed for characters such as:

- Wu Song / 武松
- Lin Chong / 林冲
- Pan Jinlian / 潘金莲
- Lu Zhishen / 鲁智深
- Yang Zhi / 杨志
- Other classical Chinese outlaw, martial, monk, strategist, and folk-hero archetypes

The intended output is usually:

- 9:16 vertical video
- 15 seconds
- cinematic 3D / high-end game trailer feel
- strong Chinese mythic atmosphere
- no readable text in generated frames
- storyboard approved before video generation

The workflow is not only a prompt template. It is a production discipline: concept → storyboard → confirmation → video → verification → QA.

---

## 2. Non-negotiable production rules

### 2.1 Storyboard before video

Always create a storyboard / anchor image first.

Do not jump directly into video generation unless the user explicitly waives review.

Recommended storyboard format:

- 9:16 vertical contact sheet
- 3x3 for simple entrance / power-up / single attack
- 3x4 or 12 panels for chase, ambush, or multi-beat conflict
- 4x4 or 16 panels for complex fight choreography such as Wu Song fighting the tiger

### 2.2 Use a strong image model for storyboards

For the current production standard, use GPT Image 2 or an equivalent high-fidelity image model for storyboards.

The storyboard must carry:

- character identity
- costume and prop continuity
- scene continuity
- action chain
- lighting direction
- visual tone

Do not use lower-quality text-to-image output as the main storyboard if it fails to preserve action readability.

### 2.3 Confirm storyboard before video

Send the storyboard image for review.

Only after confirmation should the video generation step begin.

### 2.4 Generated text is forbidden

Do not ask image/video models to generate Chinese titles, subtitles, UI labels, episode names, or readable text.

Generated text often becomes corrupted glyphs.

If text is needed, add it later in post-production.

### 2.5 Runtime verification is mandatory

Never declare success because a job was submitted.

A video is complete only after:

1. The generation job returns success.
2. The MP4 is downloaded locally.
3. `ffprobe` confirms duration, resolution, and streams.
4. Sampled frames pass visual QA.

---

## 3. Visual direction

### 3.1 Internal style reference

The intended feel is similar to a dark-oriental AAA action RPG: Chinese mythic realism, grounded martial weight, cinematic creature combat, ancient architecture, mountain terrain, shrine ruins, fog, dust, broken wood, and heavy physical materials.

When writing prompts for public APIs, avoid direct brand or IP names. Translate the direction into generic terms such as:

- original Chinese mythic AAA action RPG cinematic
- dark-oriental fantasy game cinematic
- ancient Chinese mythic realism
- high-end 3D cinematic concept art
- grounded martial creature combat

### 3.2 What the style is not

Avoid reducing every scene to generic black-night fantasy.

Also avoid:

- cyberpunk
- anime
- cartoon style
- flat illustration
- modern fantasy armor with no Chinese material culture
- random smoke and particles that hide the action
- excessive UI or readable text

### 3.3 Material and atmosphere vocabulary

Useful visual vocabulary:

- wet stone path
- twisted pine forest
- broken shrine stones
- ruined mountain temple silhouette
- mossy rocks
- wind-blown leaves
- dust shockwave
- splintered wood
- ochre dusk rim light
- cold blue-gray storm shadows
- volumetric haze
- cloth and hair physics
- heavy body weight
- shallow depth of field
- controlled camera movement

---

## 4. Scene module library

Use character personality to choose a scene. Do not default every character to the same night forest.

### 4.1 Mountain temple / wet green fog

Good for: Lu Zhishen, early Wu Song, Yang Zhi, Yan Qing

Elements:

- pine forest
- bamboo shadow
- mossy stone steps
- ruined temple gate
- incense smoke
- creek or cave entrance

Palette:

- cold green
- wet gray
- dim gold incense light
- small red embers

### 4.2 Yellow-sand frontier / wind-eroded dusk

Good for: Yang Zhi, exile-era Lin Chong, Suo Chao

Elements:

- yellow earth slope
- sandstorm
- ruined fort
- broken flags
- old relay station
- eroded stone lions

Palette:

- ochre yellow
- rust red
- bone white
- low-angle sunset

### 4.3 Snow ridge monastery / cold white austerity

Good for: Lin Chong, Lu Junyi, Guan Sheng

Elements:

- snow mountain
- frozen lake
- pagoda forest
- temple gate
- prayer flags
- frozen bridge
- gold interior lamp glow

Palette:

- blue white
- black rock
- dark gold
- small red accents

### 4.4 Poison village / cave / purple ritual fog

Good for: Pan Jinlian, Sun Erniang, Gu Dasao, alternate Hu Sanniang

Elements:

- decayed village house
- cave wet stone
- spider silk
- poison fog
- green lamps
- Taoist talismans
- underground pool

Palette:

- purple
- ink black
- sick green
- dim yellow lantern light

### 4.5 Furnace valley / fire and iron chains

Good for: Li Kui, Lu Zhishen, Qin Ming, Huyan Zhuo

Elements:

- charred forest
- lava cracks
- iron chains
- furnace
- weapon workshop
- ash battlefield

Palette:

- crimson
- black gray
- molten gold
- smoke and ash

### 4.6 Cloud-sea Liangshan / mythic stronghold

Good for: Song Jiang, Chao Gai, Wu Yong, Gongsun Sheng, ensemble scenes

Elements:

- waterfall cave
- cloud sea
- stone bridge
- mountain stronghold platform
- banners
- ancient pines
- sunrise
- giant stone altar

Palette:

- jade green
- cloud white
- morning gold
- wet stone gray

---

## 5. Storyboard design rules

### 5.1 Contact sheet rules

A storyboard contact sheet should follow these rules:

- one image file
- 9:16 vertical
- clean grid
- no text
- no numbering
- no captions
- no logo
- no watermark
- no UI unless explicitly required
- same character, costume, location, and lighting direction
- every panel should advance the same continuous action

### 5.2 Action continuity

Each adjacent panel should change only one or two variables:

- camera distance
- camera angle
- action intensity
- particle intensity
- character position

Do not create nine unrelated moodboard images.

### 5.3 Contact points matter

For action scenes, physical contact is essential.

Use clear action beats:

- block
- dodge
- roll
- grab
- drag
- crash
- pin
- lock
- brace
- strike without gore
- tumble
- recover

For Wu Song fighting the tiger, do not make the hero merely push the tiger away. The sequence must show true close-range hand-to-beast combat.

---

## 6. Character action templates

### 6.1 Lin Chong

Recommended action chain:

1. spear dragging through snow
2. warrior raises his head
3. spear edge glows with cold energy
4. enemy shadows appear through smoke
5. explosive forward dash
6. sweeping spear strike
7. slow half-orbit close-up
8. ruined temple fire bursts behind him
9. spear planted into snow, heroic final pose

Recommended transition media:

- snow particles
- embers
- ink smoke
- torn cloak motion

### 6.2 Pan Jinlian

Recommended action chain:

1. silhouette behind curtain
2. side-face gaze
3. sleeve sweeps wine cup
4. lotus petals rise
5. steps out from screen
6. hairpin blade revealed
7. sleeve-shadow rotation
8. tiger-like shadow pressure behind her
9. final pose by window or lantern

Recommended transition media:

- incense fog
- lotus petals
- red lantern light
- sleeve motion

### 6.3 Wu Song

Simple 9-panel chain:

1. wine gourd rolls onto wet stone
2. drunken steps up the ridge
3. eyes clear as danger approaches
4. tiger shadow circles through forest
5. tiger lunges out
6. hero dodges and counters
7. hero grabs the tiger at close range
8. dust and leaves explode around both bodies
9. final defiant pose under dusk or moonlight

Complex 16-panel chain:

1. wine gourd or bowl hits wet stone, wine splashes
2. hero walks up Jingyang ridge at dusk
3. hero turns his head, drunken haze clears
4. tiger paw crushes bark in foreground
5. tiger lunges out of brush
6. hero side-rolls under the pounce
7. tiger tail sweeps stones across the path
8. hero grabs tiger neck fur and is dragged
9. both crash through a dead pine trunk
10. hero vaults onto tiger back
11. tiger rolls, both tumble through dust and leaves
12. hero locks tiger neck and braces against jaw
13. ground cracks, wine gourd rolls back into frame
14. hero pins tiger shoulder with non-gory elbow/knee pressure
15. tiger crouches low, exhausted and wary; hero rises
16. hero stands on ridge as tiger recedes into fog

Recommended transition media:

- wine droplets
- dust
- falling leaves
- broken bark
- tiger shadow
- cold dusk light

---

## 7. Wu Song 16-panel storyboard prompt

Use this when the goal is “Wu Song fighting the tiger in true close-range combat”.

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

## 8. Storyboard-to-video prompt pattern

After a storyboard is approved, use it as sequential inspiration, not as a literal visible collage.

Core line:

```text
@image1 is a vertical storyboard reference. Use it only as sequential visual inspiration, not as a visible collage. Do not animate the grid, do not show panel borders. Convert the storyboard into one continuous cinematic scene.
```

Then define:

1. Subject continuity
2. Scene continuity
3. Time-coded motion plan
4. Camera language
5. Transition media
6. Negative constraints

---

## 9. Wu Song 16-panel video prompt

Use this prompt after the 16-panel Wu Song storyboard is approved.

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

## 10. Blood, violence, and review safety

For AI video generation, explicit gore is high risk and often fails review.

Avoid prompt words like:

- blood
- bloody wound
- gore
- kill
- smashed skull
- broken bones
- dismemberment
- tiger bleeding
- brutal death

Use non-gory impact substitutes:

- dust explosion
- stone cracks
- splintered bark
- claws dig grooves into stone
- heavy body impact
- exhausted tiger crouches low
- tiger shadow recedes into fog
- warrior stands defiant

This still communicates victory and force without triggering gore or animal-cruelty filters.

---

## 11. Example Dreamina / Seedance command

Reference-image video generation:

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

Then poll:

```bash
dreamina query_result \
  --submit_id=<submit_id> \
  --download_dir /path/to/output_dir
```

Important: a submitted job is not a finished video. Keep polling until `gen_status` is `success` and an MP4 exists locally.

---

## 12. Verification checklist

### 12.1 Technical verification

Run:

```bash
ffprobe -v error \
  -show_entries format=duration:stream=index,codec_type,codec_name,width,height,r_frame_rate \
  -of json output.mp4
```

Expected for standard output:

- duration: around 15 seconds
- video stream exists
- resolution: 720x1280 or other requested 9:16 size
- audio stream exists if the generator provides audio or the project requires sound

### 12.2 Visual QA contact sheet

Create sampled frames:

```bash
mkdir -p qa
ffmpeg -y -i output.mp4 \
  -vf "fps=1/3,scale=180:-1,tile=5x1" \
  -frames:v 1 -update 1 qa/contact.jpg
```

Check:

- no visible storyboard grid
- no panel borders
- no subtitles
- no logo
- no watermark
- no UI unless explicitly intended
- no unreadable generated text
- no extra main characters
- no severe face morphing
- no costume change
- no weapon deformation
- no gore
- action is readable
- final frame communicates the intended character

---

## 13. Common failure modes

### 13.1 The video animates the storyboard grid

Fix with stronger wording:

```text
Use the storyboard only as sequential visual inspiration, not as a visible collage. Do not show the grid. Do not show panel borders. Create one continuous scene.
```

### 13.2 The fight is too weak

Add explicit contact beats:

```text
The fight must show true close-range combat: dodge, roll, grab, drag, crash, mount, tumble, lock, pin. Do not make the hero merely push the tiger away.
```

### 13.3 The model creates multiple tigers or extra warriors

Add:

```text
One human hero and one tiger only. No extra warriors, no multiple tigers, no additional main characters.
```

### 13.4 The scene suddenly changes

Add continuity constraints:

```text
Same location, same costume, same face, same tiger, same lighting direction. No sudden scene change.
```

### 13.5 The output fails review

Remove explicit gore, killing, brand names, celebrity likeness, readable text, and strong IP references.

Replace with generic style language and non-gory impact cues.

---

## 14. Project state file recommendation

For a multi-character series, keep project state in JSON:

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

This prevents important production details from being trapped inside chat history.

---

## 15. Minimal production runbook

1. Pick character and scene module.
2. Write storyboard prompt.
3. Generate 9:16 storyboard contact sheet.
4. Review storyboard for character, action, style, and safety.
5. Get confirmation.
6. Write storyboard-to-video prompt.
7. Submit reference-image video generation.
8. Poll until success and download MP4.
9. Run `ffprobe`.
10. Create visual QA contact sheet.
11. Confirm no grid/text/logo/gore/extra characters.
12. Deliver video.
13. Update project state.

---

## 16. Production philosophy

Installation success is not production success.

Prompt writing is not generation success.

Job submission is not video success.

Only verified runtime output counts.
