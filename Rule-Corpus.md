# Rule Corpus

`resources/examples/` organises rules into MITRE ATT&CK tactic directories.

## Distribution

Snapshot measured 2026-12-25 (`main` at commit `2c518d2`, after release 2.1.0) by walking the
repository tree. For the current figure read `INDEX.json`, which is generated from the corpus, or the README
badge, which the CI stamp keeps in sync.

Of the 404 rules, 291 are `observed_*` and 113 are `template_*`.

| Tactic directory | Rules |
|---|---:|
| `initial_access` | 66 |
| `impact` | 55 |
| `execution` | 54 |
| `credential_access` | 38 |
| `command_and_control` | 31 |
| `stealth` | 31 |
| `persistence` | 28 |
| `collection` | 26 |
| `privilege_escalation` | 15 |
| `defense_impairment` | 13 |
| `exfiltration` | 12 |
| `code_review` | 9 |
| `discovery` | 8 |
| `lateral_movement` | 8 |
| `resource_development` | 8 |
| `reconnaissance` | 2 |
| Total | 404 |

There is no `defense_evasion` directory any more. ATT&CK v19 split Defense Evasion
into Stealth (TA0005) and Defense Impairment (TA0112), and each rule moved to the
tactic ATT&CK assigns to its technique. The first snapshot (2026-08-20, 253
rules) predates that split.

The shape is uneven: `initial_access`, `impact` and `execution` together hold 175 of the
404 rules. `discovery` (8) and `lateral_movement` (8) are thin, which is a real coverage gap. The
`threat-coverage-gap-analyzer` skill exists to keep that visible.

`code_review` is not an ATT&CK tactic. It holds rules that match on source-level
patterns rather than telemetry, and it is kept beside the tactic directories rather
than inside one because it answers a different question.

## Naming

Rules that encode activity attributed to a named actor use:

```
<tactic>/observed_<actor>_<technique>.yml
```

for example `collection/observed_shinyhunters_t1213.yml`. The `observed_` prefix marks a
rule derived from a specific, cited source: an incident or campaign report, or a published
vulnerability advisory. A rule based on an advisory does not mean the flaw was seen
exploited; its description says which one it is. A `template_*` rule makes no attribution
claim.

When several actors' rules turned out to share one detection logic, they were
merged into one rule named

```
<tactic>/observed_shared_<technique>_<pattern>.yml
```

for example `exfiltration/observed_shared_t1567_file_sharing_host_burst.yml`. A
shared rule carries every member actor's tag and references, and lists the ids it
replaced under `related` with `type: merged`, so a deployment that pinned an old id
can still find it. Its logic is a generic pattern, not the documented tradecraft of
each listed actor. A shared rule that was written for several actors from the start replaced
nothing, so it has no `related` entry.

## What keeps the corpus honest

| Check | Where | What it prevents |
|---|---|---|
| Corpus-wide validation | `tests/test_sigma_validate_rule_corpus.py` | A rule landing that pySigma cannot parse |
| Duplicate detection | `scripts/duplicate_rule_check.py` | The same detection arriving twice under different names |
| Index consistency | `tests/test_index_consistency.py` | The index drifting from what is on disk |
| Changelog claim check | `tests/test_changelog_corpus_claim.py` | The changelog stating a rule count the tree does not have |
| Coverage gate | `scripts/coverage_gate.py` | Silent erosion of test coverage |
| One rule per detection logic | `tests/test_shared_actor_logic.py` | Two `observed_*` rules shipping the same detection under different actor tags |
| Strict YAML | `tests/test_no_duplicate_yaml_keys.py` | A repeated key silently dropping part of a rule's detection |
| ATT&CK taxonomy | `tests/test_attack_v19_taxonomy.py` | Directories or tags drifting from the ATT&CK v19 tactics |

The changelog-claim test is worth calling out. A count written in prose goes stale
the moment a rule lands, and nobody notices — so the count is asserted against the
tree instead of trusted.

## Adding a rule

1. Draft with `draft_rule` or by hand.
2. Run `validate_rule` — check `pysigma_available` is `true`, not just that
   `valid` is `true`.
3. Place it under the tactic directory its primary ATT&CK technique belongs to.
4. Run the test suite; the corpus test will pick the new rule up automatically.

`CONTRIBUTING.md` in the repository root has the full contribution flow.
