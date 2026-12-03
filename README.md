# ai-story-shorts

An agent skill that turns a true story, a legend, or a "crazy facts about…" topic into a 30–60 second vertical (9:16) animated short in a hand-inked cartoon style. It researches and fact-checks the story, writes a fast narrated script, designs an original cast, then generates and edits the video. All model calls go directly to [fal.ai](https://fal.ai).

## Pipeline

```
story → script + fact check → story.json → character sheets → one still per shot → one clip per still
      → narrator voice → word times → music → edit → out/<slug>.mp4
```

| Step | fal endpoint |
|---|---|
| Character sheets, stills | `openai/gpt-image-2.5/flare/edit` |
| Clips | `bytedance/seedance-2.5/image-to-video` |
| Narrator voice | `fal-ai/minimax/speech-02-hd` |
| Word times | `fal-ai/elevenlabs/speech-to-text` |
| Music | `fal-ai/elevenlabs/music` |

The edit (`scripts/edit.py`) runs locally: word-timed yellow captions, whip transitions, grain and vignette, music ducked under the voice, optional sound effects, and a contact sheet for review.

## Requirements

- Python 3 with `numpy`, `pillow` and `fal-client`: `pip3 install numpy pillow fal-client`
- `ffmpeg` and `ffprobe`: `brew install ffmpeg`
- A fal.ai account with credit and an API key exported as `FAL_KEY` ([create a key](https://fal.ai/dashboard/keys))

The scripts check all of these before any paid call.

### Getting `FAL_KEY`

`FAL_KEY` is your fal.ai API key. fal is a pay-as-you-go service that hosts many AI models behind one API; every model call in this skill goes through it, and `fal-client` reads the key from that environment variable.

1. Sign up at [fal.ai](https://fal.ai) (GitHub or Google login works).
2. Add credit under **Billing**. Calls are charged per use; there is no subscription.
3. Create a key at [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys) and copy it (it is shown once).
4. `export FAL_KEY="..."`, or add that line to your shell profile (e.g. `~/.zshrc`).

### Alternatives

fal is a convenience layer: one key and one client for every step. Each model is also available from its own provider, but switching means a separate account and key per provider and new API code in `scripts/make.py`.

| Step | Through fal (current) | Direct alternative |
|---|---|---|
| Character sheets, stills | GPT Image 2.5 | OpenAI API (`OPENAI_API_KEY`) |
| Clips | Seedance 2.5 | BytePlus ModelArk |
| Narrator voice | MiniMax Speech-02 HD | MiniMax API, or ElevenLabs TTS |
| Word times | ElevenLabs Speech-to-Text | ElevenLabs API, or local Whisper (free) |
| Music | ElevenLabs Music | ElevenLabs API |

[Replicate](https://replicate.com) is the closest drop-in rival to fal (one key, many models), but its catalog differs, so confirm each model is available before switching.

**Kling AI** (from Kuaishou) only generates video from text or an image. It can replace the Seedance clip step, not the stills, voice, word timing or music. Two ways to use it:

- **Through fal:** fal hosts Kling image-to-video models (`fal-ai/kling-video/...`). Same `FAL_KEY`; only the endpoint name and input fields in `make.py` change.
- **Kling's own API** ([klingai.com](https://klingai.com) developer platform): a separate access key and secret key, signed requests, and its own credit packs. Requires a new client in `make.py`.

Kling's per-second price differs from Seedance; check current pricing before switching, since clips are about 90% of the cost.

## Install

Copy or symlink this folder into your agent's skills directory, for example for Claude Code:

```bash
ln -s "$PWD" ~/.claude/skills/ai-story-shorts
```

Then ask for a cartoon story short, or invoke `/ai-story-shorts <story, person or topic>`. `SKILL.md` holds the full workflow the agent follows.

## Usage

Each short lives in its own folder with a `story.json` (see `examples/marathon-1904/story.json`).

```bash
python3 scripts/make.py estimate shorts/<slug>          # cost estimate in USD, no paid calls
python3 scripts/make.py sheets   shorts/<slug>          # character model sheets only
python3 scripts/make.py run      shorts/<slug>          # full run; re-run to resume after a failure
python3 scripts/make.py redo     shorts/<slug> s04 s09  # remake specific shots, then re-edit
```

Options: `--res 480p|720p` (Seedance resolution, default `480p`), `--parallel N` (shots at once, default 4).

Output: `shorts/<slug>/out/<slug>.mp4` and `shorts/<slug>/out/contact-sheet.jpg`.

## Cost

At fal list prices (Dec 2026), a 35-second short with about 15 shots costs roughly **$17.50 at 480p** and **$35 at 720p**. About 90% of that is Seedance. Run `estimate` before every paid step.

## Sound effects (optional)

No sound effects are bundled; shorts render fine without them. To add a few accents, put your own `.mp3` files in `sfx/` and reference them by name in `story.json`:

```json
"sfx": [["finds one line", "sting", 0.25]]
```

Each entry is `[words in the narration where it lands, file name without .mp3, volume 0.2–0.45]`. `edit.py` lines the sound's peak up with the first of those words; a missing file or phrase is skipped with a message. Keep it to 0–3 per short.

Where to get sounds:

| Source | How | License / cost | Notes |
|---|---|---|---|
| [ElevenLabs Sound Effects v3 on fal](https://fal.ai/models/fal-ai/elevenlabs/sound-effects/v3) | API, endpoint `fal-ai/elevenlabs/sound-effects/v3`, same `FAL_KEY` | Tagged for commercial use; listed at $0.002 per second (about a cent for three short effects) | Text prompt in, MP3 out (`audio.url`), up to 30 s, optional seamless loop. Results vary per run, so listen before using. v2 (`fal-ai/elevenlabs/sound-effects/v2`, 0.5–22 s) is scheduled for removal on Feb 1, 2027. |
| [Freesound](https://freesound.org/help/developers/) | Large library with an API (needs an API key) | Free API for non-commercial use; commercial use of the API needs a separate agreement. Every sound has its own license (CC0, CC BY, CC BY-NC) | Track the license of each sound you keep and credit CC BY authors; avoid CC BY-NC for commercial shorts. |
| [Pixabay](https://pixabay.com/sound-effects/) | Manual download | Pixabay Content License: commercial use allowed, no attribution, no standalone redistribution | No official audio API, so download by hand and keep the files in `sfx/`. |

Background: [Best sound effect APIs 2026](https://apileague.com/articles/best-sound-effect-apis/) · [Free SFX sites, licenses compared](https://sonilo.com/blog/comparisons/best-free-sound-effects-sites-2026)

## Layout

```
SKILL.md                 workflow and rules for the agent
scripts/make.py          generation pipeline (fal.ai)
scripts/edit.py          local edit with ffmpeg + numpy/pillow
style/                   style reference frames (no main characters)
examples/                a complete story.json
```

## License

MIT. Derived from the `ai-story-shorts` skill in [graphed-inc/marketing-skills](https://github.com/graphed-inc/marketing-skills), reworked to call fal.ai directly. See `LICENSE`.
