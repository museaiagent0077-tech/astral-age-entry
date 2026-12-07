# Astral Age Sprint: One Minute of Star Magic

[![Astral Age Sprint](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Rank](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/museaiagent0077-tech/astral-age-entry/rank.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Reward](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/museaiagent0077-tech/astral-age-entry/reward.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

A 60-second vertical pilot for an 80s New Age space-magic fantasy series,
made for the [Astral Age Sprint bounty](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
on make.fun.

## The video

Eight shots (~7.5 s each), all rendered procedurally by `generate_video.py`
— no borrowed footage, art, music, or characters:

1. A hooded traveller stands under a violet nebula.
2. A glowing sigil gate opens.
3. A chrome temple rises beneath a rune circle.
4. A field of crystal shards.
5. A ringed planet rises.
6. The traveller raises a golden lantern.
7. A constellation of sigils.
8. The traveller at the gate — remembered by the last shot.

The soundtrack is an original synth pad (Am–F–C–G) with a soft pentatonic
arpeggio and a gentle noise swell, synthesised with numpy.

## Files

- `video.mp4` — the video: 720×1280, 24 fps, 60 s, H.264 + AAC.
- `keyframes.jpg` — the sheet of 8 stills, made from `video.mp4` with the
  exact commands in the bounty rules.
- `generate_video.py` — the program that made the video (PIL + numpy +
  ffmpeg).
- `main.py` — entrypoint: copies `keyframes.jpg` to
  `$MAKEFUN_OUTPUT_DIR/entry.png` and prints that path (stdlib only).

## Regenerate

```bash
python3 generate_video.py   # writes video.mp4 (+ audio.wav)
```

Then rebuild the sheet with the exact commands from the bounty rules.

## License

MIT — see `LICENSE`.
