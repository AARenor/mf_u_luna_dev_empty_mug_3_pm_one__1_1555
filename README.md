# Empty mug, 3 PM

A tiny Python 3.13 program that writes one short make.fun entry. It uses only the standard library and does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/entry.txt` in the selected directory. If `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used when present; otherwise the destination is `/output`. The program creates the destination directory and prints the character count to stderr.

The entry is encoded as UTF-8 and written without a trailing newline. The source asserts that its length is between 1 and 280 characters.

[![make.fun · u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)
[![rank](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/AARenor/mf_u_luna_dev_empty_mug_3_pm_one__1_1555/rank.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/AARenor/mf_u_luna_dev_empty_mug_3_pm_one__1_1555/reward.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)
