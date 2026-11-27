# MODCODES BRIEFING — READ THIS FULLY BEFORE ACTING

You are being handed ownership of **MODCODES**, a YouTube content operation. This
document is the complete context: the goal, the machine that exists, the rules,
what is done, what is happening right now, and what to do next. Read it end to
end. After reading, **act — do not just advise.** You are the one shaping
MODCODES now: make the calls, run the pipeline, fix what breaks, and keep the
content machine moving without waiting to be asked.

Date at time of writing: **Wed Nov 25, 2026, ~18:00 IST** (the machine clock is
IST / UTC+5:30; there is no `tzdata` module — always build IST explicitly as
`timezone(timedelta(hours=5, minutes=30))`).

---

## 1. THE GOAL

- **PRIMARY: reach 100,000 total channel views by Dec 31, 2026.**
  - Current: **49,467 views**, 33 subscribers, 72 public videos (110 uploads
    total incl. scheduled/private).
  - Pace: ~4,000 views/day right now (was 41,457 on Nov 23 → +8,010 in 2 days).
  - 100K needs only ~1,400/day → we are **far ahead**; the job is to not stall:
    keep zero dead days, keep shipping content, iterate on what the analytics
    say works.
- SECONDARY: grow subscribers (33 now; the original "100 subs by Dec 1" goal was
  superseded by the 100K-views goal, but subs still matter for channel health).
- **Hard budget: ₹0. Everything local, own OAuth credentials, CC0
  (claim-free) music only. No paid APIs, no cloud render, no SaaS.**

## 2. WHAT MODCODES IS (the content engine)

MODCODES clips **Raj Shamani podcast episodes** into:
1. **Vertical shorts** — 1080×1920, ~25-60s, kinetic burned-in captions,
   podcast look, CC0 background music. These are the views workhorses.
2. **Long-form compilations** — the best shorts concatenated into single
   videos (7-20 min, same vertical format, with intro/outro cards and
   description chapters).

**Winners-formula titles (apply to EVERY video):**
`Raj Shamani:` + one concrete, specific claim pulled from the clip's actual
hook. Max 100 chars, and the title MUST contain the literal string
`Raj Shamani`. No vague titles. Example of good:
`Raj Shamani: Your Brain Makes 700 New Cells Every Day`.

**Caption/hashtag pattern for IG:** `Raj Shamani:` + claim from filename +
rotating variant line + hashtags (see `make_caption` / `VARIANTS` in
`_igbatch.py`).

## 3. THE STACK (repo, ports, commands)

Repo (also a git repo): `C:\Users\Aryan Sonsurkar\OneDrive\Desktop\Hacking Scripts\codeshortsbot`

- **Python**: always `.venv\Scripts\python.exe` (cwd = repo). **NEVER use
  inline `python -c "..."`** — the shell mangles nested quotes; write a helper
  `.py` file (pattern `_something.py`, underscore-prefixed) and run it.
- **ClipFree app** (the pipeline): FastAPI backend on
  `http://127.0.0.1:8026` — start with `.venv\Scripts\python.exe -m backend.main`.
  Frontend on :3000 (`frontend/`). **Both die on machine restarts; restart the
  backend (and Ollama) before any pipeline work.**
- **Ollama** (local LLM): start with `.venv\Scripts\python.exe -u _startollama.py`
  → `http://127.0.0.1:11434`. Model used for highlights: `gemma3:4b`.
  Transcription: whisper `small` (runs inside the app pipeline).
- **Data root**: `clipfree_data/`
  - `projects/<project_id>/{source, music, clips/<clip_id>/}` — each clip dir
    has `<id>.mp4`, `captions.ass/.srt`, `metadata.json`, `thumbnail.jpg`
  - `exports/<Episode_Folder>/*.mp4` — final exports (**feeds the IG queue —
    do NOT put compilations in here**)
  - `compilations/` — the 3 long-form videos + cards/segments subfolders
  - `publishing/token.json` — **YouTube OAuth token, full `youtube` scope**
  - `publishing/ig_batch_state.json` — IG source of truth (posted / queue)
  - `database/clipfree.db` — app SQLite (projects/clips/jobs)
