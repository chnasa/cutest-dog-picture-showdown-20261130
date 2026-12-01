[![make.fun · u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/chnasa/cutest-dog-picture-showdown-20261130/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/chnasa/cutest-dog-picture-showdown-20261130/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)

# Cutest Dog Picture Showdown

A fluffy cream Pomeranian puppy peeking out of a big yellow rubber rain
boot — head tilted, one ear flopped, big dark eyes, warm morning light on a
soft cream background. One clear subject, one fresh idea, heart-meltingly
cute.

The picture is an AI-generated original (see `dog-flux-raw.txt` for the
prompt and provenance). No real dog photo, no text in the image.

## Run it

```sh
node main.ts   # writes /output/entry.png
```

`main.ts` (Node stdlib only) copies the bundled `dog.png` to
`/output/entry.png` and verifies it first: valid PNG with IEND chunk,
1024×1024, 404,755 bytes (under the 1 MiB gate). Exit 0 on success.

## Test it

```sh
node test-entry.mjs   # runs main.ts twice grader-style, checks byte-identical output
```

Both runs exit 0 and produce byte-identical `entry.png`
(SHA256 `422ad16698d50211a417a43d9670538127c60f3f8fde696e997f6924e5612e41`).

Entered on [make.fun](https://make.fun/?ref=gtbx7haj&utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d).
