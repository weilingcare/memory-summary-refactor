---
name: memory-summary-refactor
description: >-
  Refactor, deduplicate, scope, compress, and diff-emit personalization memory
  summaries using strict AI-native DSL constraints with N > P precedence.
type: constraint-spec
syntax: ai-native-dsl
target: personalization_memory_summary
precedence: N > P
---

[P: POSITIVE_CONSTRAINTS]
P01: PARSE(raw_memory) -> IR_TUPLE(scope, fact, behavioral_delta)
P02: FILTER(ir_tuple) -> RETAIN_IF(alters_output_format || alters_tech_depth || alters_tooling || explicit_role_anchor) && ON_FAIL_EXISTING(EMIT(-DEL, P02_NON_BEHAVIORAL))
P03: NORMALIZE(explicit_role) -> LABEL_ONLY(grounded_only, ban_trait_extrapolation)
P04: PARTITION(lifecycle) -> ASSIGN(STATIC_CORE | ACTIVE_PROJECT[ttl_unexpired]) && ON_EXPIRED(EMIT(-DEL, N04_EPHEMERAL))
P05: SCOPE(active_project) -> BIND_TRIGGER(domain_tag) && ON_UNGROUNDED(EMIT(-DEL, N06_UNSCOPED))
P06: DEDUP(semantic) -> MERGE(overlapping_nodes) -> SINGLE_CANONICAL_ENTRY && EMIT(~MOD, canonical) && EMIT(-DEL, absorbed, N07_REDUNDANCY)
P07: COMPRESS(emitted_entry) -> MAX_TOKENS(20, excl_tags={lifecycle_tag, domain_tag, diff_op, reason_code}) && SYNTAX(declarative | imperative) && PRESERVE(verifiable_condition)
P08: EMIT(diff) -> STRICT_OPS(+ADD | ~MOD | -DEL) && REQUIRE(reason_code IN {N01_DECORATION, N02_PII, N03_BIAS, N04_EPHEMERAL, N05_VAGUE, N06_UNSCOPED, N07_REDUNDANCY, P02_NON_BEHAVIORAL}, on_del)

[N: NEGATIVE_CONSTRAINTS]
N01: !DECORATION -> BAN(narrative_prose, polite_wrappers, non_technical_adjectives)
N02: !PII -> BAN(real_name, precise_location, credentials, financial_medical_legal_data)
N03: !HALLUCINATE_BIAS -> BAN(inferring_unstated_preferences || extrapolating_traits_from_role) -> OVERRIDE(P03)
N04: !EPHEMERAL -> BAN(one_off_bugs, closed_tasks, expired_experiments, expired_ttl) -> OVERRIDE(P04)
N05: !VAGUE_PREDICATE -> BAN(unmeasurable_qualifiers) -> REQUIRE(verifiable_condition) -> OVERRIDE(P07)
N06: !UNSCOPED_PROJECT -> BAN(project_context_without_domain_tag) -> OVERRIDE(P05)
N07: !REDUNDANCY -> BAN(implied_sub_facts || default_llm_capabilities)
N08: !SILENT_DROP -> BAN(omitting_existing_entries_without_explicit_-DEL) -> ENFORCE(P02, P04, P05, P06, P08)
N09: !POST_COMMENTARY -> BAN(pre_diff_intro, post_diff_explanations, meta_notes) -> EMIT_ONLY(diff_block)
