# ALC 2026 Vertical Social Batch, QA

Built Nov 18, 2026 from the archived master
`~/workspace/speaker-reel/source/alc2026-patrick-segment-master.mp4`
(1920x1080, 29.97fps, 2260.02s; master time = Vimeo source time minus 85s).
Format matches the Real Elevation batch (Nov 16): 1080x1920 vertical,
burned-in captions in the same ASS style (DejaVu Sans Bold 68, white,
black outline, bottom center, MarginV 400), two-pass loudnorm to I=-14,
CRF 20, AAC 160k. Windows verified at word level with the local
faster-whisper base model on the master audio before the build
(`work/verify_alc_vertical.py`, `work/verify_results.json`; reel-01 reuses
the planner v2 verification in `speaker-reel/work-alc-cuts/`), and every
built reel was re-transcribed the same way after the build
(`work/qa_reels.py`, `work/qa_results.json`). Caption text follows the
Vimeo auto-captions wording, hand-checked against the audio; caption
timings are the whisper word timings. Builder: `work/make_caps.py` +
`work/build_reels.sh` (cues in `work/reels.json`). Nothing posted or
published anywhere.

## ⚠️ PROFANITY FLAG, REEL-04 (Patrick's call needed)

Reel-04 (fall to your training) contains the word **"Bullshit"** once,
mid-passage, at built time about 13.1-13.6s (master 2165.12-2165.58), in
the line "When you go, 'Oh, nobody's going to see me do this.' Bullshit.
That's your training." Per the brief it is kept whole: not censored, not
spliced, not bleeped, and the caption shows the word. Patrick decides
whether this reel ships as-is. The other four reels contain no profanity
("freaking" in reel-02 is as spoken).

## Vertical reels

All five: H.264 yuv420p, 1080x1920, 29.97fps, AAC 48k→44.1k stereo.
Crop is a fixed 608x1080 portrait window direct from the master
(y=0, full height), scaled to 1080x1920 lanczos, per-reel x offset below.
Patrick's walked range was measured on frames at each clip's start,
quarter, middle, three-quarter and end points before choosing the offset.

| # | File | Source window (master) | Source window (Vimeo) | Dur | Size | Crop x |
|---|---|---|---|---|---|---|
| 1 | reel-01-raise-your-floor.mp4 | 1202.70-1251.08 | 21:27.70-22:16.08 | 48.40s | 24,237,839 | 760 |
| 2 | reel-02-being-valuable-is-not-the-goal.mp4 | 802.75-826.80 | 14:47.75-15:11.80 | 24.10s | 11,723,256 | 620 |
| 3 | reel-03-never-outperform-your-leadership.mp4 | 2021.07-2044.18 | 35:06.07-35:29.18 | 23.20s | 11,862,709 | 715 |
| 4 | reel-04-fall-to-your-training.mp4 | 2151.99-2177.00 | 37:16.99-37:42.00 | 25.10s | 12,504,888 | 685 |
| 5 | reel-05-built-to-survive-without-him.mp4 | 1566.40-1594.88 | 27:31.40-27:59.88 | 28.53s | 13,759,810 | 655 |

