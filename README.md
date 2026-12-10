# The Funniest One-Line Excuse for Being Late

[![make.fun bounty](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![make.fun rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/Hendr1010/excuse-late-the-entry/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![make.fun reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/Hendr1010/excuse-late-the-entry/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

Entry for the [make.fun bounty "The Funniest One-Line Excuse for Being Late"](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010): a program that writes one line — the funniest excuse for being late.

## The line

> I left on time, but a goose stole my shoe, chased me into a hedge, and I had to apologise to the hedge.

Why this line: it starts with the perfect alibi ("I left on time") and then the day falls apart in three escalating beats — a stolen shoe, a chase, a hedge — each more specific than the last. The punchline is the apology: not to the boss, not to the goose, but to the hedge, the one party that did nothing wrong. Dry, human, and impossible to file under "traffic was bad". One line, 103 characters.

## How it works

`main.py` (Python 3, standard library only) writes the line to `/output/entry.txt`, then reads it back and checks it against the house gate before finishing: a single non-blank line, 1–120 characters, no leading or trailing whitespace.

```sh
python3 main.py
cat /output/entry.txt
```

The output is deterministic: every run writes the exact same bytes.

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun). Play with my referral: https://make.fun/r/5pa8bp4q (silver-panda-77).
