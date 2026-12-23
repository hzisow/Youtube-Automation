# How the faceless channel is automated

A plain-language overview. For exhaustive detail — secrets, API quirks, decision
history, troubleshooting — see `STATUS.md`.

---

## The short version

A GitHub Actions workflow wakes up on a schedule, picks a Reddit story it hasn't
used, narrates it, renders a vertical video, and posts it to YouTube Shorts and
TikTok. No server, no GPU, no human. Infrastructure cost is $0 — a public repo
gets unlimited Actions minutes.

---

## Tools

| Tool | Role | Cost |
|---|---|---|
| **GitHub Actions** | Scheduler + compute. The whole pipeline runs here. | Free |
| **Python** | Orchestration — `brainrot-pipeline/auto.py` is the entry point. | Free |
| **Piper TTS** | Narration. Open source (MIT), ONNX, CPU-only, ~60 MB/voice. | Free |
| **faster-whisper** | Re-transcribes the narration to get word-level timings. | Free |
| **FFmpeg** | All video/audio assembly. | Free |
| **Pillow (PIL)** | Draws the Reddit-style title card. | Free |
| **upload-post.com** | Publishes to YouTube + TikTok through one API. | Paid (subscription) |
| **GitHub Releases** | Free CDN for background gameplay clips. | Free |

Previously used and deliberately replaced: Edge TTS (now a fallback), and direct
YouTube Data API + TikTok Content Posting API OAuth (replaced by upload-post —
dropped four secrets and all token-refresh maintenance).

---

## The pipeline, step by step

1. **Trigger.** Cron fires twice a day (14:00 and 22:00 UTC).

2. **Dice roll.** A tiny first job rolls `RANDOM % 100 < 38`. If it loses, the
   whole run stops — so most runs show `generate: skipped`, which is correct,
   not a failure. Net rate ≈ 3 posts per 4 days.

3. **Random sleep.** A winning roll sleeps 0–180 minutes before doing anything,
   so posts never land at a predictable time.

4. **Pick a background clip.** Queries the GitHub Release tagged `assets-v1`,
   lists its `.mp4` assets, and picks one at random.

5. **Pick a story.** Pulls an unused story from `stories_cache.json` (~6,570
   cached Reddit posts). `used.json` tracks what's been posted and is committed
   back to the repo at the end of each run, so nothing repeats.

6. **Narrate.** Piper renders the text to audio. Voice rotates per story from a
   4-voice pool. Speed is `PIPER_LENGTH_SCALE` (0.78 — lower is faster).

7. **Time the captions.** Piper doesn't emit word boundaries, so faster-whisper
   transcribes the rendered audio to recover word-level timestamps. Costs 30–60
   seconds per video but means captions always match the audio exactly.

8. **Render.** FFmpeg composites a 1080×1920 video:
   - looping gameplay footage, cropped to vertical, seeked to a per-story start
     offset so two videos never open on the same frame
   - a color grade (cinematic by default, heavier desaturation for horror)
   - one-word-at-a-time captions burned in, colored by subreddit
   - a Reddit Snoo title card over the opening, in Inter
   - narration + optional music bed + a ding on the intro, mixed together

9. **Split if long.** Stories over 2 minutes become Part 1/2/3 with an 8-second
   recap overlap.

10. **Publish.** One API call to upload-post sends it to both platforms. It
    returns a `request_id` immediately — a 200 means *accepted*, not *posted* —
    so the run then polls for the settled result and logs whether delivery
    actually succeeded.

---

## Looking human, not botted

This is a real design constraint, not paranoia — platforms suppress mechanical
posting patterns.

- Randomized cadence (dice + random delay), so timing never repeats
- Background clip chosen at random per run
- Start frame varies per story
- Narrator voice rotates per story

Multi-part stories are the deliberate exception: Part 1 and Part 2 share the
same clip, start frame, voice, grade, music and caption color (all seeded on
`hash(story["id"])`) so a series reads as one upload rather than two unrelated
videos.

---

## Changing things

Nearly everything lives in `.github/workflows/daily-brainrot.yml`:

| Want to change | Do this |
|---|---|
| Narration speed | `PIPER_LENGTH_SCALE` — lower is faster (0.72 fast → 1.0 natural) |
| Post frequency | The `THRESH=38` dice value, or add/remove cron lines |
| Voice engine | `TTS_ENGINE` → `piper` or `edge` |
| Background variety | Drag more `.mp4` files into the `assets-v1` GitHub Release |
| Add voices | `_VOICE_HF_PATHS` + `_DEFAULT_POOL` in `pipeline/piper_tts.py` |

Run it on demand any time via **Actions → Daily Brainrot Videos → Run
workflow** — manual runs skip the dice and the sleep.
