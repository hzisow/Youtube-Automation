# How videos get posted automatically

Nobody touches an upload. A scheduler decides when to post, and one API call
delivers the video to both YouTube and TikTok.

---

## The two pieces

| Piece | Tool | What it does |
|---|---|---|
| **Scheduler** | GitHub Actions (cron) | Decides *when* to post. Free. |
| **Publisher** | upload-post.com | Delivers to YouTube + TikTok. Paid subscription. |

That's the whole posting stack. There's no server to keep running and no login
to refresh.

---

## 1. The scheduler

`.github/workflows/daily-brainrot.yml` runs on GitHub's cron:

```yaml
- cron: "0 14 * * *"   # 10:00 AM ET
- cron: "0 22 * * *"   #  6:00 PM ET
```

Each trigger does **not** automatically post. It rolls a dice first:

- **38% chance** to proceed — otherwise the run stops immediately
- If it proceeds, it **sleeps a random 0–180 minutes** before doing anything

Net result: roughly **3 posts every 4 days, never at the same time twice.**

This is deliberate. Platforms suppress accounts that post on a mechanical
schedule, so the randomness is the point. A run that shows `generate: skipped`
in the Actions log is the dice working, not a failure — most runs look like
that.

---

## 2. The publisher

Everything goes through **upload-post.com**, which holds the YouTube and TikTok
connections on its side. One HTTP request posts to both:

```
POST https://api.upload-post.com/api/upload
Authorization: Apikey <JWT>        # note: "Apikey", not "Bearer"
Content-Type: multipart/form-data
```

Sent with each video:

| Field | Value |
|---|---|
| `video` | the rendered .mp4 |
| `user` | the connected profile (`tiktokuploader`) |
| `platform[]` | repeated once per platform: `tiktok`, `youtube` |
| `youtube_title` / `tiktok_title` | per-platform captions |
| `youtube_privacy` | `public` |

Titles, descriptions and hashtags are generated per video in
`pipeline/descriptions.py` — YouTube gets a hooked title capped at 100 chars
with `#Shorts` appended, TikTok gets its own caption with `#fyp #viral
#trending` always included.

**Why this instead of the official APIs:** we originally ran YouTube Data API
and TikTok Content Posting API directly, which meant two OAuth apps, two sets
of credentials, platform review, and tokens that expired and needed manual
re-authorization. upload-post replaced all of it with one key that doesn't
expire.

---

## 3. Confirming it actually posted

Important subtlety: **a 200 response does not mean the video posted.** The
files are ~40 MB, so upload-post queues the job and returns right away:

```json
{"success": true, "request_id": "3a7e4023...", "message": "Upload initiated
 successfully in background..."}
```

For a while the logs printed "upload-post OK" for that and we had no idea
whether anything actually landed. Now the run takes the `request_id` and polls
until the job settles, so a real failure shows up in the log as:

```
!! upload-post FINAL=FAILED <id> -- video did NOT post
```

To check posting history yourself:

```bash
KEY='<UPLOADPOST_API_KEY>'
curl -s -H "Authorization: Apikey $KEY" \
  "https://api.upload-post.com/api/uploadposts/history" | python3 -m json.tool
```

---

## 4. Credentials

Only two secrets, both in **Settings → Secrets → Actions**:

| Secret | What it is |
|---|---|
| `UPLOADPOST_API_KEY` | Your upload-post API key. Doesn't expire. |
| `UPLOADPOST_USER` | The connected profile label (`tiktokuploader`). |

The four Google/TikTok OAuth secrets this replaced were deleted on purpose —
don't add them back.

---

## 5. Changing how it posts

| Want to | Do this |
|---|---|
| Post more or less often | `THRESH=38` in the dice step, or add/remove cron lines |
| Change post times | The `cron:` lines (they're UTC) |
| Post privately | `YOUTUBE_PRIVACY: "public"` → `unlisted` or `private` |
| Turn posting off but keep rendering | `ENABLE_PUBLISH: "false"` |
| Post right now | **Actions → Daily Brainrot Videos → Run workflow** (skips the dice and the sleep) |

---

## 6. If a video doesn't show up

Check in this order:

1. **Actions log** — did the run even proceed, or did the dice skip it?
2. **The final status line** — `FINAL=FAILED` means upload-post rejected it.
3. **upload-post's history endpoint** — shows what it thinks happened.
4. **Email upload-post support.** When TikTok started dumping videos into the
   inbox as drafts instead of publishing, they fixed it on their end within a
   day. Faster than working around it in code.
