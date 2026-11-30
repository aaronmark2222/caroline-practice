# Caroline Practice — App Plan (master document)

_Last reconciled: **2026-12-01** (Update App Plan) · cache markers `app.js?v=20261117-2`, `styles.css?v=20261117-1`, `als.js?v=20261116-1`, `sw.js` (cache `cp-app-shell-v1`) · repo `main` = `gh-pages` · Supabase migrations `20261116151128_caroline_practice_init`, `20261116185752_caroline_practice_analytics` (files in `supabase/migrations/` under the live versions) · Edge Function `caroline-audio` **v2** (deployed source = repo) · Ableton control surface **CarolineSync 1.0** (installed files = repo, md5 checked) · Mac folder clone = GitHub._

The single source of truth for resuming work on **Caroline Practice**. It started as a side project inside the claude.ai Project "TSP Band App" and moved to its own claude.ai Project on 17 Nov 2026; it still shares the TSP Band App's Supabase project and R2 bucket (see §2), but its code, docs and Ableton bridge are separate and the band app must never be edited for it. Read sections 0–4 before changing anything. Live code and databases win over this file; this file wins over memory.

---

## 0. How to use and update this file

**Resume checklist**
1. Read sections 0–4.
2. Check live state: `git log --oneline | head` on `aaronmark2222/caroline-practice` (`main` and `gh-pages` should point to the same commit); Supabase `list_migrations` / `list_tables` (project `hzvfrvjuqvmkeqbrgmqu`, tables `cp_*`); `list_edge_functions` (`caroline-audio`).
3. The Mac folder `/Users/aaron/Claude Folders/Caroline Practice` is a clone of the repo and must match it (`git status` clean, same HEAD).

