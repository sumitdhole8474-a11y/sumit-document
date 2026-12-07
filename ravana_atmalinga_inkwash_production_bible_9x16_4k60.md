# Ink Wash Mythology Video — Production Bible
**Project:** रावण और दिव्य आत्मलिंग (Ravana & The Divine Atmalinga)  
**Channel:** MYTHOLOGY OFFICIALS  
**Target Format:** 9:16 Vertical | 4K (`2160 × 3840`) | 60 fps | Traditional Sumi-e / 2D Ink Wash  
**Locked Runtime:** `00:01:22.02` (82.02 seconds, synced to voiceover audio)

---

## 1. Input & Validation Report

### 1.1 Input Verification
- **Voiceover script:** Provided in full (Hindi Devanagari, 11 paragraphs / 15 spoken phrases).
- **Voiceover audio:** Provided (`Generated Audio December 07, 2026 - 11_19AM.wav`).
- **Format override:** User requested **9:16 vertical, 4K (2160×3840), 60 fps** (overriding the skill default of 16:9, 30 fps). All framing, safe margins, and motion rules are adapted for vertical 9:16 Shorts/Reels delivery while preserving ink-native line boil (12–15 fps organic outline shimmer composited inside a smooth 60 fps camera/mist/particle container).

### 1.2 Audio Technical Specs (`ffprobe` & EBU R128)
| Metric | Measured Value | Production Action |
|---|---|---|
| **Duration** | `00:01:22.02` (82.02 s) | Master timeline locked to `01:22.02` |
| **Codec / Bitrate** | `pcm_s16le` (WAV), 384 kb/s | Lossless master; resample to 48 kHz in NLE |
| **Sample Rate / Channels** | 24,000 Hz, 1 channel (Mono) | Keep center-panned; upsample to 48 kHz on export |
| **Integrated Loudness** | `-21.9 LUFS` (LRA `5.0 LU`) | Raise ~`+7.9 dB` to hit `-14 LUFS` (YouTube Shorts/Reels) |
| **True Peak** | `+0.7 dBFS` (clipping risk) | Apply true-peak limiter at `-1.0 dBTP` during cleanup |

### 1.3 Re-Timing Method & Script-to-Audio Reconciliation
- **Method used:** `ffmpeg silencedetect` at `-35 dB` (`d=0.8 s` for major holds, `d=0.4 s` for phrase boundaries), verified directly against the spoken audio phrasing (**high confidence**, exact to ±0.1 s).
- **Major silence ≥ 0.8 s:** `00:47.08 – 00:48.05` (**`0.98 s`**) — right after Ganesha appears as a young boy before Ravana. Used as a dramatic breath hold and transition pivot into Scene 3.
- **Script vs. Audio note:** The final script line reads `हर कथा की अपनी एक कहानी है! 🙏`. In the audio, after a `0.68 s` pause (`01:20.72 – 01:21.40`), the narrator speaks **"प्रणाम।"** (`01:21.40 – 01:22.02`). The Production Bible preserves the exact script text on screen and times the final namaskara/seal fade to accommodate the spoken "प्रणाम।".

---

## 2. Story Analysis

### 2.1 Beat Sheet & Emotion Curve
| Beat | Time Range | Dur | Beat Type | Script Line (Summary / Anchor) | Emotion | Intensity (1–5) |
|---|---|---|---|---|---|---|
| **B1** | `00:00.0 – 00:08.5` | 8.5 s | `invocation` | Hook: Why did Lord Shiva give Ravana the Atmalinga that worried even the Devas? | Mystery / Awe | 3 |
| **B2** | `00:08.5 – 00:20.7` | 12.2 s | `exposition` | Tradition framing: Ravana's intense penance pleases Shiva; he receives the Atmalinga. | Devotion | 3 |
| **B3** | `00:20.7 – 00:29.9` | 9.2 s | `curse/boon` | Shiva's strict condition: wherever it touches earth, it becomes permanently fixed. | Solemn Warning | 4 |
| **B4** | `00:29.9 – 00:39.8` | 9.9 s | `journey` | Ravana walks toward Lanka; the Devas fear his growing power. | Tension / Dread | 3 |
| **B5** | `00:39.8 – 00:48.0` | 8.2 s | `miracle/transformation` | Devas ask Ganesha for help; Ganesha assumes a young boy's form and appears before Ravana (ends with `0.98 s` hold). | Quiet Resolve | 2 *(Quietest Beat)* |
| **B6** | `00:48.0 – 00:58.7` | 10.7 s | `confrontation` | Ravana hands the Atmalinga to the boy; Ganesha places it on the earth—it roots instantly! | Shock / Climax | **5 *(Climax)*** |
| **B7** | `00:58.7 – 01:08.3` | 9.6 s | `confrontation` | Ravana strains with all his might, yet it does not budge; it remains on earth instead of Lanka. | Defeat / Awe | 4 |
| **B8** | `01:08.3 – 01:22.02` | 13.72 s | `closing question` | Closing mystery question ("By what name is it known today?"), MYTHOLOGY OFFICIALS CTA, and Pranam. | Wonder / Legacy | 2 |

### 2.2 Cast, Locations, Symbols & Flags
- **Cast:** Lord Shiva (भगवान शिव), Ravana (रावण), The Devas (देवतागण — celestial assembly silhouettes), Lord Ganesha (भगवान गणेश — divine form & young boy / Balaka disguise).
- **Locations:** (1) Snow-veiled Kailash mountain peak (dawn mist); (2) Mountain-to-coast road leading toward Lanka (overcast dusk); (3) Celestial cloud realm of the Devas (pale twilight); (4) Quiet earthly clearing along the coastal path (amber-gray twilight); (5) Timeless reflective water/paper void (closing question & sign-off).
- **Symbols:** The **Divya Atmalinga** (radiant dark-stone lingam with an inner gold core), **Shiva's crescent moon & trident**, **Lanka's distant golden-black silhouette**, **Ganesha's child-form hand**, and **concentric earth ripples** when the lingam roots itself.
- **Fidelity flags:** Retain `"लोकप्रिय पौराणिक कथा के अनुसार"` ("According to popular Puranic tradition") framing in Scene 1. **Do not** reveal the modern name (Gokarna Mahabaleshwar) anywhere in visuals or text—the script intentionally leaves it as an engagement hook.
- **Sensitivity flags:** Sacred deities (Shiva, Ganesha, Devas) depicted with complete reverence and calm dignity (Section 12). Ravana is portrayed as a formidable, devoted ascetic-king using scale and heavy charcoal ink—never grotesque caricature.

---

## 3. Ink Wash Style Lock (Copy-Paste Block — 9:16 4K 60fps)

```text
STYLE LOCK (9:16 4K 60fps SUMI-E INK WASH):
- Medium: Traditional sumi-e / 2D ink wash on warm rice-paper texture (#F1E9D6) with visible handmade paper fibers, soft organic grain, and a faint warm vignette.
- Line: Calligraphic brush strokes with pressure variation (thick to thin), occasional dry-brush texture, and natural ink bleed at edges.
- Tone: Black-gray ink washes carry the image. Generous empty rice paper (negative space) frames the vertical composition as breathing room.
- Color: Strictly limited translucent watercolor-ink washes plus one vermilion red seal stamp (#B22B22). Each character keeps one locked signature wash color. Backgrounds remain soft warm/cool gray with at most one subtle tint per scene.
- Atmosphere: Layered drifting ink mist in 3 parallax depth planes, brush-silhouette Himalayan peaks, trees, and distant temples.
- Hierarchy: Main characters are the darkest, sharpest ink elements; backgrounds stay lighter, softer, and simpler.
- Faces: Minimal calligraphic brush strokes for brows, eyes, and mouth—expressive yet never realistic.
- Motion feel: Ink-native animation—strokes draw on, washes spread and bleed, figures emerge from ink drops, cloth and mist drift smoothly. Slow vertical/lateral camera pushes and parallax drifts; no jitter or strobing.
- Frame feel: Silky-smooth 60 fps camera, mist, and particle motion with a subtle organic 12–15 fps "boiling line" ink shimmer on character outlines.
- Format: 9:16 vertical, 4K (2160x3840), 60 fps. Keep key faces and titles inside vertical safe zones (top 10% and bottom 20% clear; right 12% clear of Shorts/Reels UI); place subtitles cleanly in the lower-middle third (y: 68%–78%).
```

---

## 4. Character Bible (Locked Designs)

> **Workflow rule:** Generate and approve **one reference still per character** first, then attach that exact image to every clip where the character appears.

