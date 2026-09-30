# Rule Corpus

`resources/examples/` organises rules into MITRE ATT&CK tactic directories.

## Distribution

**Snapshot measured 2026-09-30** (release 2.0.0) by walking the repository tree.
This is a dated observation, not a live claim — it will age, and that is fine. For
the current figure read `INDEX.json`, which is generated from the corpus, or the
README badge, which the CI stamp keeps in sync.

| Tactic directory | Rules |
|---|---:|
| `initial_access` | 56 |
| `execution` | 43 |
| `credential_access` | 35 |
| `impact` | 33 |
| `collection` | 23 |
| `stealth` | 21 |
| `privilege_escalation` | 12 |
| `command_and_control` | 12 |
| `resource_development` | 10 |
| `persistence` | 9 |
| `code_review` | 9 |
| `lateral_movement` | 8 |
| `exfiltration` | 8 |
| `discovery` | 7 |
| `defense_impairment` | 7 |
| `reconnaissance` | 1 |
| **Total** | **294** |

There is no `defense_evasion` directory any more. ATT&CK v19 split Defense Evasion
into Stealth (TA0005) and Defense Impairment (TA0112), and each rule moved to the
tactic ATT&CK assigns to its technique. The previous snapshot (2026-08-20, 253
rules) predates that split.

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

When several actors' rules turned out to share one detection logic, they were
merged into one rule named

```
<tactic>/observed_shared_<technique>_<pattern>.yml
```

for example `exfiltration/observed_shared_t1567_file_sharing_host_burst.yml`. A
shared rule carries every member actor's tag and references, and lists the ids it
replaced under `related` with `type: merged`, so a deployment that pinned an old id
can still find it. Its logic is a generic pattern, not the documented tradecraft of
each listed actor.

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
