# Rule Corpus

`resources/examples/` organises rules into MITRE ATT&CK tactic directories.

## Distribution

**Snapshot measured 2026-08-20** by walking the repository tree. This is a dated
observation, not a live claim — it will age, and that is fine. For the current
figure read `INDEX.json`, which is generated from the corpus, or the README
badge, which the CI stamp keeps in sync.

| Tactic directory | Rules |
|---|---:|
| `initial_access` | 60 |
| `execution` | 38 |
| `impact` | 30 |
| `credential_access` | 29 |
| `collection` | 23 |
| `defense_evasion` | 16 |
| `privilege_escalation` | 11 |
| `code_review` | 9 |
| `exfiltration` | 9 |
| `command_and_control` | 8 |
| `lateral_movement` | 6 |
| `persistence` | 6 |
| `resource_development` | 5 |
| `discovery` | 3 |
| **Total** | **253** |

The shape is lopsided on purpose: `initial_access` and `execution` together are
roughly a third of the corpus, because that is where the observed activity feeding
it concentrates. `discovery` and `lateral_movement` being thin is a real coverage
gap, not a rounding artefact — the `threat-coverage-gap-analyzer` skill exists to
keep that visible.

`code_review` is not an ATT&CK tactic. It holds rules that match on source-level
patterns rather than telemetry, and it is kept beside the tactic directories rather
than inside one because it answers a different question.

## Naming

Rules that encode activity attributed to a named actor use:

```
<tactic>/observed_<actor>_<technique>.yml
```

for example `initial_access/observed_cl0p_t1190.yml`. The `observed_` prefix is
load-bearing: it marks a rule derived from reported activity, as distinct from a
generic technique rule. A rule without it makes no attribution claim.

## What keeps the corpus honest

| Check | Where | What it prevents |
|---|---|---|
| Corpus-wide validation | `tests/test_sigma_validate_rule_corpus.py` | A rule landing that pySigma cannot parse |
| Duplicate detection | `scripts/duplicate_rule_check.py` | The same detection arriving twice under different names |
| Index consistency | `tests/test_index_consistency.py` | The index drifting from what is on disk |
| Changelog claim check | `tests/test_changelog_corpus_claim.py` | The changelog stating a rule count the tree does not have |
| Coverage gate | `scripts/coverage_gate.py` | Silent erosion of test coverage |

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