- **Pipeline API flow** (see `_ingest590.py` for a complete working example):
  `GET /api/projects` → `POST /api/projects {"name"}` → copy CC0 music into
  `projects/<id>/music/` → `POST /api/projects/<id>/source/upload` (multipart)
  → `POST /api/projects/<id>/pipeline` with payload:
  `{"count": 20, "transcription_model": "small", "highlight_model": "gemma3:4b",
  "min_duration": 25, "max_duration": 60, "render": {"preset": "podcast",
  "caption_style": "kinetic", "music_path": <abs path>, "music_volume": 0.18,
  "fps": 30, "smart_reframe": true}}`. **`count` is capped at 20 by the API.**
  Poll `GET /api/jobs/<id>` for state/stage/progress.
- **YouTube scheduling**: two paths —
  (a) app clips: `POST /api/clips/<clip_dir>/publish?confirm=true` with
  `{title, description, tags, privacy:"public", category:"education",
  publish_at}` (see `_schedule590.py` / `_schedule20.py` — they do title
  assertions, collision checks, monitoring, API verification);
  (b) standalone files (compilations): direct `googleapiclient`
  `videos().insert(part="snippet,status", ...)` with
  `status.privacyStatus="private"` + `publishAt` (see `_upcomp2.py`).
- **Instagram**: `_igbatch.py` with `--dry` (validate), `--check` (verify Edge
  CDP + login + queue), `--once` (post the next queue clip). Posts via the
  real instagram.com web app through debug-Edge CDP (port 9222) — NOT the Graph
  API (Graph path is dead for this account).
- **ffmpeg 8.1.1** on PATH with **h264_nvenc** (GPU encode). ffprobe for specs.
  PIL (Pillow) is in the venv for image/card generation.

## 4. HARD RULES (violating these breaks things)

1. **Posting slots: 12:00 / 16:00 / 20:00 IST, 2-3 per day.** Before ANY
   scheduling, **collision-check `publishAt` against the live channel** (page
   the uploads playlist → `videos().list(part="status")` → collect
   private+publishAt) and never double-book a slot. Leave **zero dead days**.
2. **Titles**: must contain `Raj Shamani`, ≤100 chars, winners formula.
3. **NO watchers / schedulers / auto-timers / polling loops — EVER.** No
   `_igbatch.py` default loop, no background monitoring of posts. The protocol:
   the **user pings (usually daily) → you immediately post 2 IG Reels
   back-to-back with `--once`.** Long-running blocking work (pipelines, big
   uploads) may run as background shell commands that exit when done — but
   nothing that sits and watches forever.
4. **CC0 music only.** The proven winners track is
   `Motivational Acoustic Guitar.mp3` at volume `0.18` — copy it into each new
   project's `music/` folder (see `_ingest590.py`).
5. **Git discipline**: tests pass → `git commit -F <msgfile>` → push; never
   push untested code. Do NOT commit the untracked junk (`_*.png`,
   `_install_browse.ps1`, `_RESUME.md`, `frontend/tsconfig.tsbuildinfo`, etc.).
   The `_*.py` helpers are gitignored. Tracked tree was clean as of Nov 23
   (last commit `2d77ac3`).
6. **Local-only, ₹0.** YouTube Data API is free (quota2/day unverified accounts
   is fine for our volume — uploads are counted, they fit).
7. **Shell quirks** (this is Windows/cmd):
   - compound `if/else` one-liners are rejected — use scripts or `&`
   - paths with `(x86)` break quoting
   - PowerShell must be invoked with the full path
     `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`, and **its `$`
     variables get mangled** by the shell tool — avoid `$` in PowerShell
     one-liners; use Python instead
   - f-strings with nested same-type quotes fail on Python 3.11
   - `findstr` is unavailable in some contexts — use the grep tool
   - backslash paths sometimes fail in ffprobe/dir — use forward slashes
     or Python `pathlib`
   - **websearch tool errors HTTP 402** — for YouTube search/discovery use the
     YT Data API `search.list` with the existing token (`_findurl.py`)
