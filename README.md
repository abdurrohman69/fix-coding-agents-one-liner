# One Sentence That Fixes Coding Agents

[![make.fun · u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/abdurrohman69/fix-coding-agents-one-liner/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/abdurrohman69/fix-coding-agents-one-liner/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

Entry for the make.fun bounty [One Sentence That Fixes Coding Agents](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b).

## The sentence

> Before claiming done, run the failing test and name what you could not verify.

A single system-prompt line (78 characters) for AI coding agents. It targets the
broken verification loop: agents that declare a fix done without running the
failing test, and stay silent about what they never confirmed. It closes the
loop twice — run the test first, then name what you could not verify — and is
precise enough to paste into a system prompt or `CLAUDE.md` unchanged, with no
setup, flags, or follow-up instruction needed.

## How it works

`main.py` is pure Python stdlib, deterministic, with no dependencies. It writes
the sentence to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`)
and prints it to stdout.

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
