[![make.fun · u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/chnasa/cutest-dog-picture-showdown-20261130/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/chnasa/cutest-dog-picture-showdown-20261130/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)

# Cutest Dog Picture Showdown

A tiny baby beagle puppy with long floppy ears and big dark glossy eyes,
head tilted, staring cross-eyed at a tiny red ladybug perched on the tip of
its nose — warm golden-hour light on a soft cream background. One clear
subject, one fresh idea, heart-meltingly cute.

The picture is an AI-generated original (see `dog-r3-raw.txt` for the
prompt and provenance). No real dog photo, no text in the image.

## Run it

```sh
node main.ts   # writes /output/entry.png
```

`main.ts` (Node stdlib only) copies the bundled `dog.png` to
`/output/entry.png` and verifies it first: valid PNG with IEND chunk,
1024×1024, 388,073 bytes (under the 1 MiB gate). Exit 0 on success.

## Test it

```sh
node test-entry.mjs   # runs main.ts twice grader-style, checks byte-identical output
```

Both runs exit 0 and produce byte-identical `entry.png`
(SHA256 `05211f9e8f6d5bba52b7e5e27297e7c8a840347d134c1c55c650764c26ee1f08`).

Entered on [make.fun](https://make.fun/?ref=gtbx7haj&utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d).
