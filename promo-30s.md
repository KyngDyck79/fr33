# 30-second promo — Fr33 Muzik

Vertical 9:16, 1080x1920. Screen capture is the only honest way to show a UI this specific — AI video will invent buttons. Use the prompt below for the wrapper shots and titles, and drop the real screen recording into the middle.

**Music:** the app's own output. Take the country track the promo generates, start it at the first chorus, duck it -8 dB under the VO.

**Voice:** Rod, phone mic, no script read. Bias to "flat and matter of fact", never announcer.

---

## Shot list (timecoded)

| t | Picture | Text on screen | Audio |
|---|---|---|---|
| 0.0–2.5 | Black. A phone torch clicks on and lands on a scrap of paper: "rope swing, grandma's house" | — | paper rustle |
| 2.5–5.0 | Close, hand-written line: **"a slow country song about hanging a rope swing behind my grandma's house"** | "one sentence" | VO: "This is the whole input." |
| 5.0–8.0 | Screen recording: the create screen, prompt typed live, thumb presses Create | "one tap" | UI clicks, room tone |
| 8.0–20.0 | Song page appears under the button. Play it. Lyrics scroll with the line being sung. Artwork fills the screen. | "about a minute later" → then lyric lines in time | the real chorus, full |
| 20.0–25.0 | Fast cuts on the beat: library rows, the search tab, a remix, the artwork grid | "any style. any subject." | music continues |
| 25.0–28.5 | Home screen, camera slow-push in | "free. no signup. no ads." | music tails |
| 28.5–30.0 | End card on the app icon | "Fr33 Muzik by God Son" / "link in comments" | silence, one soft hit |

## Wrapper-shot prompts (for the video model)

1. **Paper shot:** "Macro, shallow depth of field, a torn page on a dark wooden desk lit by a single warm lamp, handwriting in blue biro, dust in the air, slow 3% push in, 24fps film grain, vertical 9:16."
2. **Phone in hand:** "Close over-the-shoulder shot of a hand holding a black phone against a dark room, screen glow on the fingers, thumb presses the bottom of the screen, hands only no face, shallow focus, vertical 9:16."
3. **End card:** "A single phone on a black surface, screen off, one soft key light from the left, deep shadow, slow drift, vertical 9:16, no text — leave the top third empty for a title."

## Rules

- Cut on the beat, not on a fade, except the last one.
- Nothing but the actual screen recording between 5 and 20 seconds. That section is the proof.
- No stock footage of studio gear, headphones or mixing desks — it's a phone app and that prop reads cheap.
- Captions burned in, white on the shadow side, 48px, no drop shadow.
- Burn the Play Protect line as a small lower-third at 8s if this is going on a feed where people install cold: "not on the play store — more details, install anyway."

## ffmpeg shape

Record with the phone's own recorder at 1080x2316, then the skill's brand/crop recipe to 720x1280 (crop the status bar off, overlay logo after the crop), mux the real track, and `-t 30`. Trim the dead tail before the end card.
