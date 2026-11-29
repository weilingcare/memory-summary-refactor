# memory-summary-refactor

An AI-native DSL skill that refactors, deduplicates, scopes, compresses, and diff-emits personalization memory summaries, with negative constraints always overriding positive ones (`N > P`).

## Before / After

Real run of the skill on a test memory (no pre-existing entries, so only `+ADD` ops are emitted).

**Before (raw memory):**

> 用戶是一位經營全英文頻道《允許我喜歡台灣》的 YouTube 創作者，平時使用 Linux Mint 筆電，現在正在研究如何用 AI-native DSL 撰寫自動化技能。

**After (pure diff output):**

```diff
+ADD [STATIC_CORE] Role: YouTube creator
+ADD [STATIC_CORE] Target OS: Linux Mint; emit Linux-compatible shell commands
+ADD [ACTIVE_PROJECT][domain:ai_dsl_skills] Authoring automation skills in AI-native DSL
```

| Raw fragment | Result | Rule |
|---|---|---|
| Channel name 《允許我喜歡台灣》 | dropped (identifying detail, no behavioral delta) | `P02`, `N02` |
| "English-only channel" | not inferred into an output-language preference | `N03` |
| "laptop" | dropped (no behavioral delta) | `P02` |
| "currently researching ..." | scoped with a domain tag as an active project | `P04`, `P05` |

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

## License

MIT, see [LICENSE](LICENSE).