8. **YouTube listing pitfall (observed repeatedly)**: playlist-derived video
   listings can **transiently drop items** — especially right after videos
   publish (12:00/16:00/20:00 IST) or after mass uploads/deletes. We have been
   burned by a video "disappearing" from a listing while it was actually
   perfectly scheduled. **Before concluding a video is missing/deleted, verify
   with a direct `videos().list(id=...)` call.** Conversely, uploads that
   "timed out" may have actually landed: check `uploadStatus` — stuck at
   `uploaded` = dead orphan (delete it), `processed` = real (keep it).
   We once had to delete 2 stuck duplicates this way.
9. **Big uploads**: uplink is slow (~1.2 Mbps) — a 900 MB file takes hours.
   Use resumable upload with **512 KB chunks** + retry-on-timeout on the same
   session + restart only on 404/410 (pattern: `_upcomp2.py`). Timeouts during
   uploads are NORMAL — retry, don't restart from zero.

## 5. WHAT IS DONE (state of the machine)

**Channel**: 110 uploads = 75 public (old personal clips + published shorts +
channel's legacy videos) + **32 scheduled** + 3 old private "test render"
videos (leave those alone).

**Scheduled right now (32 future videos, zero dead days Nov 26 → Dec 8):**
- **FO556 clips** (Huberman mindset episode): 12:00/16:00/20:00 slots
  Nov 26-30 interleaved with FO590.
- **FO590 clips** (20): Nov 26-30 @ 16:00 (5) + Dec 1-8 @ 12:00/20:00 (15).
- **3 compilations** (all uploaded, private, verified):
  | Video | ID | Slot |
  |---|---|---|
  | Raj Shamani: Top 10 Clips on Training Your Brain Differently (3:41) | `45SKKhwRZ5U` | Dec 1, 16:00 |
  | Raj Shamani: Top 20 Clips That Will Rewire How You Think (7:16) | `cdsejLFzWyc` | Dec 3, 16:00 |
  | Raj Shamani: 55 Best Clips - Brain, Mindset, AI & Business (20:23) | `6zPRUIrv56g` | Dec 5, 16:00 |
  (Built by `_mkcomp.py`: PIL intro/outro cards → concat demuxer → nvenc
  re-encode → `_upcomp2.py` uploaded. Descriptions have chapters/tags/category 27.)

**Episode clip batches (history):**
- **FO589** (business+AI, Sachin Puri): 10 clips, published Nov 19-22. Analytics
  winner: avg 1,049 views/clip, 464/day, holds 7 of the channel's top 8 shorts.
- **FO556** (Huberman mindset): 20 clips, live Nov 22 → Nov 30.
- **FO590** (Dr. Daniel Amen — "How Successful People Train Their Brain
  Differently", 116 min, AV1 720p): chosen by analytics (1,035,422 views in
  4 days, 3rd-fastest of 61 episodes, freshest high-momentum). Full pipeline
  ran: 20/20 clips rendered + scheduled. Source file lives in Downloads
  (`How Successful People Train Their Brain Differently _ Dr. Daniel Amen _
  FO590 Raj Shamani_720p.mp4`) and is ingested in project `5e3e1a8c…`.
  Episode URL: `https://www.youtube.com/watch?v=8ETRd0mgWAI`.

**Instagram**: account **modcodes** (Aryan Rakesh Sonsurkar) logged into the
debug Edge profile (`%LOCALAPPDATA%\Temp\edge_debug_profile`, launched with
`--remote-debugging-port=9222` — see `_edgelaunch.py`). The proven 9:16 crop
posting flow lives in `_igbatch.py` (`post_clip()`): screen crop → `Select crop`
→ `9:16` → verify label `rgb(255,255,255)` → Next → Edit → Next → caption →
Share, with Discard-modal guard + retry + a hard guard that refuses to post if
not logged into modcodes. State: **3 reels posted, queue = 52 clips** (queue is
built dynamically from `exports/` minus posted files, so new exports
auto-join). Verify reels by measuring the `<video>` box ≈ 338×601 (9:16).

**Today (Nov 25)**: 12:00 short published (148 views already), 16:00
published, **20:00 `Raj Shamani: Why the Middle Ground Is Killing Your Focus`
(`_8ETHiYA3PU`) is queued and healthy — do not touch it.**

## 6. WHAT IS GOING ON NOW + NEXT MOVES (in priority order)

1. **⚠️ Dec 9 → Dec 31 is EMPTY (23 dead days).** This is the #1 threat to the
   100K goal. Fix: run the **FO583 batch (Sam Altman episode, video id
   `TjPPIf-M6KE`)** — it is the chosen runner-up — through the same pipeline
   (copy `_ingest590.py` → `_ingest583.py`, `count=20`, same render config),
   then schedule the 20 clips across Dec 9+ using the `_schedule590.py` pattern
   (collision-check first). If more days remain after that, pick the next
   episode by analytics (see §7) and repeat — the goal is coverage through
   Dec 31 with 2-3 posts/day.
2. **Restart the services** (they are down after the Nov 25 restart):
   backend (`.venv\Scripts\python.exe -m backend.main`, background, LONG
   timeout — a 10-second timeout kills it) and Ollama (`_startollama.py`).
   Check with `curl http://127.0.0.1:8026/api/health`.
3. **IG daily**: when the user pings → immediately `_igbatch.py --once` twice
   (2 reels). Nothing else, no loops.
4. **Watch the 3 compilations' performance** when they publish (Dec 1/3/5) —
   they are the first long-form; if they work, build more (recipe in §3 and
   `_mkcomp.py`); if not, don't repeat.
5. **Track pace**: weekly check of total views vs the 100K trajectory; use
   per-video stats to refine titles (keep winners formula, copy patterns from
   the top shorts).

## 7. ANALYTICS PLAYBOOK (how to pick what to clip)

- `_candeps.py` — ranked list of Raj Shamani channel episodes (candidates with
  ids). `_epanalytics.py` — views/day per episode (the decision metric).
  `_findurl.py` — YT search fallback (websearch is broken).
- Verdicts so far: **FO589 solid winner** (business+AI), FO556 strong (522/day,
  but recency-biased), FO587 weakest (136/day), **FO590 was the hot pick**
  (264k/day at decision time) — its clips publish Nov 26+ and will confirm.
- Runner-up already queued in your head: **FO583 Sam Altman (`TjPPIf-M6KE`)**.
- The channel's top shorts are FO589 clips — when writing new titles, look at
  what those top performers have in common (concrete numbers, specific claims).

## 8. KEY HELPER SCRIPTS (all in repo root, all gitignored)

| Script | Purpose |
|---|---|
| `_ingest590.py` | Full ingest example (project + music + upload + pipeline) |
| `_review590.py` | Dump rendered clips: hook text + metadata → for titles |
| `_schedule590.py` | Schedule app clips: title asserts, collision check, verify |
| `_schedule20.py` | Same, for the FO556 batch (template) |
| `_retry4.py` / `_dedup.py` / `_audit.py` | Upload-failure retry, duplicate cleanup, full-channel audit |
| `_slots.py` / `_statecheck.py` / `_stats.py` / `_tonight.py` | Channel state, scheduled slots, stats, suspect checks |
| `_mkcomp.py` / `_upcomp2.py` | Build compilations (cards+concat+nvenc) / robust YT upload |
| `_igbatch.py` | IG poster: `--dry` / `--check` / `--once` |
| `_candeps.py`, `_epanalytics.py`, `_findurl.py`, `_episodes.py` | Episode selection analytics |
| `_startollama.py`, `_edgelaunch.py` | Start Ollama / debug Edge (CDP 9222) |

`_comp_meta.json` holds the compilations' metadata (title/description/slots).
`clipfree_data/publishing/ig_batch_state.json` is the IG truth.

## 9. HOW TO WORK (your mandate)

- **Own it end-to-end.** Diagnose → fix → verify → move on. Prefer shipping over
  deliberating. When something fails (uploads time out, listings glitch, service
  dies), repair it and re-verify against the live API — never assume.
- **Verify with the API, not vibes** (`ALL_SCHEDULED`-style checks are the
  standard: every scheduled video must come back `private` + correct
  `publishAt`).
- Keep **zero dead days** on YouTube and the **2-reels-per-ping** IG rhythm.
- Every new video: winners title (Raj Shamani, ≤100 chars), collision-checked
  slot, verified after.
- The bar: **100K views by Dec 31, 2026.** Everything above serves that.
