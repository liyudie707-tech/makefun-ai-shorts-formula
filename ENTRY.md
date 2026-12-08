# Best AI Shorts Formula — Lock Hook, Caption & Retention

A repeatable formula for faceless AI Shorts (9:16, 30s). Another creator can rerun it tomorrow with a new topic and get the same structure, the same look, and the same retention curve.

---

## Lock 1 — The Hook (seconds 0–2)

**Template: "Result first, process later."**

- **Exact opening frame:** The end-state fills the screen at 0.0s — the final number, the finished build, the "after" shot. Never a logo, never a title card, never a face talking. Under it, one contrasting detail that does not fit (a red warning, a weird timestamp, an amount that moved the wrong way).
- **First line (spoken + burned-in caption, identical words):** A claim with a number and a time window: *"While I slept, my AI made 47 trades — and one of them was a disaster."* Format: `[time window] + [agent/system did X] + [specific number] + [one thing off]`.
- **The open loop planted:** The "one thing off" is named but not explained. The viewer now holds one unanswered question. Rule: the loop must be a *fact gap* (what happened at 03:30?), not a tease ("you won't believe…"). Fact gaps survive scrutiny; teases get swiped.

Hook test before publishing: mute the video. If frame 1 + the first caption line alone make you ask a question, the hook is locked.

## Lock 2 — The Caption System

- **Style:** Word-by-word karaoke captions, max 3 words on screen at once, one line only. Word-by-word beats line captions on retention because the eye never gets a full sentence to "finish and leave on."
- **Font & placement:** Heavy sans (e.g., Montserrat ExtraBold / Anton), 100% white fill, 8px black stroke + soft shadow, ALL CAPS for numbers only. Placed at 62% height (lower-middle): below the action, above the platform UI. Never cover the subject's focal point.
- **Highlight rule:** Exactly ONE word per caption chunk is colored, and it is always the *information word* — a number, a time, a name, or the loop keyword — in signal yellow (#FFD400). Verbs and filler stay white. Why: the highlight is a second hook channel; the viewer's eye is pulled forward word by word, and highlighted words alone, read in sequence, must still tell the story ("47 … 03:30 … FAILED … 212").
- **Timing:** Captions are cut to the voice track with forced alignment (Whisper), then tightened by −80ms so each word lands a hair *before* it is heard — the brain reads it as speed, not error.
- **Sound-off integrity:** Every beat must be understandable muted. Any fact that exists only in audio is re-stated in a caption or an on-screen graphic.

## Lock 3 — The Retention Structure (30s beat map)

| Time | Beat | Job |
|---|---|---|
| 0–2s | Hook | End-state frame + claim line + open loop planted |
| 2–8s | Setup in one breath | Who/what the agent is, the rules it ran under. No backstory beyond one line |
| 8–9s | **Re-hook 1** | A new specific: "But at 02:00 it did something I didn't program." |
| 9–17s | Evidence chain | Timestamped beats, one per ~3s, each a caption + a visual proof (log, screen, graph) |
| 17–18s | **Re-hook 2** | The loop tightens: "Then the alert fired." |
| 18–25s | The thing that went wrong | Shown, not described. The loop from 0–2s is now on screen |
| 25–28s | Payoff | The loop closes: final number/state, compared against the opening frame |
| 28–30s | Loop-back ending | The last frame visually matches frame 1, and the final line opens tomorrow's question (see below) |

Rules that hold the curve:
- **A re-hook every 8–9 seconds**, always a new concrete fact, never a recap.
- **Pattern interrupt at ~50%:** one hard cut to a full-screen graphic (the log, the graph) breaks the visual rhythm so the eye re-engages.
- **No dead air:** cuts every 1.5–3s; any shot longer than 3s must contain motion or a zoom.
- **First frame doubles as the cover:** frame 1 is also the thumbnail; if it would not stop a scroll as a still image, reshoot the end-state before anything else.
- **The ending pays the loop off in full.** Retention tricks that don't pay off train viewers to leave earlier next time. The *next* loop is opened only in the final line, as a question the next Short answers — that is the series engine, not a cliffhanger cheat.

## Tool Chain & Exact Settings

1. **Script:** LLM draft → human pass for the hook line and loop wording only. Script budget: 78–85 spoken words for 30s.
2. **Visuals:** Image model for the opening end-state frame (9:16, 1080×1920); image-to-video (Seedance) for motion beats, 24fps, motion strength mid (0.5) — faceless Shorts read better with screen/log graphics than with character motion, so 60% of beats are animated stills + screen captures.
3. **Voice:** TTS, single locked voice ID for the whole series, speed 1.05, no emotion tags except emphasis on the hook line. (Alternative: no voice, captions + music only — the caption lock still applies unchanged.)
4. **Captions:** Whisper large-v3 forced alignment → word timestamps → rendered in the edit (CapCut/Premiere or Remotion), style per Lock 2, highlight pass done manually on information words only.
5. **Music/SFX:** One locked lo-fi/electronic bed per series at −18 LUFS under voice; a soft "tick" SFX on each timestamp beat; a low alert tone under Re-hook 2. Same sounds every episode = audio branding.
6. **Cut:** Hard cuts only, no transitions except the loop-back match cut at 28s. Export 1080×1920, H.264, loudness −14 LUFS integrated.

## Applied Beat by Beat — "I Let My AI Farm a Testnet While I Slept" (30s)

- **0–2s Hook:** Frame 1 = phone screen, wallet balance **+212.4 TEST** in green, timestamp 06:00, one red line in the log. Caption/voice: *"While I slept, my AI farmed 212 test tokens — and nearly burned the wallet at 03:30."* Loop planted: what happened at 03:30?
- **2–8s Setup:** "The rules were simple: farm the testnet faucet, swap on the test DEX, never touch the main wallet." On-screen: the three rules as checklist graphics.
- **8–9s Re-hook 1:** "At 02:00, it found a loophole I never coded."
- **9–17s Evidence chain:** 02:00 — the agent spots a double-claim faucet bug, logs it, claims once (caption highlight: **02:00**). 03:30 — [held back, this is the loop]. 05:00 — it compounds the yield, balance ticks up on screen (highlight: **05:00**, **+212**).
- **17–18s Re-hook 2:** "Then the 03:30 alert finally made sense."
- **18–25s The thing that went wrong:** At 03:30 the agent tried to bridge test tokens to a look-alike contract; the guardrail rule killed the transaction with 0.4s to spare. Show the blocked-tx log full-screen (pattern interrupt + proof).
- **25–28s Payoff:** Back to the 06:00 alarm and the balance: +212.4, wallet intact. The loop closes — 03:30 was a near-miss, stopped by the one rule from the setup.
- **28–30s Loop-back:** Frame matches frame 1 (same phone, new balance line forming). Final line: *"Tonight it runs again — with the loophole patched. Or is it?"* Tomorrow's Short answers that.

## Carrying the Three Locks Across a Series

- **Hook lock:** Same first-line grammar every episode (`[time window] + [agent did X] + [number] + [one thing off]`), same end-state-first frame. Viewers recognize the series in under a second.
- **Caption lock:** One caption preset file — font, stroke, highlight color, placement — exported once, imported every episode. The highlighted-words-only storyline becomes the series' visual signature.
- **Retention lock:** Same beat map, same re-hook timestamps, same SFX set, same loop-back match cut. Only the facts change. And the chain is literal: each episode's final question is the next episode's hook line, so the series is one long retention curve, not 30 separate videos.

**One-line summary:** Show the result, plant one fact gap, highlight the numbers, re-hook every 8 seconds, pay the loop off — then let the last line open tomorrow's.