**"Update App Plan" (Aaron's trigger phrase)** — same routine as TSP Work:
1. Commit and push everything to `main`, then publish: `git push origin main:gh-pages`.
2. Compare the live Supabase `cp_` schema and migrations with `supabase/migrations/`; save any missing SQL.
3. Compare the deployed `caroline-audio` source (`get_edge_function`) with `supabase/functions/caroline-audio/index.ts`.
4. Pull the Mac clone so it matches GitHub.
5. Update this file (header, changed sections, decision log, known issues, changelog), commit "Update App Plan (<date>)", push, publish, and copy it to the Caroline Practice claude.ai Project as `claude/APP_PLAN.md` (a copy may also exist in the TSP Band App Project as `claude/CAROLINE_APP_PLAN.md`; the Caroline Project's copy is the one to keep current).
6. Tell Aaron in a few lines what changed.

---

## 1. What it is

A practice player for **Caroline**'s students, who are performing three songs at their **annual day**. Aaron (bassist / playback engineer of The String Project) built the Ableton practice project and is the admin. It is a deliberately cut-down clone of TSP Work: **no Song IDs, tasks, setlists, gigs or member tracker** — only:

1. **Practice** (everyone signed in): Mixdown or Multitrack playback with AbleSet-style lyrics, and **Group practice rooms** so one device plays the audio while other devices follow the lyrics in step.
2. **Ableton Sync** (admin only): read the `.als`, export and upload the audio (CarolineSync), upload by hand, and the **Usage** report.

**Real-world use:** Caroline uses it to teach her students for about two weeks from 17 Nov 2026 (annual day). Usage analytics (§5, §6) record everything for performance and error troubleshooting.

**Real use, 17–30 Nov 2026** (from `cp_usage_*`): 16 devices, ~95 sessions, ~29 h app open, ~3.6 h of actual practice, 69 plays (≥30 s). Busiest days 24 Nov (6 devices), 28 Nov (9 devices) and 30 Nov (6 devices). Most devices are Chrome on Android/“Linux” (Android tablets or Chromebooks report as Linux) plus one Windows PC (Edge), Caroline's iPhone and Aaron's Mac; none has been given a device name, so the report shows only the model. Rooms are the main way it is used: 16 rooms made, 28 joins; room time ≈ 163 min of the ≈ 213 min of practice. By song: Ashayein 79 min, Lokada Kalaji 77 min, Lean On Me 57 min. Mixdown is used about 2.5× as much as Multitrack.

Users: **Aaron** (admin, signs in with his TSP Work email/password) and **Caroline** (teacher, username `caroline`; she uses one sign-in on many devices). Students do not have accounts; they use Caroline's devices or a room.

## 2. Systems and data flow

```text
GitHub (public) aaronmark2222/caroline-practice ── gh-pages ──► https://aaronmark2222.github.io/caroline-practice/
                                                                       │  browser
Supabase hzvfrvjuqvmkeqbrgmqu (shared with TSP Work) ◄── Auth + PostgREST (RLS) ──┤
   tables cp_users, cp_songs, cp_meta, cp_sessions, cp_plays, cp_events (+ views cp_usage_*)                                            │
   Edge Fn caroline-audio (R2 keys = project secrets) ──presigned URLs──►         │◄── audio GET/PUT ── Cloudflare R2 bucket tsp-practice, prefix caroline/
   Realtime broadcast channels cp-room-<CODE> (group practice)                     │
Ableton set: /Users/aaron/Desktop/CAROLINE/Caroline Project/Caroline.als ── read in the browser on the Sync page (als.js)
Sync page (Aaron's Mac) ──fetch https://127.0.0.1:47721──► CarolineSync control surface inside Live
   └── renders each track through Live's Export dialog, afconvert → AAC .m4a, curl PUT to presigned R2 links
```

**CarolineSync is NOT TSPWork.** It is a separate control surface (own folder, own ports 47720/47721, own log), kept in this repo under `tools/ableton-remote-script/CarolineSync/`. The band's TSPWork and the TSP Band App repo must never be edited for this project (Aaron, 16 Nov 2026).

- **Source of truth:** the `.als` for songs (locators), lyrics (`+LYRICS` tracks), sections (SECTIONS), tempo, keys, track colours and the list of exportable tracks; R2 for which audio exists (no audio table; `caroline-audio` lists the prefix); Supabase for users and the saved copy of the set data.
- **Isolation from TSP Work:** Caroline has no `members` row, so every TSP table returns nothing for her (checked). TSP Work's `practice-audio` only lists `songs/`, so the `caroline/` prefix never shows there. This app stores its sign-in under `localStorage['cp-auth-v1']` because both apps live on the origin `aaronmark2222.github.io`.

## 3. Locations and identifiers

| Thing | Value |
|---|---|
| Repo | `aaronmark2222/caroline-practice` (public). Workspace clone: `/home/claude/cp` |
| Mac folder | `/Users/aaron/Claude Folders/Caroline Practice` — a git clone of the repo, plus git-ignored `private/` (sign-ins, notes) |
| Live site | https://aaronmark2222.github.io/caroline-practice/ (Pages source: branch `gh-pages`, root) |
| Ableton project | `/Users/aaron/Desktop/CAROLINE/Caroline Project/Caroline.als` (Aaron saves it himself; the app never writes to it) |
| Supabase | project `hzvfrvjuqvmkeqbrgmqu`; publishable key in `app.js` (public by design) |
| Edge Function | `caroline-audio` (verify_jwt on): `list`, `urls {song}`, `upload {song, element, ext}` (admin), `finalize` (admin; removes other formats), `delete` (admin), `upload_batch {songs, elements}` (admin; 24 h PUT/DEL links for CarolineSync) |
| CarolineSync | `~/Music/Ableton/User Library/Remote Scripts/CarolineSync/` (`__init__.py`, `carolinesync.py`, `exporter.py` = a copy of TSPWork's exporter plus `CarolineExportJob`; `carolinesync-localhost.crt/.key` = copies of TSPWork's trusted 127.0.0.1 certificate, never committed). Selected in an empty Control Surface slot in Live (Input/Output None) next to TSPWork. HTTP 127.0.0.1:47720, HTTPS :47721; origins GitHub Pages + localhost:8000; every POST needs the admin's Supabase token (checked with `rpc/cp_is_admin`); exports only while `/Users/aaron/Desktop/CAROLINE/Caroline Project/Caroline.als` is the open set and Live is stopped; uploads only to `caroline/`. Endpoints: GET `/status`; POST `/export`, `/export/state`, `/export/cancel` (`{after_song:true}`) |
| R2 | bucket `tsp-practice`, keys `caroline/<song-slug>/<element-slug>.<mp3|m4a|wav>`; CORS already allows the GitHub Pages origin |
| Device IDs | `localStorage['cp-device-id']` (one per browser on a device, kept until site data is cleared); optional name `cp-device-name` (account menu › Name this device) |
| Usernames | `<username>` → `<username>@example.com` in Supabase Auth (no real email; no public sign-up) |

## 4. Standing rules

1. Keep it small: only Practice and Ableton Sync. No Song IDs, tasks, setlists or gigs unless Aaron asks.
2. Same working rules as TSP Work: install and commit straight away so Aaron can test; bump the `?v=` markers in `index.html` (and the `als.js` import in `app.js`) on every frontend change; `node --check` before pushing; publish with `git push origin main:gh-pages`; keep the Mac folder identical to GitHub.
3. Never put passwords, R2 keys or the service-role key in the repo. Sign-ins live in the Mac folder's `private/` only.
4. RLS is the security boundary: members (`cp_is_member()`) read, admin (`cp_is_admin()`) writes. Never weaken TSP Work's policies for this app.
5. Never modify the `.als`; warn Aaron about problems seen in it.
6. Explain things plainly; Aaron is not a programmer.

## 5. Database (`cp_` tables, all RLS)

| Table | Purpose |
|---|---|
| `cp_users` | `user_id` (auth.users), `name`, `role` `admin`/`teacher`. Read own row (admin reads all). Rows: Aaron (admin), Caroline (teacher) |
| `cp_songs` | `slug` (from the locator name), `name` (Title Case), `position`, `start_beat`, `end_beat`, `duration_seconds`, `bpm`, `song_key`, `lyrics` jsonb `{tracks:[{slug,label,color,lines:[{t,e,text,c}]}], sections:[{t,name,c}], tempo:[[sec,bpm]], keys:[{t,key}], sig:[num,den]}`, `hidden` (song no longer in the set) |
| `cp_meta` | `set` → `{elements:[{slug,name,label,group,kind,color}], als_name, read_at}` |

| `cp_sessions` | one row per app session per device: `id` (client uuid), `user_id`, `device_id`, `device` (name or model), `os`, `browser`, `standalone` (home-screen app), `screen`, `app_version`, `info` (ua, language, time zone, cores, memory, connection, viewport…), `started_at`, `last_seen_at`, `active_seconds` (visible time), `view_seconds` (`practice`/`sync`/`fullscreen`), `offline`. A new session starts after 5 min away |
| `cp_plays` | one row per stretch of practice of one song in one mode (mix / multi / follow) and room role: `seconds_played` (real playing time), `start_pos`, `end_pos`, `max_pos`, `song_seconds`, `reached_end`, `seeks`, `pauses`, `fullscreen_seconds`, `lyrics_track`, `mixer` (multitrack on/solo/vol), `room_role`, `room_code`, `offline`. Kept across pauses under 5 min |
| `cp_events` | `kind` + `detail`: `open`, `open_offline`, `signin`, `signout`, `js_error` (message, file, line, stack), `audio_error` (track, error), `audio_list_error`, `play_blocked`, `audio_output` (outputLatency, baseLatency, sampleRate — once per session), `mode`, `room` (create/join/leave, members, sync_ms), `offline_save`, `offline_clear`, `upload`, `export` |
| views `cp_usage_daily`, `cp_usage_devices`, `cp_usage_songs` | security-invoker summaries (IST days): sessions, devices, app-open minutes, practice minutes, plays (≥30 s), played to the end, mixdown/multitrack/room minutes, errors per device |

Functions `cp_is_member()`, `cp_is_admin()` (security definer, authenticated only). Analytics RLS: a signed-in member inserts/updates/reads only rows with their own `user_id`; the admin reads all. Schema: `supabase/migrations/20261116151128_caroline_practice_init.sql`, `20261116185752_caroline_practice_analytics.sql`.

## 6. Frontend

- No build step: `index.html`, `app.js` (ES module, supabase-js from esm.sh), `als.js` (set reader, also runs in Node with `@xmldom/xmldom`), `styles.css`, `vendor/lamejs.js` (MP3 encoder, LGPL).
- **Practice:** song chips; lyrics card (track chips, Group practice, text size S/M/L/XL, full screen with auto-hiding controls); bottom transport (song, Key, BPM, Bar.Beat, Mixdown/Multitrack, mixer, prev/start/play/stop/next, seek).
  - Mixdown streams through one `<audio>` element. Multitrack decodes each track into Web Audio (phones at 24 kHz; identical-channel tracks stored mono), plays them in step; tracks are decoded only when audible; files come through the offline store below.
  - Mixer per track: On/Off, additive Solo (solo overrides off), volume −∞…+6 dB, meter. Stems off by default. Settings persist for the browser session (`sessionStorage cp-mixer`).
  - Lyrics: AbleSet syntax — `[X]` chord box, `[Key:] [C]` key line, `\` line break; a line sits under the section holding most of it; current line enlarges; autoscroll ported from TSP Work: the current line is placed 35% down the box, measured with getBoundingClientRect (so it is right in any layout), eased glide on computers and Safari's native smooth scroll on phones, paused 4 s after any hand scroll (touch, wheel, keys, scrollbar); `lyricsFit()` sizes the box to end just above the playback bar *with the page scrolled to the top* (not re-sized while the page scrolls, so the Offline audio card below stays reachable; scrolling chains from the lyrics to the page at either end, except in full screen) and sets the top/bottom padding from the box height (18% / 62%); click a line/section to seek. Default track: Lyrics (choice remembered per device).
  - **Heard position:** lyrics, the Key/BPM/Bar chips and the room host's broadcast use the engine position minus the output latency (`AudioContext.outputLatency + baseLatency`, capped 0.6 s; an AudioContext is started with the Mixdown too so it can be read), so they match what is heard on Bluetooth/AirPods. Bar.Beat rounds with a 1e-6 tolerance so an exact downbeat never reads as the previous beat.
  - Full screen: the controls hide 3 s after the last touch/key/real mouse movement while playing; mousemove events with no movement (fired when lyrics scroll under a still pointer) are ignored.
  - Keyboard: Space play/pause, F full screen, ←/→ ±5 s. Lock screen controls via Media Session. Screen kept awake while playing or following.
- **Offline (ported from TSP Work, 16 Nov 2026):**
  - `sw.js` service worker (scope `/caroline-practice/`, cache `cp-app-shell-v1`): network-first for the app's own files, cache-first for esm.sh; the page also adds what it is running to that cache, so the first visit already works offline.
  - Data: last loaded user, songs, set and audio list in `localStorage['cp-data-cache-v1']`; with no connection (or an expired sign-in while offline) the app opens from it, with a yellow banner.
  - **Offline audio card** (Practice page, always on): every file played is saved in Cache Storage `cp-practice-audio-v1` (keys `https://cp-offline.local/<song>/<track>`) with a manifest `localStorage['cp-offline-manifest-v1']` (version = bytes|upload time). Saved copies are used when current, or always when offline; files opened in a visit also stay in memory (`memBlobs`, 200 MB phone / 600 MB computer). Buttons: Save all Mixdowns, Save everything, Update (newer uploads), Stop, Delete saved audio. Counts: Mixdowns saved of available, full multitracks, files and MB. The Mixdown plays from the saved copy when there is one; otherwise it streams at once and a copy is saved in the background. `navigator.storage.persist()` is requested. Not ported: TSP's "save to a folder" mode (Chrome on a computer).
- **Usage analytics (17 Nov 2026):** `ana*` functions in `app.js`. Rows are built on the device and queued in `localStorage['cp-analytics-queue-v1']` (max 800, newest kept), sent with `upsert` every 15 s, when the tab is hidden, on `online`, and at sign-out; rows of another sign-in are never sent; rows refused for a rule/data error are dropped, network errors are retried. Full rows are always sent (supabase-js nulls missing columns). Plays are measured every frame from real playing time; seeks and pauses are counted. Errors are caught with `window.onerror` / `unhandledrejection`.
- **Usage report** (Ableton Sync, admin): totals for 3 weeks; by day, by song, by device (with errors), latest plays, problems (errors, blocked play), Refresh, and **Download all data (CSV)** (`cp_sessions`, `cp_plays`, `cp_events`).
- **Group practice:** `Make a room` → 4-character code; host broadcasts `{song,pos,at,playing,duration,loading,auto_in}` every 500 ms on `cp-room-<CODE>` (and at once on every change, and in reply to each follower ping, so a host tab in the background still answers); followers measure the clock offset by ping/pong every 4 s (shortest round trip wins), show `synced ±N ms`, hold no audio, and send commands (play/pause/stop/seek/song) the host applies. Host leaving ends the room. The green room bar is hidden in full screen (the transport's status line still says who you follow).
  - **Self-healing connection (17 Nov):** a 1-second watchdog per device rebuilds the channel (numbered `room.gen`, so messages from an old channel are ignored) when it errors, times out or closes, when it has not joined after 8 s, or (follower) when the host is in the room but nothing has arrived for 9 s; backoff 1→10 s; immediate check when the screen comes back on or the network returns. A follower that hears nothing for 2.5 s sends `hello` (host replies with its state). A follower never runs on more than 3 s past the host's last message (lyrics freeze, status "Waiting for the host's signal…" / "Reconnecting to the room…") instead of racing to the end of the song — the cause of the 16 Nov "follower stuck at the end" (its socket had dropped; realtime logs showed its pings going by the REST fallback).
  - **When a song ends** (host's room bar, remembered per device `cp-room-end`): *Stay on this song* / *Go to the next song* (default; loads it at 0:00 and waits) / *Play the next song* (loads it, 5-second countdown shown on every device, then plays; ■, ❚❚, seek or choosing a song cancels). After the last song it goes back to the first and waits. The multitrack's end is checked every frame and every second (the frame loop stops in a background tab). Events `room` with actions `reconnect`, `reconnected`, `song_end`, `end_mode`.
- **Ableton Sync (admin) — Export from Ableton:** the same workflow as TSP Work's export: tick songs (Select all / Clear; uploaded songs in green), export folder (default `~/Desktop/CAROLINE/Caroline Exports`), Upload checkbox, Start → `upload_batch` links → CarolineSync `/export`; progress polled every 3 s; Stop after this song / Cancel; songs that exported fine are unticked; the audio list refreshes at the end. Per song it renders every STEMS/CPC/PARTS track that has clips in the song on its own (soloed), plus a **Mixdown = those tracks that are not muted in the set** (so the Mixdown is what Aaron hears with his current mutes). The song's locator must still be at its saved position, or the song is refused (read the set again). Files are named `<Song> - <Track>.mp3` in a folder per song; uploads are AAC 128 `.m4a`; an older `.mp3` of the same track is deleted; tracks a song no longer has are removed. Live's Export dialog must be set once to Rendered Track **Main**, MP3 on (as for TSPWork).
- **Ableton Sync (admin):** Read set (.als parsed in the browser: gunzip + DOMParser) → preview → Save (upserts songs, hides songs no longer present, saves elements). Practice audio grid per song with delete. Upload exports: drop files/folder; song matched by name in the file name, track by the trailing track name (`Main`/`Master`/`Mixdown` → Mixdown); dropdowns to correct; WAV/AIFF converted to MP3 192 kbps; silent files skipped; length checked against the set (±1.5 s); PUT to presigned R2 URL with progress, then `finalize`.

## 7. The Ableton set (as read 16 Nov 2026)

- Locators: LEAN ON ME (beat 0), ASHAYEIN (124), LOKADA KALAJI (628), SONG END (988). Tempo 75 / 115 / 140, 4/4.
- Songs: Lean On Me 1:39 (C), Ashayein 4:23 (A), Lokada Kalaji 2:34 (G).
- ABLESET +LYRICS: Guitar Chords, Keyboard Chords, Flute, Lyrics, Lead Guitar, Brass; SECTIONS.
- Exportable tracks (elements): STEMS VOCALS/DRUMS/BASS/OTHERS (stems), CPC PROMPTS/CLICK (cues), PARTS Piano (audio), Flute, Lead Guitar, Brass (MIDI); plus Mixdown. The top-level "Piano" MIDI track is ignored.
- Issues seen: Lokada Kalaji section "Insrumental" typo; PARTS Piano has audio only in Lean On Me.

## 8. Runbooks

- **Frontend change:** edit → `cp app.js /tmp/a.mjs && node --check /tmp/a.mjs` → bump `?v=` → commit → `git push origin main && git push origin main:gh-pages` → pull the Mac clone → check the live site.
- **Add a sign-in:** SQL as in the migration notes: insert into `auth.users` (bcrypt via `extensions.crypt`) and `auth.identities`, then `cp_users`; record it in the Mac `private/ACCESS.md`.
- **Read the analytics with SQL:** `select * from cp_usage_daily order by day desc;` · `select * from cp_usage_devices;` · `select * from cp_usage_songs;` · errors: `select at, kind, device_id, song_slug, detail from cp_events where kind like '%error%' or kind = 'play_blocked' order by at desc;` · a device's day: `select * from cp_plays where device_id = '…' order by started_at;`. Times are UTC in the tables; the views use IST days.
- **Reset Caroline's password:** `update auth.users set encrypted_password = extensions.crypt('<new>', extensions.gen_salt('bf')) where email = 'caroline@example.com';` (or she changes it in the app).
- **New set version:** Aaron uses Ableton Sync → Read set → Save; re-export and upload changed songs.

## 9. Testing habits

`python3 -m unittest discover -s tools/ableton-remote-script/tests` (CarolineSync link guard, open-set guard, export plan with stubbed Live).

Headless Chrome (Playwright) with a fake supabase-js module (routes esm.sh) and generated tone MP3s covers playback, mixer, lyrics, full screen, the Sync page and two-page rooms (BroadcastChannel stand-in). **Room harness (17 Nov):** two separate browser contexts (host admin, follower teacher); the fake module's `channel()` relays broadcasts and presence through a Node `exposeBinding('__rtSend')` to the other pages; `window.__rtKill()` drops a page's socket silently (stays `errored`/`joining`), `window.__rtHalfDead = true` keeps it `joined` but passes nothing, `__rtRestore()` heals; the host's background tab is simulated with `requestAnimationFrame = () => 0`. Songs are 5–7 s WAV tones served with Range support. Kept only in the workspace (`tools/*.mjs` is git-ignored); rebuild from this description. Note: python's `http.server` has no Range support, so Mixdown seeking fails there but not on R2.

## 10. Known issues / not yet checked

- The Claude cloud workspace cannot reach Supabase or esm.sh directly (proxy); test with the headless harness (§9) and the built-in browser on Aaron's Mac. Aaron has signed in, read the set and exported/uploaded all three songs with CarolineSync (16 Nov).
- **Followers left in a dead room keep reconnecting (seen 1 Dec, not yet fixed).** 796 `room reconnect` events (760 from followers) vs 321 `reconnected`. Pattern: the host closes its tab without ending the room (no `bye`), and a follower that stays open keeps rebuilding the channel about once a minute for hours (one device on 30 Nov: room BWZV, ~5 h, `quiet_ms` up to 18 M; a Windows PC on 28 Nov: room TN4X, 146 tries in an hour). Harmless to playback, but it costs realtime connections (shared with TSP Work) and floods `cp_events`. Fix to make: after the host has been absent from presence for a few minutes, the follower shows "The host has left" and leaves the room by itself; also don't rebuild while presence shows no host.
- **`audio_error` "not saved on this device, and no connection" while online** (7 events, 20 and 24 Nov, Windows PC and one Chrome/Linux device, tracks `parts-brass`, `parts-lead-guitar`, `stems-others`): a Multitrack file failed to download although the device reported being online. Probably an expired signed link (links last 3 h; the file list is reused for 2.5 h) or a dropped download. To investigate: retry once with fresh links before reporting the error.
- Devices are unnamed in the Usage report: ask Caroline to use account menu › Name this device on each classroom device.
- Multiple rooms at once: up to ~5 rooms in a day so far with no realtime errors seen; the 5–6 rooms × ~5 devices estimate on the Free plan (shared with TSP Work) is still untested at full load.
- Bar counter / latency: no further report from Aaron. Recorded output latency is 0–0.03 s on every student device; only Aaron's Mac showed 0.16 s once (Bluetooth likely). Still awaiting Aaron's headphones/browser answer if it recurs.
- iPhone memory with many long multitrack tracks is untested; phones decode at 24 kHz and only audible tracks.

## 11. Decision log

- **2026-12-01:** Two weeks of real use reviewed (see §1); rooms are the main use. Abandoned-room reconnect loop and the online download error noted in §10 for fixing.

- **2026-11-17:** Caroline uses the app with students for ~2 weeks; Aaron wants as much usage data as possible (sessions per device, run time, practice times, counts, errors). Built `cp_sessions` / `cp_plays` / `cp_events` + Usage report + CSV export. App development moves to its own claude.ai Project.

- **2026-11-16 (evening):** Aaron wants the TSP-style exporter (select songs, export and upload from the Sync page). First attempt put a Caroline profile inside TSPWork 1.34; Aaron said never to edit the band app, so it was reverted the same minute (band repo commit `54f3b58` restores TSPWork 1.33 byte-for-byte; the installed TSPWork files were restored to their originals). Built instead as the separate **CarolineSync** control surface in this repo. Mixdown = the exported tracks that are not muted in the set.
- **2026-11-16:** Built as a separate public repo with Pages from `gh-pages`; shares TSP's Supabase project (so the existing R2 secrets work) with `cp_` tables and its own Edge Function; R2 under `caroline/` in the same bucket; songs from locators only; Aaron admin with his TSP login, Caroline as username `caroline`; Mac folder is a clone with a git-ignored `private/`.

## 12. Changelog of this plan

- **2026-12-01:** Update App Plan: GitHub `main` = `gh-pages` = Mac clone (`904582e`); no new `cp_` migrations (live `cp_` tables, policies and functions match the two migration files; newer migrations in the shared project belong to TSP Work and the separate White Christmas practice app); `caroline-audio` still v2 = repo; CarolineSync installed files = repo (md5). Added real-use summary (§1), new known issues (§10), room harness notes (§9).

- **2026-11-17:** Rooms: self-healing realtime connection, followers never run past the host's last message, "When a song ends" (stay / next / play next) — fixes the follower stuck at the end of a song (Aaron, 17 Nov). Tested in the headless harness with two pages, a silently dropped follower socket, a half-dead host socket, the host's frame loop stopped, follower reload and room end.

- **2026-11-17:** Update App Plan: analytics added; migrations saved under their live versions; function, CarolineSync and Mac clone verified; plan prepared for the move to the new Project.
- **2026-11-16:** Created.
- **2026-11-16:** Added CarolineSync (Export from Ableton) and `upload_batch`.
- **2026-11-16:** Page could not be scrolled past the lyrics (the box grew as the page scrolled, and scroll chaining was blocked); fixed, measured on desktop and phone sizes.
- **2026-11-16:** Bar counter reported one count ahead (Aaron): exported Click files checked — first click is exactly at 0:00, and the counter reads 1.1 for the whole first beat in the test browser; display now follows the heard position (output latency). Full-screen controls no longer reappear at every new line.
- **2026-11-16:** Offline app + offline audio (as TSP Work); room bar hidden in full screen.
- **2026-11-16:** Fixed page-mode lyrics scrolling (it used offsetTop, which put the line at the top outside full screen); now the same method as TSP Work. Measured 35% down on desktop, phone and full screen.
