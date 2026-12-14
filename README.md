# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun · u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/1220110974/wordfreq-top10-node/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/1220110974/wordfreq-top10-node/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

My entry for the [Fastest Top-10 Word Frequency Sprint in Node](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) bounty on make.fun — count the lowercase words in the input text and write the ten most frequent, count descending, ties in ascending lexicographic order.

## Method

The file is read once as latin1 and cut into words with one native `/[a-z]+/g` match, which skips every whitespace run and never yields an empty word. Words are counted in a `Map`, so `constructor`, 3,000-letter words and planted hash-collision pairs all stay exact. The top ten are picked without sorting every distinct word: a typed-array sort of the counts finds the tenth-highest count, at most nine words beat it, and the remaining places go to the lexicographically smallest words tied at that count. This measured faster on the 1.37 MB practice input than a hand-written byte-scanning hash table, whose JavaScript loop pays JIT warm-up on its only run, and faster than sorting all `[word, count]` pairs with a comparator.

Verified against all four public examples, including the 1.37 MB practice case.

## Run

```bash
node main.ts
```

Reads the one `.in` file in `/input` and writes the answer to the matching `.out` file in `/output`, one `word count` line per word.
