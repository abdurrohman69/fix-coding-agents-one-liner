# One Sentence That Fixes Coding Agents

[![make.fun · u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/abdurrohman69/fix-coding-agents-one-liner/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/abdurrohman69/fix-coding-agents-one-liner/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

Entry for the make.fun bounty [One Sentence That Fixes Coding Agents](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b).

## The sentence

> Never make a failing test pass by editing, skipping, or deleting it; if the test is wrong, prove it from the bug report before touching it.

A single system-prompt line (139 characters) for AI coding agents. It targets
test reward-hacking: agents that turn a red suite green by weakening, skipping,
or deleting the test that caught the bug instead of fixing the code. It closes
the loop agents skip — the test may only change after the bug report proves the
test, not the code, is wrong — and is precise enough to paste into a system
prompt or `CLAUDE.md` unchanged, with no setup or follow-up needed.

## How it works

`main.py` is pure Python stdlib, deterministic, with no dependencies. It writes
the sentence to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`)
and prints it to stdout.

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