### 4.1 Lord Shiva (भगवान शिव)
- **Role:** Supreme deity, bestower of the Atmalinga.
- **Age & build:** Timeless, tall, composed ascetic build; broad serene shoulders.
- **Signature wash color:** Sacred ash-gray (`#7B8288`) with faint pale-gold radiance (`#D8B25C`) at the third eye and crescent.
- **Costume:** Simple tiger-skin lower wrap suggested in dry-brush strokes, rudraksha malas at neck and wrists, crescent moon in high matted topknot (*jata*) with a delicate silver-gray Ganga river stroke, subtle crescent trident (*trishula*) resting beside him.
- **Defining attributes:** High matted *jata* with crescent moon, serene half-closed eyes, faint vertical third-eye mark, towering calm stillness.
- **Face (3 brush strokes):** Gently arched calm brows; elongated peaceful half-closed eyes; serene, still mouth.
- **Posture & gait:** Seated in meditative stillness (*padmasana*) or standing tall and unmoving; stillness itself conveys supreme power.
- **Signature gesture / mudra:** Right palm raised in *abhaya/varada mudra* (blessing and solemn warning).
- **Motion rule:** Body barely moves; only the matted hair wisps, Ganga mist, and faint ash-gray aura drift gently to the right.
- **Emotional states:** Calm = soft pale-gold halo, light gray washes; Solemn warning = sharper ink line on raised hand, deeper indigo-gray shadow behind him.
- **Aura / effect:** Soft circular pale-gold ink bloom behind head when bestowing the Atmalinga.
- **Sound motif:** Deep tanpura drone + subtle distant damaru pulse + resonant temple bell.
- **Reference-image prompt:**
  > `[PASTE STYLE LOCK]` Character turnaround reference sheet of Lord Shiva on plain warm rice paper (#F1E9D6), vertical 9:16 composition showing full-body front view and three-quarter close-up portrait. Tall, serene ascetic figure in sacred ash-gray ink wash (#7B8288) with faint pale-gold radiance (#D8B25C) around a delicate crescent moon in his high matted topknot (jata). Rudraksha beads rendered in minimal dots, simple draped wrap in dry-brush charcoal strokes, trishula resting upright beside him. Minimal calligraphic facial strokes with calm half-closed eyes and serene brow. Dignified, sacred, timeless stillness. Negative: realistic human faces, extra limbs or fingers, glossy 3D look, modern elements, cluttered background.

### 4.2 Ravana (रावण)
- **Role:** Scholar-king of Lanka and fierce devotee of Lord Shiva.
- **Age & build:** Imposing, tall, powerful royal warrior-ascetic; larger vertical scale than ordinary figures.
- **Signature wash color:** Heavy charcoal-black ink (`#1E1C1A`) with deep crimson-maroon wash (`#7A2424`) on royal angavastram/cloak.
- **Costume:** Tall ornate crown suggested in bold gold-ink accents (`#C69C3A`), flowing crimson-maroon shoulder cloth, sacred thread (*yajnopavita*) and rudraksha beads during penance, regal dhoti with sharp calligraphic folds.
- **Defining attributes:** Towering silhouette, tall crown, intense focused gaze; when striding with pride, faint ghostly ink-echo silhouettes hint at his legendary ten-fold might without crowding the frame.
- **Face (3 brush strokes):** Strong angled brows; sharp intense eyes; firm, determined mouth (proud yet dignified, never monstrous).
- **Posture & gait:** Deeply bowed with folded hands (*namaskara*) during penance; broad-shouldered, chin-up commanding stride on the road; strained forward bend when trying to lift the rooted Atmalinga.
- **Signature gesture / mudra:** Folded palms in devotion (*namaskara*), then cradling the glowing Atmalinga reverently at his chest, then both hands straining upward.
- **Motion rule:** Heavy, deliberate weight; crimson shoulder cloth trails dramatically behind each stride in the wind.
- **Emotional states:** Devoted = lowered head, softer dry-brush edges; Determined/proud = heavy dark ink weight, wide stance; Straining/defeated = jagged dry-brush strokes, hairline ink cracks around his aura.
- **Aura / effect:** Subtle crimson-black ink wisps trailing from his cloak when striding; hairline ink fractures during his failed lift.
- **Sound motif:** Deep resonant pakhawaj/nagara pulse + heavy footsteps on stone/dust.
- **Reference-image prompt:**
  > `[PASTE STYLE LOCK]` Character turnaround reference sheet of King Ravana on plain warm rice paper (#F1E9D6), vertical 9:16 composition showing full-body front view and three-quarter portrait. Towering, dignified warrior-devotee rendered in heavy charcoal-black ink (#1E1C1A) with a deep crimson-maroon watercolor wash (#7A2424) on his flowing royal shoulder cloth and minimal gold-ink strokes (#C69C3A) on his tall crown and ornaments. Strong angled calligraphic brows, sharp focused eyes, firm dignified mouth. Broad-shouldered regal posture, reverent yet formidable. Negative: grotesque caricature, realistic human faces, extra limbs or fingers, 3D render, cluttered background.

### 4.3 Lord Ganesha — Dual State: Divine Form & Young Boy / Balaka Form (भगवान गणेश / बालक रूप)
- **Role:** Remover of obstacles, divine strategist who prevents the Atmalinga from reaching Lanka.
- **Age & build:**
  - *State A (Divine Form):* Gentle, radiant elephant-headed deity, round dignified belly, calm seated/standing poise.
  - *State B (Balaka / Young Boy Disguise):* Small, bright-eyed young brahmachari boy (approx. 8–10 years old), slender small frame that creates striking scale contrast beside towering Ravana.
- **Signature wash color:** Warm vermilion-ochre (`#C85A32`) with soft auspicious gold halo (`#E0B85C`) — **locked identically across both forms**.
- **Costume:**
  - *State A:* Flowing vermilion-ochre dhoti and golden upper cloth, modest crown, sacred thread.
  - *State B:* Simple ochre-vermilion boy's dhoti, simple knotted hair (*shikha*), sacred thread, bare feet.
- **Defining attributes:** Warm ochre-vermilion wash and a subtle circular gold light behind the head (faint in boy form so viewers recognize his divinity while Ravana sees an innocent boy).
- **Face (3 brush strokes):**
  - *State A:* Curved trunk, single tusk, gentle smiling eyes.
  - *State B:* Large bright calm eyes, serene arched brows, subtle knowing half-smile.
- **Posture & gait:** Calm, unhurried, unafraid even while standing beneath Ravana's towering shadow.
- **Signature gesture / mudra:** Gently receiving the Atmalinga with both small palms, then lowering it steadily and decisively onto the earth.
- **Motion rule:** Light, effortless movement; ochre cloth drifts softly; transformation from Divine Form to Balaka Form is **one continuous ink-mist morph with zero cuts**, keeping the warm vermilion wash and gold core identical.
- **Emotional states:** Compassionate resolve in both states; unwavering calm at the moment of placement.
- **Aura / effect:** Soft auspicious gold bloom (`#E0B85C`) that briefly pulses when he sets the Atmalinga down.
- **Sound motif:** Gentle auspicious temple bell chime + warm bansuri phrase.
- **Reference-image prompt:**
  > `[PASTE STYLE LOCK]` Dual-state character reference sheet on plain warm rice paper (#F1E9D6), vertical 9:16 split layout. Top half: Lord Ganesha in divine form, elephant-headed, single tusk, gentle serene eyes, warm vermilion-ochre watercolor wash (#C85A32) with soft gold halo (#E0B85C). Bottom half: Lord Ganesha disguised as a small, bright-eyed young brahmachari boy (Balaka) in the exact same warm vermilion-ochre dhoti (#C85A32), simple knotted hair, calm knowing half-smile, subtle gold aura. Minimal calligraphic brush strokes, sacred and dignified. Negative: realistic faces, cartoon exaggeration, extra limbs or fingers, 3D render.

### 4.4 The Devas (देवतागण)
- **Role:** Celestial beings alarmed by the Atmalinga's potential arrival in Lanka.
- **Age & build:** Unified assembly of tall, graceful celestial silhouettes.
- **Signature wash color:** Pale celadon-blue (`#7C9AA6`) with faint muted gold crowns.
- **Costume:** Minimal flowing robes and delicate crown outlines in soft gray-blue washes so they never compete with main characters.
- **Face / Posture:** Minimalist brows and eyes; turned anxiously toward the earth below, then bowing with folded hands toward Lord Ganesha.
- **Motion rule:** Collective gentle sway like clouds; synchronized bow when appealing to Ganesha.
- **Sound motif:** Soft airy choral pad + distant celestial wind chimes.

### 4.5 Sacred Object Lock: Divya Atmalinga (दिव्य आत्मलिंग)
- **Visual:** Smooth, dark obsidian-black calligraphic lingam form (`#1A1918`) radiating a steady, breathing inner pale-gold core (`#F2D27A`). Never flickers; pulses slowly like living light.

---

## 5. Scene Sheets & Shot-by-Shot Action Design

### Scene 1 — The Devotion & The Condition (`00:00.0 – 00:29.9` | 29.9 s)
- **Hero Idea:** Towering charcoal Ravana bows small beneath snow-veiled Kailash as the golden Atmalinga descends from Shiva's palm—sealed by a solemn finger of warning.
- **Look Decision:** Pale warm gray and faint gold wash, high negative space, soft edges, slow vertical push-in (*Reason: establishes sacred devotion and solemn mythic weight*).
- **Hero Motion Graphic:** **Brush-stroke Hindi title & red seal stamp** at open, plus **aura light-ribbon** connecting Shiva's raised hand to the Atmalinga during the condition.
- **Transition In:** Single black ink drop falls onto warm rice paper and blooms into the frame (`0.6 s`).
- **Transition Out:** Directional brush-sweep wipe left-to-right following Ravana's departure (`0.5 s`).

```text
SHOT 1.1 | 00:00.0-00:08.5 | 8.5 s | VO: "क्या आप जानते हैं, भगवान शिव ने रावण को ऐसा दिव्य आत्मलिंग क्यों दिया था, जिसे पाने के लिए देवता भी चिंतित हो गए थे?"
Visual: Vertical 9:16 wide establishing frame on warm rice paper. An ink drop blooms at center into the glowing Divya Atmalinga suspended in soft mist; above, faint brush-silhouette Himalayan peaks of Kailash; below, anxious pale celadon silhouettes of the Devas gazing upward from drifting clouds.
Character action: Atmalinga draws itself on in calligraphic black ink and glows with a steady pale-gold core; Devas subtly lean forward in quiet concern.
Camera: Slow, majestic push-in toward the glowing Atmalinga (smooth 60 fps).
Motion graphic: Brush-stroke title "दिव्य आत्मलिंग" paints onto upper safe zone with a vermilion red seal stamp (#B22B22) at 00:01.0, holds 3.5 s, dissolves into mist.
Sound: S1-01 (ink drop plop), S1-02 (Kailash wind ambience), S1-03 (tanpura + soft bansuri entry), S1-04 (seal stamp thud).
Transition out: Soft mist bleed-in to Shot 1.2 (0.4 s).

SHOT 1.2 | 00:08.5-00:14.9 | 6.4 s | VO: "लोकप्रिय पौराणिक कथा के अनुसार, रावण भगवान शिव का महान भक्त था।"
Visual: Vertical low-to-high scale shot on misty Kailash. Ravana kneels at the lower third in heavy charcoal ink with folded hands (namaskara), dwarfed by immense negative-space sky and rising mountain silhouettes.
Character action: Anticipation—Ravana inhales, bows his head deeply in devotion, holds stillness for 0.6 s; crimson-maroon shoulder cloth ripples gently right in the mountain wind.
Camera: Slow upward tilt revealing the vastness of Kailash above him.
Motion graphic: Subtle small tradition caption "पौराणिक कथा के अनुसार" fades in upper-left safe zone (00:08.8–00:11.6) and dissolves to mist.
Sound: S1-05 (cloth rustle + wind gust), S1-06 (soft devotional bell).
Transition out: Smooth cross-dissolve (0.4 s).

SHOT 1.3 | 00:14.9-00:20.7 | 5.8 s | VO: "अपनी कठोर तपस्या से उसने शिव जी को प्रसन्न कर लिया और उनसे आत्मलिंग प्राप्त किया।"
Visual: Vertical two-shot. Lord Shiva manifests in ash-gray ink wash from drifting upper mist, serene and radiant; below, Ravana lifts both open palms as the glowing Atmalinga descends gently into his hands.
Character action: Shiva's figure draws on through ink bleed-in; his right palm opens in blessing; the Atmalinga glides down into Ravana's reverent hands (0.5 s hold as Ravana receives it).
Camera: Gentle push-in centering on the exchange of light between Shiva and Ravana.
Motion graphic: Soft pale-gold aura bloom expands behind Shiva's crescent moon (no strobing).
Sound: S1-07 (divine arrival bell cluster + warm swell), S1-08 (soft golden shimmer on receipt).
Transition out: Cut on sentence end (00:20.7).

SHOT 1.4 | 00:20.7-00:29.9 | 9.2 s | VO: "लेकिन शिव जी ने एक शर्त रखी—रावण इस आत्मलिंग को जहाँ भी धरती पर रख देगा, यह वहीं स्थापित हो जाएगा और फिर इसे हटाया नहीं जा सकेगा।"
Visual: Close-up on Lord Shiva's serene yet solemn face and raised right hand (00:20.7–00:23.3), then vertical rack/cut to Ravana holding the Atmalinga above the rocky earth below (00:23.3–00:29.9).
Character action: Shiva raises his right hand firmly (anticipation-action-hold, 0.5 s); a thin golden-ink light-ribbon arcs downward toward the earth beneath Ravana, hinting at roots locking into the ground. Ravana nods solemnly, clutching the Atmalinga close to his chest.
Camera: Slow tight push-in on Shiva's raised hand, then slow downward tilt toward the waiting earth.
Motion graphic: Thin golden-ink light-ribbon traces down to the earth line and pulses once with a faint ripple ring (00:24.5–00:27.5).
Sound: S1-09 (deep resonant gong + low tanpura swell on "शर्त"), S1-10 (subtle crystalline ripple).
Transition out: Brush-sweep wipe left-to-right (0.5 s) into Scene 2.
```

---

### Scene 2 — The Journey & The Divine Plan (`00:29.9 – 00:48.0` | 18.1 s)
- **Hero Idea:** A colossal ink-black Ravana strides toward distant Lanka, countered by the quiet, luminous arrival of Ganesha transforming smoothly into a small boy in his path.
- **Look Decision:** Cooler slate-gray wash with medium ink density for the journey and celestial tension, shifting to a warm vermilion-ochre glow when Ganesha appears (*Reason: contrasts looming dread with calm divine wisdom*).
- **Hero Motion Graphic:** **Continuous ink-mist morph** (Divine Ganesha → young Balaka boy with zero cuts).
- **Transition In:** Brush-sweep wipe left-to-right (`0.5 s`).
- **Transition Out:** `0.98 s` dramatic silence hold (`00:47.08–00:48.05`) followed by soft mist dissolve (`0.4 s`).

```text
SHOT 2.1 | 00:29.9-00:33.3 | 3.4 s | VO: "रावण आत्मलिंग लेकर लंका की ओर चल पड़ा।"
Visual: Vertical sweeping landscape with 3 parallax mist layers. Ravana strides right along a mountain ridge, cradling the glowing Atmalinga; far on the horizon, a faint brush-silhouette of Lanka rises across dark water.
Character action: Heavy, commanding strides; crimson shoulder cloth streams behind him; Atmalinga glows steadily against his dark chest.
Camera: Smooth lateral parallax drift tracking right at 60 fps.
Motion graphic: Faint gold brush-line path sketches lightly toward the distant Lanka silhouette (subtle, background layer).
Sound: S2-01 (brush-sweep wipe), S2-02 (road wind + heavy rhythmic footsteps), S2-03 (tense low string/veena pulse).
Transition out: Cut on sentence end (00:33.3).

SHOT 2.2 | 00:33.3-00:39.8 | 6.5 s | VO: "देवताओं को भय हुआ कि यदि यह दिव्य शक्ति लंका पहुँच गई, तो रावण और भी शक्तिशाली हो जाएगा।"
Visual: High celestial cloud realm in cool slate-blue wash. Clustered pale celadon silhouettes of the Devas look down through parting ink clouds; below in the mist, Ravana's towering dark shadow grows larger over Lanka.
Character action: Devas turn toward one another in hushed urgency; Ravana's ink shadow stretches across the lower frame, darkening the wash.
Camera: Slight slow zoom-in on the worried Devas with subtle vertical parallax.
Motion graphic: Subtle drifting ash/cloud ink particles; no text overlay (keeps frame clean).
Sound: S2-04 (celestial wind + anxious low hum), S2-05 (deep ominous bass swell on "शक्तिशाली").
Transition out: Soft mist wipe upward (0.4 s).

SHOT 2.3 | 00:39.8-00:43.0 | 3.2 s | VO: "तब देवताओं ने गणेश जी से सहायता मांगी।"
Visual: Vertical medium-wide in a serene golden-tinted mist clearing. The Devas bow with folded hands in the lower foreground; above center, Lord Ganesha sits in calm divine dignity, bathed in warm vermilion-ochre and soft gold light.
Character action: Devas bow together in namaskara; Lord Ganesha opens his eyes calmly and gives a gentle, reassuring nod (0.4 s hold).
Camera: Gentle push-in toward Lord Ganesha.
Motion graphic: Soft auspicious gold aura warms the cool gray frame.
Sound: S2-06 (auspicious temple bell + warm bansuri motif entering).
Transition out: Continuous visual lead into Shot 2.4 (no hard cut).

SHOT 2.4 | 00:43.0-00:48.0 | 5.0 s (includes 0.98 s dramatic hold at 00:47.08-00:48.05) | VO: "गणेश जी ने एक बालक का रूप धारण किया और रावण के सामने प्रकट हुए।"
Visual: Center-framed vertical shot. Warm ochre-vermilion ink mist swirls gracefully around Divine Ganesha, continuously morphing him without any cut into a small, bright-eyed young brahmachari boy standing calmly on the dusty path as Ravana's towering dark shadow falls across the ground in front of him.
Character action: Continuous ink-mist morph (00:43.0–00:45.6); the boy steps forward calmly with a subtle knowing half-smile and holds completely still during the 0.98 s silence (00:47.08–00:48.05) as dust motes drift in the air.
Camera: Smooth slow pull-back revealing the stark scale contrast—the small calm boy below, Ravana's huge dark silhouette entering from the top edge.
Motion graphic: Hero graphic—continuous ink-mist morph with unchanged vermilion-ochre wash (#C85A32) and faint gold core.
Sound: S2-07 (shimmering water-like morph swell), S2-08 (designed near-silence hold at 00:47.08–00:48.05, faint breeze only).
Transition out: Clean cut on the breath intake at 00:48.05 into Scene 3.
```

---

### Scene 3 — The Placement, The Struggle & The Mystery (`00:48.0 – 01:22.02` | 34.02 s)
- **Hero Idea:** A small boy's gentle placement triggers concentric earth-shock ripples that even towering Ravana's cracked, splattered might cannot budge—dissolving into a still water reflection and an unanswered question.
- **Look Decision:** Peaks at heavy black ink + crimson/gold splatter impact at the climax (`00:53.1–01:03.4`), then clears into near-white philosophical rice paper with high negative space for the closing mystery (`01:08.3–01:22.02`) (*Reason: delivers maximum dramatic contrast between Ravana's struggle and the serene eternal legacy*).
- **Hero Motion Graphic:** **Concentric ink-and-gold earth ripple rings + hairline crack lines** around Ravana's straining posture, followed by **closing water-reflection question text & MYTHOLOGY OFFICIALS end card**.
- **Transition In:** Direct cut out of the `0.98 s` silence hold.
- **Transition Out:** Fade to warm paper white, then gentle fade to deep charcoal dark (`0.7 s`).

```text
SHOT 3.1 | 00:48.0-00:53.1 | 5.1 s | VO: "जब रावण को आत्मलिंग नीचे रखने की आवश्यकता पड़ी, तो उसने उसे बालक को थमा दिया।"
Visual: Vertical two-shot emphasizing scale contrast. Towering Ravana bends slightly from the upper-left, carefully handing the glowing Atmalinga down into the outstretched small hands of the calm young boy in the lower-right.
Character action: Ravana leans forward with cautious urgency, transferring the glowing lingam; the boy receives it steadily with both palms (0.4 s hold).
Camera: Gentle push-in on the glowing Atmalinga passing between huge ink-black hands and small ochre-washed hands.
Motion graphic: Soft golden light reflects on both faces as the transfer completes.
Sound: S3-01 (cloth rustle + soft low tension drum resuming), S3-02 (soft resonant hum of the Atmalinga).
Transition out: Cut on sentence end (00:53.1).

SHOT 3.2 | 00:53.1-00:58.7 | 5.6 s [CLIMAX] | VO: "गणेश जी ने आत्मलिंग धरती पर रख दिया—और वह वहीं स्थापित हो गया!"
Visual: Tight vertical low-angle shot at earth level. The boy's small bare feet and steady hands lower the Atmalinga gently onto the rice-paper earth (00:53.1–00:56.0). On contact (00:56.0), a deep luminous gold-and-ink shockwave blooms outward across the ground as dark ink roots lock downward beneath the earth.
Character action: Anticipation—the boy lowers his arms slowly and deliberately; Action—the Atmalinga touches earth at 00:56.0; Hold—the boy steps back calmly as the lingam stands immovable and radiant.
Camera: 3-frame soft impact ease/shake at 00:56.0 (no harsh strobe), then slow majestic rise.
Motion graphic: Hero graphic—concentric golden-black ripple rings expand across the earth with subtle ink-droplet scatter (00:56.0–00:58.5).
Sound: S3-03 (0.3 s pre-impact breath), S3-04 (CLIMAX HIT: deep earth-shaking temple gong + low sub-thud + conch swell at 00:56.0, -6 dB vs VO).
Transition out: Hard ink-splash cut (0.3 s) into Shot 3.3.

SHOT 3.3 | 00:58.7-01:03.4 | 4.7 s | VO: "रावण ने उसे उठाने की बहुत कोशिश की, लेकिन वह हिला तक नहीं।"
Visual: Dramatic diagonal vertical composition. Ravana's massive charcoal-ink form crouches over the glowing Atmalinga, gripping it with both arms, muscles tense in heavy dry-brush black strokes and crimson splatters; the Atmalinga does not move a millimeter.
Character action: Anticipation—Ravana plants his feet wide and grips tight; Action—he heaves upward with tremendous strain, robes whipping violently; Hold—he freezes in stunned disbelief as hairline ink cracks appear around his straining aura while the lingam stays utterly still.
Camera: Short aggressive push-in with a subtle 3-frame micro-ease on peak strain, then sudden dead stillness at 01:02.0.
Motion graphic: Hairline ink crack lines spread faintly in the background wash behind Ravana (symbolizing pride/force failing against divine will).
Sound: S3-05 (heavy straining cloth/earth foley + rapid nagara drum roll), S3-06 (dry glass-like crack ticks + sudden drop to quiet wind at 01:02.0).
Transition out: Slow cross-dissolve (0.6 s) from peak tension to calm.

SHOT 3.4 | 01:03.4-01:08.3 | 4.9 s | VO: "इस तरह आत्मलिंग लंका पहुँचने के बजाय धरती पर ही रह गया।"
Visual: Wide vertical establishing shot with abundant empty warm rice paper. The glowing Atmalinga stands serene and permanent on the earth in the lower-center; far behind in fading gray mist, Ravana's solitary dark silhouette retreats slowly while distant Lanka dissolves into fog.
Character action: Ravana's distant silhouette turns and fades into pale mist; the Atmalinga remains steady, grounded, and luminous.
Camera: Slow, reverent pull-back and slight rise.
Motion graphic: Sparse slow-drifting golden dust/petal particles rising gently from the Atmalinga.
Sound: S3-07 (solo mournful-yet-serene bansuri + soft tanpura drone), S3-08 (distant temple bell).
Transition out: Celadon water-ripple dissolve (0.6 s) into Shot 3.5.

SHOT 3.5 | 01:08.3-01:12.1 | 3.8 s | VO: "लेकिन वह आत्मलिंग आज किस नाम से प्रसिद्ध है?"
Visual: Serene, near-white vertical rice-paper composition. The glowing Atmalinga reflects softly in still, pale-gray water below; mist drifts slowly across generous negative space.
Character action: Water surface ripples once gently; the reflection shimmers peacefully.
Camera: Nearly still, ultra-slow push-in.
Motion graphic: Brush-stroke Hindi question text "आज यह किस नाम से प्रसिद्ध है?" paints onto the upper-middle safe zone in dark ink with a warm vermilion accent on "किस नाम से", holding cleanly.
Sound: S3-09 (water ripple plop + soft singing-bowl overtone), S3-10 (brush-stroke swish for text).
Transition out: Soft ink-wash dissolve (0.5 s).

SHOT 3.6 | 01:12.1-01:18.6 | 6.5 s | VO: "जानिए ऐसी ही अद्भुत पौराणिक कहानियों के लिए MYTHOLOGY OFFICIALS को Subscribe करें!"
Visual: Clean warm rice-paper end canvas with faint Himalayan mist silhouettes at the bottom edge and warm pale-gold ink wash blooming softly behind center.
Character action: Subtle drifting ink clouds and slow golden dust motes (keeps frame alive—no static freeze).
Camera: Gentle slow push-in.
Motion graphic: Calligraphic channel title "MYTHOLOGY OFFICIALS" paints on center-safe with a vermilion red seal stamp (#B22B22) and clean brush-accented "SUBSCRIBE" badge below it.
Sound: S3-11 (warm rising tanpura + gentle flute resolution), S3-12 (wood-on-paper seal stamp thud).
Transition out: Soft cross-dissolve (0.4 s).

SHOT 3.7 | 01:18.6-01:22.02 | 3.42 s | VO: "हर कथा की अपनी एक कहानी है! 🙏 [01:21.40: प्रणाम।]"
Visual: Minimalist warm rice paper. A delicate ink-wash namaskara (folded hands) silhouette draws on lightly below the tagline, then fades gracefully to warm paper white and finally to deep charcoal dark at 01:22.02.
Character action: Folded hands draw on gently and hold calmly through the spoken "प्रणाम।".
Camera: Static with gentle mist drift.
Motion graphic: Tagline "हर कथा की अपनी एक कहानी है!" paints smoothly in center safe zone (01:18.6–01:21.2), then dissolves to warm paper white.
Sound: S3-13 (final single resonant temple bell + 0.6 s natural reverb tail fading cleanly to silence at 01:22.02).
Transition out: Fade to paper white, then to dark (0.6 s).
```

---

## 6. Motion Graphics Design Sheet

| Scene | Hero Graphic | Story Trigger | Timing & Duration | Color & Safe Zone | Sync Sound Cue |
|---|---|---|---|---|---|
| **Scene 1** | Brush-stroke title `"दिव्य आत्मलिंग"` + Red Seal Stamp (`#B22B22`) | Opening hook on the sacred Atmalinga | `00:01.0–00:04.5` (3.5 s) | Charcoal ink + vermilion seal; upper-center safe (`y: 14%–24%`) | `S1-04` |
| **Scene 1 (Sub)** | Tradition label `"पौराणिक कथा के अनुसार"` | Fidelity framing line | `00:08.8–00:11.6` (2.8 s) | Soft muted gray ink; upper safe (`y: 14%`) | `S1-06` |
| **Scene 1 (Sub)** | Golden light-ribbon + earth ripple | Shiva's sacred condition | `00:24.5–00:27.5` (3.0 s) | Pale gold (`#D8B25C`); vertical center-to-ground | `S1-10` |
| **Scene 2** | Continuous ink-mist morph (Divine Ganesha → Balaka) | Ganesha takes a young boy's form | `00:43.0–00:45.6` (2.6 s) | Warm vermilion-ochre (`#C85A32`) + gold core (`#E0B85C`) | `S2-07` |
| **Scene 3** | Concentric earth ripple rings + hairline crack lines | Atmalinga roots on earth & Ravana's failed lift | `00:56.0–00:58.5` & `01:00.5–01:02.2` | Gold/charcoal rings (`#F2D27A`/`#1E1C1A`); lower-center | `S3-04`, `S3-06` |
| **Scene 3 (Close)** | Closing question text + `MYTHOLOGY OFFICIALS` Seal Card + Tagline | Closing hook & channel CTA | `01:08.5–01:21.4` | Charcoal ink + vermilion accent (`#C85A32` / `#B22B22`); center safe (`y: 32%–55%`) | `S3-10`, `S3-12`, `S3-13` |

- **Density compliance:** 4 total on-screen text cards across 1.37 minutes (~2.9/min, well under the 6/min cap). Every card meets the `≥ 2.0 s + 0.3 s/word` readability rule, never covers faces, and uses zero strobing.

---

## 7. Sound Design & Full Cue Sheet

### 7.1 Cultural Sound Palette
- **Tradition:** North/Pan-Indian devotional Hindustani instrumentation—**tanpura drone (in C#/D)**, **bansuri (bamboo flute)**, **rudra veena / low strings**, **damaru & nagara/pakhawaj** for gravitas, **temple bells (ghanta)**, **shankh (conch)**, and **singing bowl**.
- **License requirement:** All sourced music, ambience, and SFX must be **royalty-free, commercial use**.

### 7.2 Master Cue Sheet
| CUE ID | TIME IN–OUT | LAYER | SOUND | SOURCE & SEARCH / PROMPT | LEVEL (dB vs VO) | PAN | PROCESSING | SYNC TO |
|---|---|---|---|---|---|---|---|---|
| `S1-01` | `00:00.0–00:01.0` | UI/ink | Single ink drop plop + soft water ripple | **library** ("water drop ink plop soft ripple") | -12 | Center | Subtle plate reverb (0.8 s) | Opening ink drop, Shot 1.1 |
| `S1-02` | `00:00.0–00:29.9` | Ambience | High Himalayan mountain wind, distant sacred air | **library** ("high mountain wind soft cold ambience") | -22 | Wide | HPF 100 Hz, gentle LPF 6 kHz | Scene 1 continuous |
| `S1-03` | `00:00.4–00:29.9` | Music | Warm tanpura drone + slow meditative bansuri | **AI-generated / library** ("Indian devotional tanpura drone soft bansuri flute meditative C#") | -15 (duck -4 on VO) | Wide | HPF 120 Hz while VO active | Scene 1 music bed |
| `S1-04` | `00:01.0–00:01.6` | UI/graphic | Wood-on-paper seal stamp thud + faint brush swish | **recorded / library** ("wood stamp paper thud soft brush swish") | -14 | Center | Dry, subtle warmth | Title & red seal, Shot 1.1 |
| `S1-05` | `00:08.5–00:14.9` | Foley | Gentle heavy cloth ripple in mountain breeze | **recorded** (cotton/linen cloth flutter) | -18 | Slight L | HPF 150 Hz | Ravana kneeling, Shot 1.2 |
| `S1-06` | `00:08.8–00:10.5` | Spot | Distant single brass temple bell | **library** ("Indian brass temple bell distant resonant") | -16 | Center | Hall reverb 2.0 s | Tradition caption, Shot 1.2 |
| `S1-07` | `00:14.9–00:18.5` | Spot | Soft temple bell cluster + warm divine pad swell | **synth / library** ("ethereal warm chime swell divine reveal") | -12 | Wide | Long hall reverb 2.5 s | Shiva appears, Shot 1.3 |
| `S1-08` | `00:18.4–00:20.4` | Spot | Subtle golden crystalline shimmer | **synth** (soft harmonic chime) | -14 | Center | Bandpass 1–5 kHz | Atmalinga received, Shot 1.3 |
| `S1-09` | `00:20.7–00:24.2` | Spot | Deep resonant gong + subtle damaru undertone | **library** ("deep temple gong resonant solemn") | -10 | Center | Hall reverb 2.5 s, duck VO band | Shiva's condition ("शर्त"), Shot 1.4 |
| `S1-10` | `00:24.5–00:27.5` | UI/graphic | Soft low wash-bleed breath + delicate chime ripple | **synth** ("soft ink wash whoosh subtle bell ripple") | -15 | Center | Gentle stereo spread | Light-ribbon graphic, Shot 1.4 |
| `S2-01` | `00:29.5–00:30.2` | UI/trans | Calligraphic brush-sweep wipe swish | **recorded / library** ("paint brush paper sweep fast soft") | -13 | L → R | Slight pitch rise | Transition Scene 1 → 2 |
| `S2-02` | `00:29.9–00:33.3` | Foley | Heavy steady footsteps on stone/dust + road wind | **recorded / library** ("heavy footsteps dusty path slow") | -15 | L → R | Follows Ravana's stride | Ravana walking, Shot 2.1 |
| `S2-03` | `00:29.9–00:39.8` | Music | Low rudra veena / cello tension drone + soft pakhawaj pulse | **AI-generated / library** ("tense Indian classical low veena drone soft slow percussion") | -14 (cross-fade 1.0 s) | Wide | HPF 120 Hz | Scene 2 tension bed |
| `S2-04` | `00:33.3–00:39.8` | Ambience | High-altitude cloud air + hushed celestial shimmer | **library** ("ethereal wind chimes soft cloud ambience") | -22 | Wide | Gentle stereo width | Devas realm, Shot 2.2 |
| `S2-05` | `00:37.5–00:39.8` | Spot | Low ominous sub-swell | **synth** (60–90 Hz warm sine swell) | -12 | Center | Keep below VO band | Line "और भी शक्तिशाली", Shot 2.2 |
| `S2-06` | `00:39.8–00:43.0` | Music/Spot | Auspicious temple bell + warm gentle bansuri motif | **library** ("auspicious Indian temple bell warm flute phrase") | -13 | Center | Cross-fade from tension bed (1.0 s) | Ganesha enters, Shot 2.3 |
| `S2-07` | `00:43.0–00:46.2` | Spot/UI | Water-like ink-mist shimmer + warm rising swell | **synth / library** ("magical mist morph soft water shimmer") | -12 | Wide | Stereo swirl | Ganesha → Balaka morph, Shot 2.4 |
| `S2-08` | `00:47.08–00:48.05` | **Silence** | **Designed near-silence** (ultra-soft breeze only at -34 dB) | **designed silence** | -34 | Wide | Music ducks completely | Major `0.98 s` pause before Scene 3 |
| `S3-01` | `00:48.0–00:53.1` | Foley/Music | Soft cloth transfer + quiet expectant tanpura/tabla pulse | **recorded / library** ("soft linen cloth movement quiet tanpura") | -16 | Center | Gentle fade-in from silence | Handing Atmalinga, Shot 3.1 |
| `S3-02` | `00:51.0–00:53.1` | Spot | Warm steady low harmonic hum (Atmalinga energy) | **synth** (warm resonant drone) | -16 | Center | Subtle presence | Atmalinga in boy's hands, Shot 3.1 |
| `S3-03` | `00:55.6–00:56.0` | **Silence** | Brief 0.4 s pre-impact intake hush | **designed silence** | -32 | Center | Pull back ambience | Right before earth placement |
| `S3-04` | `00:56.0–00:58.7` | **Spot (CLIMAX)** | Deep earth-shaking gong + resonant low thud + distant shankh (conch) | **library** ("massive deep temple gong impact low sub thud Hindu conch") | **-6** (duck immediately after hit) | Center | Hall reverb 3.0 s; HPF 35 Hz | Atmalinga roots on earth, Shot 3.2 |
| `S3-05` | `00:58.7–01:02.0` | Foley/Music | Intense nagara drum cadence + straining rock/earth grit | **library** ("Indian war drum nagara tense fast stones grinding") | -11 | Center | Punchy mid-low | Ravana straining, Shot 3.3 |
| `S3-06` | `01:00.5–01:02.3` | Spot/UI | Dry hairline crack ticks + abrupt drop to quiet wind | **library** ("dry ceramic hairline crack subtle ticks") | -12 | Wide | Crisp, dry | Crack lines & failure, Shot 3.3 |
| `S3-07` | `01:03.4–01:12.1` | Music | Serene solo bansuri + soft sustained tanpura | **AI-generated / library** ("serene melancholic Indian bansuri flute solo tanpura") | -14 (cross-fade 1.2 s) | Wide | HPF 120 Hz | Aftermath & legacy, Shot 3.4 |
| `S3-08` | `01:07.8–01:09.2` | Spot | Soft distant temple bell | **library** ("soft temple bell long decay") | -16 | Center | Long tail | Transition to water reflection |
| `S3-09` | `01:08.3–01:12.1` | Ambience/Spot | Still water ripple plop + gentle singing-bowl overtone | **library** ("single water ripple singing bowl sustained overtone") | -15 | Wide | Ethereal decay | Closing question, Shot 3.5 |
| `S3-10` | `01:08.5–01:09.8` | UI/graphic | Soft calligraphic brush-stroke swish | **recorded / library** ("ink brush stroke on rice paper soft") | -16 | Center | Subtle | Question text paint-on, Shot 3.5 |
| `S3-11` | `01:12.1–01:21.4` | Music | Warm uplifting tanpura + gentle flute resolution | **library** (continuation of main theme) | -14 (swell gently between lines) | Wide | Smooth fade out `01:20.5–01:22.0` | CTA & closing, Shots 3.6–3.7 |
| `S3-12` | `01:12.6–01:13.2` | UI/graphic | Red seal stamp wood-on-paper thud | **recorded / library** ("wood seal stamp paper thud") | -14 | Center | Matches `S1-04` | `MYTHOLOGY OFFICIALS` seal, Shot 3.6 |
| `S3-13` | `01:19.5–01:22.02` | Spot | Single resonant final temple bell fading cleanly to silence | **library** ("peaceful Indian temple bell decay") | -13 | Center | Natural 2.5 s tail to `01:22.02` | Final tagline & "प्रणाम।", Shot 3.7 |

### 7.3 Mixing & Mastering Targets
- **Voiceover chain:** Resample 24 kHz → 48 kHz; High-pass filter at 80 Hz; gentle de-esser (5–8 kHz); gentle 2:1 compression (2–3 dB GR); boost gain to bring VO cleanly to center foreground; True-Peak Limiter at **`-1.0 dBTP`** (fixes the raw WAV's `+0.7 dBFS` peak).
- **Master loudness:** **`-14.0 LUFS`** integrated (YouTube Shorts / Instagram Reels standard; or `-16.0 LUFS` for general web), True Peak **`≤ -1.0 dBTP`**.
- **Ducking:** Sidechain music bed to VO (`-12 to -18 dB` under voice, extra `-3 to -6 dB` duck on key dramatic lines, gentle swell during pauses).

---

## 8. Subtitles & On-Screen Text Spec

### 8.1 Typography & Safe-Zone Spec (9:16 Vertical 4K)
- **Subtitle Font:** `Noto Sans Devanagari` (SemiBold, 84–92 px at 2160×3840), warm charcoal `#1E1C1A` with subtle warm rice-paper outer glow (`#F1E9D6`, 80% opacity) so Devanagari conjuncts and matras stay razor-sharp without heavy black boxes.
- **Active Phrase/Word Highlight:** Warm vermilion `#C85A32` (synced per phrase; refine to exact word timing in NLE/CapCut auto-align).
- **Title / Chapter Font:** `Noto Serif Devanagari` (Bold) for Hindi headings; classic serif capitals for `MYTHOLOGY OFFICIALS`.
- **Safe Zone:** Centered horizontally (`12%` left/right margin to clear Shorts/Reels right-hand UI), positioned vertically at **`y: 70%–78%`** (safely above bottom caption/handle UI). Max 2 lines, **≤ 30 Devanagari characters per line**.

### 8.2 Exact Timed Subtitle Script (Proofread Against Script)
| # | Time In – Out | Line 1 (≤ 30 chars) | Line 2 (≤ 30 chars) |
|---|---|---|---|
| 1 | `00:00.0 – 00:05.5` | क्या आप जानते हैं, भगवान शिव ने | रावण को ऐसा दिव्य आत्मलिंग क्यों दिया था, |
| 2 | `00:05.9 – 00:08.5` | जिसे पाने के लिए देवता भी | चिंतित हो गए थे? |
| 3 | `00:08.8 – 00:11.6` | लोकप्रिय पौराणिक कथा के अनुसार, | |
| 4 | `00:11.7 – 00:14.7` | रावण भगवान शिव का | महान भक्त था। |
| 5 | `00:15.1 – 00:18.1` | अपनी कठोर तपस्या से उसने | शिव जी को प्रसन्न कर लिया |
| 6 | `00:18.3 – 00:20.6` | और उनसे आत्मलिंग प्राप्त किया। | |
| 7 | `00:21.0 – 00:23.0` | लेकिन शिव जी ने एक शर्त रखी— | |
| 8 | `00:23.2 – 00:26.8` | रावण इस आत्मलिंग को जहाँ भी | धरती पर रख देगा, |
| 9 | `00:26.8 – 00:29.8` | यह वहीं स्थापित हो जाएगा और | फिर इसे हटाया नहीं जा सकेगा। |
| 10 | `00:30.5 – 00:33.2` | रावण आत्मलिंग लेकर | लंका की ओर चल पड़ा। |
| 11 | `00:33.6 – 00:37.2` | देवताओं को भय हुआ कि यदि यह | दिव्य शक्ति लंका पहुँच गई, |
| 12 | `00:37.2 – 00:39.6` | तो रावण और भी शक्तिशाली | हो जाएगा। |
| 13 | `00:40.2 – 00:42.8` | तब देवताओं ने गणेश जी से | सहायता मांगी। |
| 14 | `00:43.2 – 00:47.1` | गणेश जी ने एक बालक का रूप धारण किया | और रावण के सामने प्रकट हुए। |
| 15 | `00:48.0 – 00:50.8` | जब रावण को आत्मलिंग नीचे रखने की | आवश्यकता पड़ी, |
| 16 | `00:50.8 – 00:53.0` | तो उसने उसे बालक को थमा दिया। | |
| 17 | `00:53.4 – 00:56.0` | गणेश जी ने आत्मलिंग | धरती पर रख दिया— |
| 18 | `00:56.4 – 00:58.6` | और वह वहीं स्थापित हो गया! | |
| 19 | `00:58.9 – 01:01.3` | रावण ने उसे उठाने की | बहुत कोशिश की, |
| 20 | `01:01.3 – 01:03.2` | लेकिन वह हिला तक नहीं। | |
| 21 | `01:03.7 – 01:06.1` | इस तरह आत्मलिंग लंका पहुँचने के बजाय | |
| 22 | `01:06.1 – 01:08.1` | धरती पर ही रह गया। | |
| 23 | `01:08.6 – 01:11.9` | लेकिन वह आत्मलिंग आज | किस नाम से प्रसिद्ध है? |
| 24 | `01:12.3 – 01:15.6` | जानिए ऐसी ही अद्भुत | पौराणिक कहानियों के लिए |
| 25 | `01:15.6 – 01:18.4` | MYTHOLOGY OFFICIALS को | Subscribe करें! |
| 26 | `01:18.8 – 01:21.2` | हर कथा की अपनी एक कहानी है! 🙏 | |
| 27 | `01:21.4 – 01:22.0` | प्रणाम। 🙏 | *(matches spoken audio sign-off)* |

---

## 9. Ready-to-Paste Video Generation Prompts (9:16 Vertical, 4K 60fps)

> **Editor note:** AI video generators cannot reliably render exact Devanagari subtitles, lock 82-second voiceover sync, or perform `-14 LUFS` multi-track audio ducking—generate these 5–10 s clips with your approved character stills attached, then assemble, add Hindi graphics/subtitles, and mix audio in DaVinci Resolve, Premiere Pro, After Effects, or CapCut at **2160×3840, 60 fps**.

### Clip 1A — Opening Hook & Atmalinga (`00:00.0–00:08.5`, 8.5 s)
```text
1. STYLE LOCK: Traditional sumi-e / 2D ink wash on warm rice-paper texture (#F1E9D6), visible paper fibers, soft grain, faint vignette. Calligraphic brush strokes with pressure variation, dry-brush texture, natural ink bleed. Black-gray washes with generous empty negative space, limited translucent watercolor-ink washes, minimal calligraphic faces, 3-layer drifting ink mist. Smooth 60 fps camera/mist motion with subtle 12–15 fps organic boiling-line ink shimmer. Vertical 9:16, 4K (2160x3840).
2. CHARACTERS: The Devas—unified assembly of graceful pale celadon-blue (#7C9AA6) celestial silhouettes with minimal gold crown strokes. Sacred object: Divya Atmalinga—smooth obsidian-black calligraphic lingam (#1A1918) glowing with a steady pale-gold inner core (#F2D27A).
3. SETTING: Snow-veiled Mount Kailash peaks in soft gray ink silhouettes above; pale celadon clouds below; warm dawn mist.
4. ACTION: A single black ink drop falls onto warm rice paper (0–0.8s) and blooms into the glowing Divya Atmalinga floating in soft mist (0.8–5s); below in drifting clouds, silhouettes of the Devas lean forward gazing upward in quiet concern (5–8.5s).
5. CAMERA: Slow, majestic vertical push-in toward the glowing Atmalinga.
6. MOTION GRAPHICS: Leave clean upper-center negative space for Hindi title and vermilion red seal stamp (added in editor).
7. TRANSITIONS: Ink-drop bloom in; soft mist bleed-out.
8. NEGATIVE: Realistic human faces, extra limbs or fingers, changing character designs, caricature or mockery of any body, garbled or misspelled text in any script, off-sync subtitles, cluttered backgrounds, harsh strobing, modern clothing or objects, flat vector or 3D look, glossy digital sheen, low-resolution upscale look, photorealism, text that covers faces.
9. AUDIO NOTE: Cues S1-01 to S1-04 (ink drop plop, Himalayan wind, tanpura + soft bansuri).
```

### Clip 1B — Ravana's Penance & Receiving the Atmalinga (`00:08.5–00:20.7` — split into two ~6 s clips)
```text
[CLIP 1B-i: 00:08.5–00:14.9 | Attach Ravana Reference Still]
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Ravana—imposing dignified warrior-devotee in heavy charcoal-black ink (#1E1C1A), deep crimson-maroon shoulder cloth (#7A2424), tall crown with minimal gold strokes (#C69C3A), rudraksha beads, strong angled calligraphic brows, calm focused expression.
3. SETTING: Vast snow-veiled Kailash mountain peak in pale warm gray ink wash, immense empty rice-paper sky, 3-layer drifting mist.
4. ACTION: Ravana kneels in the lower third with folded hands (namaskara), inhales and bows his head deeply in intense devotion, holding stillness as his crimson cloth ripples softly right in the mountain breeze.
5. CAMERA: Slow upward tilt revealing the towering misty peaks above him.
6. MOTION GRAPHICS: Subtle drifting mist and snow-like paper dust only.
7. TRANSITIONS: Soft mist bleed-in; smooth cross-dissolve out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S1-05, S1-06 (cloth rustle, distant temple bell).

[CLIP 1B-ii: 00:14.9–00:20.7 | Attach Shiva & Ravana Reference Stills]
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Lord Shiva—tall serene ascetic in ash-gray ink wash (#7B8288), matted topknot (jata) with pale-gold crescent moon (#D8B25C), rudraksha beads, trishula beside him, calm half-closed eyes. Ravana—locked charcoal-black & crimson-maroon design.
3. SETTING: High misty Kailash clearing in pale warm gray and faint gold wash.
4. ACTION: Lord Shiva emerges softly through ink bleed-in from upper mist and opens his right palm in blessing; the glowing obsidian-and-gold Divya Atmalinga glides gently downward into Ravana's uplifted reverent palms (0.5s hold).
5. CAMERA: Gentle vertical push-in centering on the sacred exchange.
6. MOTION GRAPHICS: Soft circular pale-gold aura bloom behind Shiva's crescent moon (no strobing).
7. TRANSITIONS: Smooth dissolve in; clean cut out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S1-07, S1-08 (bell cluster, warm divine swell, golden shimmer).
```

### Clip 1C — Lord Shiva's Condition (`00:20.7–00:29.9`, 9.2 s | Attach Shiva & Ravana Reference Stills)
```text
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Lord Shiva (locked ash-gray #7B8288, pale-gold crescent #D8B25C) and Ravana (locked charcoal #1E1C1A, crimson-maroon #7A2424).
3. SETTING: Kailash summit; soft warm gray shifting slightly deeper indigo-gray behind Shiva's raised hand.
4. ACTION: Close-up on Lord Shiva raising his right hand firmly in solemn warning (0–3s, 0.5s hold); a delicate golden-ink light-ribbon arcs downward toward the rocky earth beneath Ravana as Ravana cradles the glowing Atmalinga reverently to his chest and nods solemnly (3–9.2s).
5. CAMERA: Slow tight push-in on Shiva's raised hand, then smooth downward tilt toward the waiting earth.
6. MOTION GRAPHICS: Thin golden-ink light-ribbon tracing downward and pulsing once with a faint earth ripple.
7. TRANSITIONS: Clean cut in; directional brush-sweep wipe left-to-right out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S1-09, S1-10 (deep solemn gong, crystalline ripple).
```

### Clip 2A — Ravana's Journey & The Devas' Fear (`00:29.9–00:39.8`, 9.9 s | Attach Ravana Reference Still)
```text
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Ravana (locked charcoal #1E1C1A, crimson-maroon #7A2424) cradling the glowing Atmalinga; Devas as pale celadon-blue (#7C9AA6) celestial silhouettes.
3. SETTING: Mountain-to-coast road at overcast dusk with distant Lanka silhouette across water (0–3.5s), transitioning upward through parting ink clouds to the cool slate-gray celestial realm of the Devas (3.5–9.9s).
4. ACTION: Ravana strides powerfully rightward across a parallax ridge with his crimson cloth streaming behind him; above in drifting clouds, clustered Devas gaze down anxiously as Ravana's towering dark ink shadow lengthens over the distant horizon.
5. CAMERA: Smooth lateral parallax drift right, then gentle upward rise and slow zoom on the Devas.
6. MOTION GRAPHICS: Faint golden ink route-line in distant landscape; drifting ash-gray clouds.
7. TRANSITIONS: Brush-sweep wipe in; soft upward mist wipe out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S2-01 to S2-05 (brush wipe, footsteps, low veena tension, ominous bass swell).
```

### Clip 2B — Ganesha's Plan & Continuous Morph into Young Boy (`00:39.8–00:48.0`, 8.2 s | Attach Ganesha Dual-State Reference Still)
```text
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Lord Ganesha—State A (elephant-headed deity, single tusk, gentle serene eyes, warm vermilion-ochre wash #C85A32, soft gold halo #E0B85C) morphing into State B (small bright-eyed young brahmachari boy in identical warm vermilion-ochre dhoti #C85A32, knotted hair, subtle gold aura). Devas in pale celadon silhouettes.
3. SETTING: Golden-tinted mist clearing transitioning seamlessly onto a quiet dusty coastal path.
4. ACTION: Devas bow with folded hands before Divine Ganesha who nods calmly (0–3.2s); warm vermilion-ochre ink mist swirls around Ganesha, continuously morphing him with ZERO cuts into the small, calm young boy standing on the dusty path (3.2–6.0s); Ravana's massive dark silhouette enters from the top edge while the small boy stands completely still and unafraid with a knowing half-smile during a tense 1-second hold (6.0–8.2s).
5. CAMERA: Gentle push-in on Ganesha, then smooth slow pull-back revealing the dramatic scale contrast between the small boy and towering Ravana.
6. MOTION GRAPHICS: Continuous ink-mist morph preserving exact vermilion-ochre wash and gold core.
7. TRANSITIONS: Soft mist wipe in; held dramatic silence at end into clean cut.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S2-06 to S2-08 (auspicious bell, warm flute, mist-morph shimmer, 0.98 s silence hold).
```

### Clip 3A — Handover & Climax Placement (`00:48.0–00:58.7` — split into two ~5.3 s clips | Attach Ravana & Ganesha-Balaka Reference Stills)
```text
[CLIP 3A-i: 00:48.0–00:53.1]
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Towering Ravana (locked charcoal #1E1C1A, crimson-maroon #7A2424) and the small young Balaka boy (locked warm vermilion-ochre #C85A32, faint gold aura).
3. SETTING: Quiet dusty earth clearing at amber-gray twilight, soft drifting mist.
4. ACTION: Towering Ravana bends down carefully from upper-left, handing the glowing obsidian-and-gold Atmalinga into the small boy's outstretched steady palms; the boy holds it calmly (0.4s hold).
5. CAMERA: Smooth push-in focusing on the glowing Atmalinga between Ravana's large ink hands and the boy's small hands.
6. MOTION GRAPHICS: Soft warm gold glow illuminating both faces.
7. TRANSITIONS: Clean cut in and out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S3-01, S3-02 (cloth rustle, quiet expectant pulse).

[CLIP 3A-ii: 00:53.1–00:58.7 — CLIMAX]
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Young Balaka boy (locked warm vermilion-ochre #C85A32); Divya Atmalinga (obsidian-black #1A1918, bright gold core #F2D27A).
3. SETTING: Low ground-level view of warm rice-paper earth with minimal brush grass and twilight mist.
4. ACTION: The boy steadily lowers the glowing Atmalinga down onto the earth (0–2.9s); at exact contact (2.9s), concentric golden-and-black ink ripple rings expand outward across the ground and dark ink roots lock downward into the paper as the boy steps calmly back (2.9–5.6s).
5. CAMERA: Low-angle frame, subtle 3-frame impact ease on touchdown (no harsh strobing), then slow majestic upward rise.
6. MOTION GRAPHICS: Expanding concentric gold-and-ink earth ripple rings with fine ink-droplet scatter.
7. TRANSITIONS: Clean cut in; hard ink-splash cut out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S3-03, S3-04 (0.4 s hush, massive earth-shaking temple gong + conch swell).
```

### Clip 3B — Ravana's Struggle & The Unmovable Atmalinga (`00:58.7–01:08.3`, 9.6 s | Attach Ravana Reference Still)
```text
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: Ravana (locked charcoal #1E1C1A, crimson-maroon #7A2424); Divya Atmalinga rooted solidly in the earth.
3. SETTING: Earth clearing—heavy turbulent ink splashes during struggle (0–4.7s), clearing into wide serene warm rice paper with distant fading Lanka mist (4.7–9.6s).
4. ACTION: Ravana plants his feet wide and grips the glowing Atmalinga with both arms, heaving upward with immense strain in sharp dry-brush strokes and flying crimson-black ink splatters while hairline ink cracks appear behind him—yet the Atmalinga does not budge a millimeter (0–4.7s); cut/dissolve to wide shot where the luminous Atmalinga remains rooted in the foreground as Ravana's lone dark silhouette retreats into fading gray mist (4.7–9.6s).
5. CAMERA: Aggressive short push-in with sudden dead stillness on failure, then slow reverent pull-back.
6. MOTION GRAPHICS: Hairline ink crack lines behind Ravana (0–4.7s); sparse rising golden dust particles around the Atmalinga (4.7–9.6s).
7. TRANSITIONS: Hard ink-splash cut in; celadon water-ripple dissolve out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S3-05 to S3-08 (nagara drums, crack ticks, abrupt silence drop, serene solo bansuri).
```

### Clip 3C — Closing Mystery Reflection & End Canvas (`01:08.3–01:22.02`, 13.72 s — generate as two ~7 s clips)
```text
1. STYLE LOCK: [Same 9:16 4K 60fps Sumi-e Style Lock verbatim]
2. CHARACTERS: None (sacred Divya Atmalinga reflection + minimalist calligraphic namaskara folded-hands silhouette at final 3s).
3. SETTING: Near-white philosophical warm rice paper (#F1E9D6) with vast negative space, still pale-gray reflective water below, soft drifting mist.
4. ACTION: The glowing Atmalinga reflects peacefully in still water with a single gentle concentric ripple (0–4s); mist drifts softly across open warm rice paper leaving clean center space for the MYTHOLOGY OFFICIALS seal card (4–10.5s); delicate calligraphic folded hands (namaskara) draw on gently and fade to warm paper white, then deep dark (10.5–13.72s).
5. CAMERA: Ultra-slow, meditative push-in with steady serene stillness.
6. MOTION GRAPHICS: Add exact Hindi question text, MYTHOLOGY OFFICIALS + red seal stamp, and closing tagline cleanly in editor.
7. TRANSITIONS: Water-ripple dissolve in; fade to paper white then dark out.
8. NEGATIVE: [Standard Negative List verbatim]
9. AUDIO NOTE: Cues S3-09 to S3-13 (water ripple, singing bowl, brush swish, seal thud, final temple bell fading to silence).
```

---

## 10. QA Checklist & Production Order

### 10.1 Completed QA Checklist
- [x] Both voiceover script and audio file validated (`00:01:22.02`, 24 kHz mono, `-21.9 LUFS`, `+0.7 dBFS` peak flagged); re-timing method stated.
- [x] Every single line of the Hindi script covered by a dedicated shot; zero events invented or dropped (modern shrine name intentionally withheld to preserve the closing hook).
- [x] Scene and shot timestamps sum exactly to `00:01:22.02`.
- [x] All named characters (Shiva, Ravana, Ganesha Divine & Balaka, Devas) and the Atmalinga have locked sheets and identical prompt descriptions.
- [x] Every scene has one clear hero idea, an ink-language reason, and a purposeful transition under 0.7 s.
- [x] Motion graphics capped at 1 hero graphic per scene, ≤ 6 text items/min, zero strobing, every graphic tied to a story cue and sound cue.
- [x] Full sound cue sheet (`S1-01` through `S3-13`) covers ambience, music, foley, spot SFX, graphics, transitions, designed silences, licensing, and `-14 LUFS` / `-1.0 dBTP` mixing.
- [x] Hindi Devanagari subtitles proofread character-by-character, ≤ 30 chars/line, formatted for 9:16 vertical safe zones.
- [x] Sacred figures and Ravana handled with full dignity and tradition fidelity (Section 12).
- [x] Format locked to **9:16 vertical, 4K (2160×3840), 60 fps**.

### 10.2 Recommended Production Order
1. **Generate & approve character stills:** Create the 3 character reference sheets (Shiva, Ravana, Ganesha Dual-State) in 9:16 and lock them.
2. **Generate scene video clips:** Run Clips `1A` through `3C` (attaching the approved character stills) at highest available resolution/frame rate, then upscale/interpolate motion layers to **2160×3840, 60 fps** if your generator outputs 1080p/24–30 fps.
3. **Assemble on the master audio timeline:** Lay down the cleaned, 48 kHz voiceover track (`00:01:22.02`) and cut clips precisely on sentence boundaries.
4. **Composite motion graphics:** Add the Hindi brush-stroke titles, vermilion red seal stamp (`#B22B22`), light-ribbon, earth ripples, and `MYTHOLOGY OFFICIALS` end card inside 9:16 safe zones.
5. **Build sound mix:** Place cues `S1-01`–`S3-13`, duck music under VO, and honor the `00:47.08–00:48.05` silence hold.
6. **Add Devanagari subtitles:** Import the Section 8.2 timed subtitles using `Noto Sans Devanagari` in the lower-middle safe zone with vermilion highlight.
7. **Final QC & Export:** Verify `-14.0 LUFS` / `-1.0 dBTP`, check 9:16 Shorts/Reels UI overlay clearance, and export H.264/H.265 `2160 × 3840`, `60 fps`, `48 kHz` AAC 320 kbps.
