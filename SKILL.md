---
name: ai-story-shorts
description: Turn a true story, a legend, or a "crazy facts about…" topic into a 30–60 second vertical animated short in a hand-inked cartoon style. Research and fact-check the story, write a fast narrated script, design an original cast, then make one GPT Image 2.5 still per shot, animate each still with Seedance 2.5, and edit it with a narrator voice, word-timed yellow captions, whip transitions, and a music bed. Every model call goes straight to fal.ai with your FAL_KEY. Use when the user asks for a cartoon story short, a faceless story video, an animated history or "crazy facts" short, a video in this hand-inked cel style, or invokes /ai-story-shorts.
argument-hint: "<story, person or topic> [length] [reference video]"
---

# ai-story-shorts

Story → script + fact check → `story.json` → character sheets → one still per shot (GPT Image 2.5) → one clip per still (Seedance 2.5, 480p) → voice, word times, music → edit → `out/<slug>.mp4`.

A 35-second short is about 15 shots and costs about $17–18 on fal at 480p (fal list prices, Dec 2026). About 90% of that is Seedance.

## fal key

The scripts read `FAL_KEY` from the environment (create one at https://fal.ai/dashboard/keys). Never write the key into `story.json`, a script, or the chat. If it is not set, ask the user to export it.

## 1. Pick the story and check the facts

Ask for: the story or topic, the length (default 30–40 s), and whether they have a reference video for the look.

- If they give only a topic or a person, give 3–5 story ideas first, each with a title ("He [did X] for [Y]" or "How [someone] [outcome]") and a one-line hook. Wait for a pick.
- Find out who the person is before you write. If you cannot find a public figure by that name, say so and ask. **Never make a short about a private person or a real living person.** Historical figures who have died are fine as caricatures.
- Check every fact with a web search. Keep a list of what you confirmed and what sources disagree on, and tell the user. If sources disagree on a number or a date, leave it out of the script or say it loosely ("the late fifties").

## 2. Write the script

- Open in the middle of the strangest moment, in the present tense, in one line. Then who this is, what they wanted, the turn, the twist, and one closing line that lands the point.
- Short sentences, about 3.5 words a second: a 35-second short is about 120 words.
- Spell out numbers ("nineteen fifty-one", "six thousand dollars") so the voice reads them correctly.

Show the user the script, three titles and the fact notes. Wait for a yes.

## 3. Write `story.json`

Make a folder for the short (for example `shorts/<slug>/`) and write `story.json` in it. See `examples/marathon-1904/story.json` for a complete one.

```json
{
  "title": "He won the Olympic marathon by riding in a car",
  "text": "<the full script>",
  "voice": "Deep_Voice_Man",
  "voice_speed": 1.12,
  "music": "<an instrumental music prompt that fits the era and the mood, no vocals, a bed under narration>",
  "characters": { "lorz": "<full visual description: build, face, hair, clothes, one feature you could spot across a room>" },
  "shots": [
    { "at": "a man", "ch": ["lorz"], "st": "ext", "img": "<what the still shows>", "mov": "<what moves and the camera move>" }
  ]
}
```

Rules:

- **Characters:** design an original cast for each story. Give each lead one strong silhouette and one feature you could spot across a room (a huge moustache, a top hat, a pipe). Vary the builds. Never copy a character from a reference video or another channel.
- **Shots:** one shot per clause, about one every 2 seconds, 14–18 shots for 35 seconds. Rotate close-up, wide, prop insert and reaction, and never use the same framing twice in a row. Put a second person reacting in at least a quarter of the shots.
- **`at`:** the first words of the clause where the shot starts, exactly as they appear in the script. The first shot always starts at 0. Do not start an `at` with a number: the transcript writes "38", not "thirty-eight". The run stops and names the shot if it cannot find the words.
- **`ch`:** the character keys in the shot. Those characters' model sheets are sent with the prompt. Leave it empty when the shot has no lead.
- **`st`:** `ext` (day outside), `int` (inside) or `night`. It picks the style frames.
- **`img`:** describe the frame: who, the expression, the pose, the set, the light. Everything that is a noun in the script gets a visual. No words on screen.
- **`mov`:** the acting and the camera, one or two sentences ("His jaw drops and the pipe tumbles out. Camera: quick punch-in.").
- **`sfx` (optional, usually left out):** no sound effects are bundled. Use it only when the user supplies their own `.mp3` files in `sfx/`: 0–3 effects for the whole short, on the biggest beats, each `[words where it lands, file name without .mp3, volume 0.2–0.45]`. A missing file is skipped. See the README for where to get sounds.

## 4. Estimate, then make the character sheets

```bash
python3 <skill>/scripts/make.py estimate shorts/<slug>
python3 <skill>/scripts/make.py sheets shorts/<slug>
```

Tell the user the estimate before any paid step. `sheets` makes one model sheet per character (GPT Image 2.5, about $0.12 each) in `sheets/`. Show them to the user. If a design is wrong, change its description in `story.json`, delete that sheet, and run `sheets` again.

## 5. Run

```bash
python3 <skill>/scripts/make.py run shorts/<slug>
```

This runs in order: voice (MiniMax via fal) → word times (ElevenLabs Scribe via fal) → shot times → stills → clips (4 shots at a time) → music (ElevenLabs via fal) → edit. It takes 15–30 minutes. Run it in the background and tell the user it is working.

- Finished steps are cached. If anything fails, run the same command again: it only redoes what is missing.
- `--res 720p` for sharper clips (about 2.2× the Seedance cost). `--parallel N` to change how many shots run at once.

## 6. Check it before you hand it over

Open `out/contact-sheet.jpg` (a frame every 2 seconds) and look at every frame:

- **A character from the style references or a reference video showing up in a new shot.** This is the most common failure. Remake the shot with `redo`, and in its `img` describe the person's look in more detail, or add "<X> is NOT in this shot".
- Text or letters on screen, a lead who looks different from his sheet, or a shot that does not match its line.

```bash
python3 <skill>/scripts/make.py redo shorts/<slug> s04 s09
```

`redo` deletes those shots' stills and clips, makes them again, and re-edits. Each redone shot costs about $1–2 at 480p.

Tell the user what came out weaker than planned and give them the MP4 path: `shorts/<slug>/out/<slug>.mp4`.

## Using a reference video

If the user gives a video in the style they want, look at frames from it, but **do not send its frames to GPT Image as style references when people are in them**: the model copies those people into new shots. The bundled `style/` frames have no main characters on purpose. You can describe the look you see in `img` instead.

## Known limits

- GPT Image rate-limits at about 30 calls at once ("call frequency is too high"). The script retries with a back-off. Do not run more than about 20 shots across all shorts at the same time.
- Seedance sometimes fails on a still with many people in it. The script retries 5xx errors with back-off; failed requests bill nothing. If a shot keeps failing, simplify its `img` and `redo` it.
- Image-to-video Seedance always keeps the still's own aspect ratio. The stills are made at 1024×1824 (9:16).
- Local files (style frames, sheets, stills, voice) are uploaded to fal storage right before the call that reads them.
- A shot shorter than 4 seconds still renders 4 seconds of video (the minimum), so many very short shots raise the cost.
- Captions use Arial Rounded Bold on a Mac and DejaVu Sans Bold on Linux.

## Models (fal endpoints)

| Step | Endpoint |
|---|---|
| Character sheets, stills | `openai/gpt-image-2.5/flare/edit` |
| Clips | `bytedance/seedance-2.5/image-to-video` |
| Narrator voice | `fal-ai/minimax/speech-02-hd` |
| Word times | `fal-ai/elevenlabs/speech-to-text` |
| Music | `fal-ai/elevenlabs/music` |

## Requirements

| Need | Install |
|---|---|
| fal.ai account with credit, `FAL_KEY` exported | https://fal.ai/dashboard/keys |
| Python 3 with numpy, pillow and fal-client | `pip3 install numpy pillow fal-client` (the script checks before any paid call) |
| ffmpeg + ffprobe | `brew install ffmpeg` |