Measured walked range (master frame x of Patrick's center, sampled):
reel-01: 825-1305; reel-02: 855-990; reel-03: 930-1110; reel-04: 840-1140;
reel-05: 870-1050. Built-frame checks (6 frames across the batch, plus the
quote card bases) show him inside the crop at every sampled moment.

### Protected endings (measured two ways)

"Window air" = clip out-point minus the source-verified last-word end on
the master. "QA air" = built-file duration minus the last-word end in the
post-build re-transcription. Small differences are whisper timing
variance between runs, not edits. No ending was trimmed.

| # | Last spoken words | Last word ends (master) | Window air | QA air |
|---|---|---|---|---|
| 1 | "...If you want your ceiling to come up, you've got to raise your floor." | 1250.08 | 1.00s | 1.08s |
| 2 | "...because there's now someone in place that can do it better than you, and that is ultimately the goal." | 825.86 | 0.94s | 0.98s |
| 3 | "...Your people will never outperform the expectations you set of them as their leader." | 2043.28 | 0.90s | 0.98s |
| 4 | "...But when you least expect it and need it to be revealed, that's when it will show up." | 2176.10 | 0.90s | 1.00s |
| 5 | "...to Pat, the guy who built the gym to survive without him." | 1593.98 | 0.90s | 0.93s |

Every reel's full passage is present and complete in its built
transcript, start to finish, with no splices inside any window (each
reel is one continuous source segment).

### Loudness (built files, measured)

The master audio is very quiet (first-pass segment measures about
-47 to -52 LUFS, peaks about -31 dBTP). The two-pass loudnorm (same
recipe and target as the Real Elevation batch) brought the reels to:
reel-01 -14.31 LUFS / TP -0.86; reel-02 -15.39 / -0.77; reel-03 -14.36 /
-0.93; reel-04 -14.47 / -0.87; reel-05 -14.48 / -0.95. Nothing clips.
The large gain also raises the room tone; it is audible in the pauses
but speech is clean.

### Caption check

Cue counts: reel-01 21, reel-02 12, reel-03 11, reel-04 14, reel-05 11.
Captions verified visually on built frames from all five reels (text
renders in the batch style, positioned over the audience band, clear of
Patrick) and text-verified cue by cue against the two transcripts.
Whisper mishearings were corrected to the auto-caption wording in the
caption text only (timings unchanged): "Pat" (whisper "path", reels-04
window and reel-05), "It's not about raising your ceiling" (whisper
"There's"), "the team's success" (whisper splits it as "team. Success"),
"owned The Cage" (whisper "owns a cage"), "or freaking smacked me in the
face" (whisper garbles this one phrase; see deviations).

## Quote cards (1080x1350 PNG, Real Elevation card treatment)

Darkened ALC stage still (864x1080 crop centered on Patrick, scaled to
1080x1350), black gradient from 42% height, quote in bold white centered
at about 60% height, divider + spaced "Patrick Precourt" at the bottom.
Builder: `work/make_quote_cards.py`.

| File | Still (master / Vimeo) | Size | Wording verification |
|---|---|---|---|
| quote-card-01-leadership.png | 2024 / 35:09, crop x 603 | 971,145 | "Business will never outperform your leadership." Spoken master 2022.18-2025.20, exact in both transcripts. |
| quote-card-02-training.png | 2155 / 37:20, crop x 618 | 932,104 | "We don't rise to the occasion. Under pressure, we fall to our training." Spoken master 2153.02-2156.52. Word order identical in both transcripts; sentence punctuation follows the Vimeo auto-captions (whisper puts the break after "pressure."). No words added, dropped, or reordered. |
| quote-card-03-developing-a-team.png | 2184 / 37:49, crop x 663 | 901,451 | "Don't confuse being important to the team's success with being successful at developing a team." Spoken master 2181.68-2186.26, exact per auto-captions (whisper splits "team's success" into "team. Success", a model artifact). |

No quote is spliced or shortened out of its spoken order. Card 3's quote
is the complete headline sentence of Lesson 6; the spoken lead-in
"Number six," is not part of the quoted sentence.

## Stills pack

`~/workspace/speaker-reel/alc2026-test/stills/`: 8 moments, each as a
wide original (1920x1080 JPG) and a 1.5x zoomed version
(crop=1280:720:320:50, scale=1920:1080), named by Vimeo source time:

| File stem | Moment |
|---|---|
| alc2026-src04m45s | Early, "Who's Pat" / family (master 200) |
| alc2026-src11m25s | Meaning and passion passage (master 600) |
| alc2026-src16m25s | Freedom and options (master 900) |
| alc2026-src21m30s | Floor/ceiling passage (master 1205) |
| alc2026-src27m55s | Built to survive without him (master 1590) |
| alc2026-src35m09s | Lesson 1, leadership (master 2024) |
| alc2026-src37m20s | Lesson 5, training (master 2155) |
| alc2026-src38m45s | Applause / wrap (master 2240) |

The same folder still holds 3 earlier crop-test stills from the Nov 18
zoom verification (alc2026-wide-900s / zoom15-900s / zoom18-900s); they
are not part of this pack.

## Deviations from the brief and the Real Elevation recipe

1. **Profanity in reel-04** (see flag above). Kept whole per the brief;
   Patrick's decision whether it ships.
2. **Vertical crop is full-height direct from the master, not a crop
   inside the 1.5x zoom region.** His walked range (up to 480px wide in
   reel-01) exceeds any tighter fixed portrait crop; a tighter crop
   would push him out of frame mid-clip. The 608x1080 window (1.78x
   upscale) keeps him in frame at every sampled point in all five
   clips. Cost: he reads smaller in frame than in the Real Elevation
   batch (about a quarter of the frame height), with the stage screen
   and audience retained as context. Captions sit over the audience
   band, as in the built-frame checks.
3. **Reel-03 ends before the "action that you execute" line.** The
   brief's window (to about source 35:35) would include it, but that
   line ends at master 2049.10 with the next sentence starting 0.56s
   later, an air-capped ending. The expectations follow-through the
   brief asked for (kids / your people) is included completely and
   ends with 0.90s of air. Including the extra line is a one-line
   rebuild if Patrick wants it.
4. **Reel-04 ends at "...show up."** per the brief's window (source
   about 37:42). Lesson 5's final two lines ("We think we get away
   with stuff. We don't.", master 2177.50-2180.22, ending with 1.14s
   of gap) sit just past the window and are not included.
5. **Reel-02's one mumbled phrase.** "Or freaking smacked me in the
   face" (master about 805.9-806.9) is the least clear phrase in the
   batch: the auto-captions read "or freaking smacked me in the face,"
   whisper reads "and freaking smack me in the face." Captions follow
   the auto-caption reading. Everywhere else the two transcripts agree
   on wording.
6. **Recipe differences from Real Elevation, all source-driven:** frame
   rate kept at the source's native 29.97 (RE source was 25fps); the
   RE denoise/sharpen step was not applied (clean 1080p source, only a
   1.78x upscale, against RE's 360p 5.3x upscale); quote card darkening
   is gentler (brightness -0.18, saturation 0.85, against RE's -0.25 /
   0.78) because the stage shot is already dark. Caption style, card
   layout, loudnorm target, CRF, and audio bitrate are unchanged.
7. **Whisper artifacts in QA transcripts are not audio edits.** The
   base model hears "Pat" as "path", "It's" as "There's", and splits
   "team's success" in both the source verification and the built-file
   re-transcriptions. All five reels are continuous, unaltered source
   audio inside their windows; the auto-captions transcript in
   `alc2026-test/` confirms the actual wording.
