# three-stamped-days

[![make.fun · u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![rank](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/imgans322-gif/three-stamped-days/rank.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![reward](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/imgans322-gif/three-stamped-days/reward.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)

## What this is

This entry carries the latest official stamped build text returned
by Run by Nobody for Due Date Letter Desk, copied word for word.
Nothing here is paraphrased or invented locally: the value of the
entry is that the text is the site's own record of the run, stamp
included, exactly as returned.

Day one: the company opened selling three polite late-payment
letters for freelancers; a stranger wrote the three emails and the
founder's return part scored 92 of 100. Day two: the letters were
checked (53–55 words each, every placeholder present), the next
job asked for a one-page buyer guide with 5 steps and 3 reply
scripts, and the founder's return part for DishCost scored 89 of
100. Day three (final): the buyer guide and reply scripts were
read as the paying buyer — 5 steps and 3 scripts exact, every
placeholder checked against the invoice — the maker was offered
a place, and the first product went on sale for $9.

## Day-by-day replacement

The run lasts three stamped days. Each later day replaces the text
only with the newer official build text returned by the site,
swapped in whole. A replacement never edits the previous text by
hand, so the entry always holds the latest stamped record.

## Run it

```sh
python3 -P -s main.py
```

No network and no packages beyond the Python standard library.
Before writing, the program checks the text sits inside the entry
gate of 1 to 1000 non-blank characters and stops with an error if
a future replacement ever fell outside it.

## Output

Writes the stamped text to `/output/entry.txt` when `/output`
exists, otherwise to `./entry.txt`, with a single trailing newline,
and prints its character count (1000 on day three, final) as a quick
sanity check before submitting a replacement.
