# memory-summary-refactor

An AI-native DSL skill that refactors, deduplicates, scopes, compresses, and diff-emits personalization memory summaries, with negative constraints always overriding positive ones (`N > P`).

## Before / After

Illustrative example of the diff output the skill produces.

| Before (raw memory) | After (diff) | Reason |
|---|---|---|
| "User is a really nice person who loves chatting about code" | `-DEL` | `N01_DECORATION` |
| "User's name is John Smith, lives at 12 Elm St." | `-DEL` | `N02_PII` |
| "Fixed a typo bug in login page yesterday" | `-DEL` | `N04_EPHEMERAL` |
| "Prefers Python" / "Likes Python for scripting" / "Uses Python 3.12" | `~MOD` `[STATIC_CORE] Use Python 3.12 for scripts` + `-DEL` x2 | `N07_REDUNDANCY` |
| "Working on a side project" | `-DEL` | `N06_UNSCOPED` |
| "Answers should be detailed" | `~MOD` `Answer in <=5 bullets; include code` | `N05_VAGUE` fixed via verifiable condition |

## Design Highlights

### `N > P` precedence
Positive constraints (`P01`–`P08`) describe what to keep and how to shape it. Negative constraints (`N01`–`N09`) are hard bans that override them. If a rule such as "compress to 20 tokens" conflicts with "no vague predicates", the ban wins and a verifiable condition is required. This makes behavior predictable and auditable.

### `!SILENT_DROP` (N08)
Existing memory entries may never disappear quietly. Every removal must be an explicit `-DEL` with a reason code (`N01`–`N07`, `P02_NON_BEHAVIORAL`). Every change is a traceable diff of `+ADD`, `~MOD` or `-DEL`, so nothing is lost without a record. Output is the diff block only (`N09`), with no commentary.

## Installation

### Antigravity (global)
```bash
git clone https://github.com/weilingcare/memory-summary-refactor.git ~/.antigravity/skills/memory-summary-refactor
```

### Claude Code (global)
```bash
git clone https://github.com/weilingcare/memory-summary-refactor.git ~/.claude/skills/memory-summary-refactor
```
