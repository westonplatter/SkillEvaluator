# Tier 1 Quality Config: Remaining Rules Implementation Plan

> **For agentic workers:** Rule rows are numbered **R1–R33** and decisions **D1–D6**. If a row contradicts the code you find, stop and report the mismatch. Don't improvise.

## Status as of 2026-11-30

Re-checked against `NVIDIA/SkillEvaluator` `main` at `38cb609a`. This plan was written against `914c15c`; 152 commits have landed since.

| Dimension       | Rows | Moved upstream          | Still hard-coded                      |
|-----------------|------|-------------------------|---------------------------------------|
| Efficiency      | 7    | R2, R4, R5              | R1, R3, R6, R7                        |
| Discoverability | 7    | R8, R9, R10, R11, R12   | R13, R14                              |
| Correctness     | 19   | R15, R24, R27, R29, R30 | R16-R23, R25, R26, R28, R31, R32, R33 |
| **Total**       | 33   | **13**                  | **20**                                |

The 13 moved rows arrived in one upstream change (#885, "Stop quality-check penalizing skills written in Russian or Chinese"; see the CHANGELOG entry that starts "`quality-check` recognizes English, Russian, and Chinese vocabulary"). Their keys are not always the ones this plan chose, so the inventory below now shows the upstream key.

What this changes for the remaining 20 rows:

- **The loader has a new shape.** `_RULE_SECTIONS` maps each rule to a dict of settings, not a `(key, validator)` tuple, and shares `_TERMS`, `_MARKERS` and `_validate_headings`. A rule can have several settings. The old branch's loader code does not apply.
- **`origin/claude/quality-config-efficiency` is obsolete.** Its table refactor, and the Efficiency and Discoverability rules it carries, are replaced by the upstream versions. For R1, R3, R6, R7, R13 and R14, read its code for the rule logic only. Do not cherry-pick; it targets the old loader.
- **Rules can carry a `headings` setting.** Upstream added `headings` to `action_verbs`, `examples`, `script_docs` and `purpose_heading`. That drops Global Constraint 3 (option C). See the note under the constraints.
- **Matching is Unicode-aware.** Terms and headings are matched with Unicode word boundaries and canonical equivalence, and term lists include Russian and Chinese. New terms lists should follow the same `matching=` options as their neighbours.
- **Decisions D1-D6:** D4 and D5 are settled by upstream. D3 is settled as option A (append `: {value}`, the #611 and #944 format). D2 is settled as option B: every rule has a suggestion. D6 is settled as option A (two rules). D1 is still open. See "Decision status".

**Goal:** Move every remaining hard-coded Tier 1 dimension deduction (Efficiency, Discoverability, Correctness) into `src/skillevaluator/config/quality-default.yaml`. With no custom file, scores and findings must stay the same, except for the `finding_id` changes D3 allows.

**Starting point:** `main` at `38cb609a` (updated 2026-11-30; the plan was first written against `914c15c`, where #611 had merged as `0f3d980`). Reliability and 13 of the 33 rows are already in YAML. The unmerged branch `origin/claude/quality-config-efficiency` is superseded; see the Status section above.

**Out of scope:** dimension weights, grade bands, the pass bar (`QUALITY_DEFAULT_MIN_SCORE`), `QUALITY_CHARS_PER_TOKEN`, per-rule severity, and the `expected_headers` parser. Leave all of these as they are.

---

## Global Constraints

Follow the pattern set by #213, #336 and #611.

1. Each rule moves `points`, `message`, `suggestion` and the data that defines what it looks for (word lists, thresholds, markers, extensions).
2. **Severity stays in code.** So do matching algorithms (regexes, skill-type detection, the instruction-section extraction) and the directory lists used for skill-type detection (`EXECUTABLE_SKILL_DIRS`, `QUALITY_RESOURCE_DIRS`).
3. **Superseded by upstream.** This plan chose option C: the instruction headings `## Instructions` / `## Usage` stay in code. Upstream went the other way and added a `headings` setting to `action_verbs`, `examples`, `script_docs` and `purpose_heading`. For the remaining rules, follow upstream: a rule that looks for a heading takes a `headings` list.
4. `points: 0` turns a rule off. When it is 0, the call site must skip `dim.deduct()`, as `reserved_name` does (`quality_score.py:597`). This matters most for error-level rules, because an error finding fails the run.
5. A custom file overlays the packaged values sparsely: an omitted key keeps the packaged value, and a list replaces the packaged list.
6. The packaged YAML must list every rule with every key.
7. Preserve current behavior even where it's odd. Note any oddity in a YAML comment, and fix nothing in this plan.
8. Computed values are appended to the configured message as `"{message}: {value}"`, the #611 format (see D3).
9. Each PR adds one CHANGELOG entry under Unreleased. It must say that the packaged `quality_config` digest changes, list any `finding_id` changes, and say that scores are unchanged.
10. Docs live in `docs/tier1-reference.mdx`. The branch's edits target `docs/tier1-validation.mdx`; don't apply them there.
11. Sign off commits (`git commit -s`). Push only the working branch. Open each PR as a draft.

## Decisions (defaults; change them here before executing)

| #   | Decision                                                                                           | Default                                                                                                                      | Rows               |
|-----|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|--------------------|
| D1  | Three rules can never fire, because skill-type detection already guarantees the condition is false | Move them as they are, add a YAML comment saying they can't fire, and record them for the follow-up list. Don't delete them. | R22, R23, R28      |
| D2  | Two rules have no suggestion today                                                                 | Write a suggestion for R23, as upstream did for R29. No `suggestion: null`; every rule has text.                             | R23, R29           |
| D3  | Some messages have a computed value in the middle                                                  | Move the value to the end: `"{message}: {value}"`. Accept the new `finding_id`s and list them in the CHANGELOG.              | R18, R19, R29, R31 |
| D4  | `## Purpose` duplicates the `expected_headers` mechanism                                           | Keep it as its own Discoverability rule with a `heading` setting.                                                            | R12                |
| D5  | The examples markers also set the `has_examples` metric                                            | Set `has_examples` from the configured markers whatever `points` is.                                                         | R15                |
| D6  | Author and tags are emitted by one loop with generated text                                        | Split them into two rules, each with fixed message and suggestion text equal to today's generated strings.                   | R32, R33           |

### D1 options: rules that can never fire (R22, R23, R28)

| Option                  | What it means                                                                                                          | Principle                                         | Trade-off                                                                                                             |
|-------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **A. Delete them**      | Remove the three checks. Add a test that pins the skill-type detection guarantee that makes them unreachable.          | Dead-code removal / YAGNI                         | Scores can't change. Removes a follow-up issue, and R23 no longer needs D2.                                           |
| B. Keep as an invariant | Replace each check with an `assert`, or a log line if the impossible state ever happens. Leave them out of the config. | Design by contract; keep the public surface small | Documents the assumption, but adds code that never runs                                                               |
| C. Move as planned      | Add them to the YAML with a "can't fire" comment                                                                       | Uniformity: every deduction is configurable       | Adds three public keys that do nothing. Once custom files set them, removing them is a breaking change (Hyrum's law). |

Recommend A.

### D2 options: rules with no suggestion (R23, R29)

| Option                            | What it means                                       | Principle                                           | Trade-off                                                                                     |
|-----------------------------------|-----------------------------------------------------|-----------------------------------------------------|-----------------------------------------------------------------------------------------------|
| A. Allow `suggestion: null`       | The loader accepts null for every rule              | Model reality; don't invent content                 | Every rule's schema gets a nullable field to serve one or two rules                           |
| **B. Write a suggestion for R29** | Add real suggestion text. R23 goes away under D1-A. | Uniform schema; make invalid states unrepresentable | R29's `finding_id` changes, but D3 already changes it, so the extra churn is close to nothing |
| C. Nullable only where declared   | Only rules that opt in may use null                 | Least privilege                                     | More loader complexity than the problem is worth                                              |

**Decision: B.** Every rule has a suggestion, so the schema stays uniform and the loader needs no `suggestion: null` path. Upstream wrote one for R29. For R23 (`scripts_dir_empty`), the message stays as it is and the suggestion is:

```yaml
scripts_dir_empty:
  points: 10
  message: "scripts/ or tools/ exists but contains no .py, .sh, .mjs, .cjs or .js files"
  suggestion: "Add at least one .py, .sh, .mjs, .cjs or .js script to the directory, or remove the directory if the skill needs no scripts"
```

R23's `finding_id` changes because the suggestion is part of the hash. The check can never fire (D1), so no real report changes. If D1-A deletes the rule, the text goes with it.

### D3 options: computed values in the middle of a message (R18, R19, R29, R31)

R13 and R14 already end with the value, so this decision doesn't affect them.

| Option                          | What it means                                                                                | Principle                                 | Trade-off                                                                                                     |
|---------------------------------|----------------------------------------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **A. Append `: {value}`**       | Matches the #611 format                                                                      | Consistency with the existing contract    | Four `finding_id`s change once, and the CHANGELOG lists them                                                  |
| B. Named placeholders           | e.g. `"XML tags in frontmatter field '{field}' …"`. The loader rejects unknown placeholders. | Backward compatibility; fail fast at load | `finding_id`s stay the same, but the config becomes a template language that needs validation, docs and tests |
| C. Value in structured metadata | The message stays fixed text, and the value goes into finding metadata                       | Separate data from presentation           | Biggest change: reporters must render the metadata, and `finding_id` semantics change                         |

**Decision: A.** Follow the #611 and #944 precedent: the YAML holds fixed text and the code appends `: {value}`. Quality findings aren't in suppression baselines, so changing the ids costs little.

### D4 options: `## Purpose` duplicates `expected_headers` (R12)

| Option                           | What it means                                                                                          | Principle                                      | Trade-off                                                                |
|----------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------|
| A. Own rule with `heading`       | Keep the default                                                                                       | Single responsibility: one rule, one dimension | Two ways to require a heading                                            |
| B. Generalize `expected_headers` | Add a `discoverability.expected_headers` list that uses the same parser                                | DRY: one mechanism                             | Changes the `expected_headers` parser, which this plan puts out of scope |
| **C. A, plus a conflict check**  | The loader raises an error, or warns, if `## Purpose` also appears in Reliability's `expected_headers` | Fail fast on conflicting config                | One small validator instead of only a YAML comment                       |

Recommend C.

### D5 options: the examples markers also set `has_examples` (R15)

| Option                                                                 | What it means                                  | Principle                                              | Trade-off                                                           |
|------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------|---------------------------------------------------------------------|
| **A. The metric follows the configured markers, whatever `points` is** | The default                                    | Separate measurement from scoring; one source of truth | `has_examples` can mean different things in different orgs' configs |
| B. The metric uses fixed markers in code                               | Only the deduction uses the configured markers | Metrics stay comparable across configs                 | Two marker lists that can drift apart                               |
| C. `points: 0` turns off both                                          | Off means off                                  | Least surprise for the person writing the config       | The metric quietly disappears for anyone who silences the rule      |

Recommend A, unless `has_examples` gets compared across repos or dashboards. In that case, choose B.

### D6 options: author and tags come from one loop (R32, R33)

| Option                      | What it means                                                                                                                                | Principle                              | Trade-off                                                                                                           |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| **A. Two fixed rules**      | The default: `spec_author` and `spec_tags`                                                                                                   | Explicit over clever                   | Adding a recommended field later needs code                                                                         |
| B. One data-driven rule     | `spec_fields.fields: [{name: author, suggestion: …}, {name: tags, suggestion: …}]` plus a shared message with `: 'metadata.{name}'` appended | Open/closed: add a field without code  | A nested list needs a slightly larger validator. Like A, it keeps today's text, so the `finding_id`s stay the same. |
| C. Points only              | Make only `points` configurable; the field list stays in code as a fact about SKILL_SPEC                                                     | Config for policy, code for spec facts | Doesn't follow Global Constraint 1 (move the detection data)                                                        |

**Decision: A.** Two rules, `spec_author` and `spec_tags`. Each has its own `points`, `message` and `suggestion` in `quality-default.yaml`, so `points: 0` turns one off without the other. The messages and suggestions equal today's generated text, so the `finding_id`s stay the same. Adding a third recommended field later needs a code change.

## Decision status

| #   | Decision                                  | Status after the upstream changes                                                                                                                                    |
|-----|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| D1  | Rules that can never fire (R22, R23, R28) | **Open.** All three are still in the code. Not moved, not deleted.                                                                                                   |
| D2  | Rules with no suggestion (R23, R29)       | **Settled**: option B. R29 has upstream's text. R23 gets one (see the D2 section).                                                                                   |
| D3  | Computed value in mid-message             | **Settled**: option A, following #611 and #944. Upstream already did it for R29. R18, R19 and R31 are still hard-coded and will append `: {value}`.                  |
| D4  | `## Purpose` and `expected_headers`       | **Settled, with a different outcome**: upstream kept it as its own rule (`purpose_heading`, with a `headings` list), option A. No conflict check was added.          |
| D5  | `has_examples` and the markers            | **Settled**: option A. `has_examples` follows the configured markers and headings whatever `points` is.                                                              |
| D6  | Author and tags loop (R32, R33)           | **Settled**: option A. Two separate rules, `spec_author` and `spec_tags`, each with its own `points`, `message` and `suggestion`.                                    |

If you take every recommendation for the decisions that are still open (D1), the `refactor` rows left are R18, R19, R31, R32 and R33. R22, R23 and R28 become deletions, and the plan no longer needs the `suggestion: null` loader change. D1-A changes behavior, so choosing it needs an exception to Global Constraint 7.

## Rule Inventory

Columns:
- **Status:** `done` means the rule is already in `quality-default.yaml`. `planned` means move it as described. `refactor` means it needs a rework before it can move, set by the decision named in Comments.
- **Settings** lists the YAML keys besides `points`/`message`/`suggestion`. "Appends" names the computed value added to the message as `"{message}: {value}"`.
- **Sev** stays in code.

| #   | Dim             | Status   | Key                        | Pts | Sev       | Fires when                                         | Settings                                                           | Comments                                                                                                                                                                                                                  |
|-----|-----------------|----------|----------------------------|-----|-----------|----------------------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     | Reliability     | done     | `expected_headers[0]`      | 5   | info      | no `## Prerequisites`                              | alt: `## Requirements`                                             | —                                                                                                                                                                                                                         |
|     | Reliability     | done     | `expected_headers[1]`      | 5   | info      | no `## Limitations`                                | —                                                                  | —                                                                                                                                                                                                                         |
|     | Reliability     | done     | `expected_headers[2]`      | 5   | info      | no `## Troubleshooting`                            | alt: `## Common Issues`, `## FAQ`                                  | —                                                                                                                                                                                                                         |
|     | Reliability     | done     | `error_handling.mentioned` | 10  | info      | no error terms in SKILL.md                         | `terms` (17 words)                                                 | —                                                                                                                                                                                                                         |
|     | Reliability     | done     | `error_handling.scripts`   | 5   | info      | script lacks handling                              | `markers` (6); appends files                                       | Lists only the first 3 files                                                                                                                                                                                              |
|     | Reliability     | done     | `error_handling.lib`       | 5   | info      | lib lacks handling                                 | `markers` (5); appends files                                       | Lists only the first 3 files                                                                                                                                                                                              |
|     | Efficiency      | done     | `token_budget`             | 15  | warning   | tokens > limit                                     | `max_tokens: 5000`; appends estimate                               | Frontmatter counts toward tokens; message must stay short (reports cut at 160 chars)                                                                                                                                      |
|     | Discoverability | done     | `description_too_short`    | 20  | warning   | description < min                                  | `min_chars: 20`; appends length                                    | A null description is counted as the 4-char text "None"                                                                                                                                                                   |
|     | Discoverability | done     | `description_too_long`     | 5   | info      | description > max                                  | `max_chars: 200`; appends length                                   | —                                                                                                                                                                                                                         |
|     | Correctness     | done     | `reserved_name`            | 15  | **error** | name has a reserved word                           | `terms: [anthropic, claude]`; appends matches                      | The schema check keeps its own reserved list, so the two can disagree                                                                                                                                                     |
| R1  | Efficiency      | planned  | `line_repetition`          | 10  | info      | unique non-empty lines < 70%                       | `min_unique_ratio: 0.7`                                            | Counts frontmatter lines; needs `_validate_ratio` from the branch                                                                                                                                                         |
| R2  | Efficiency      | done     | `action_verbs`             | 15  | warning   | instruction section has no action verb             | `terms`, `headings`                                                | Done upstream. It adds a `headings` setting, so Global Constraint 3 (option C) was not followed. Terms now include Russian and Chinese                                                                                    |
| R3  | Efficiency      | planned  | `list_format`              | 5   | info      | instruction section has no list marker             | `markers: ["- ", "1.", "* "]`                                      | Remove `headings` (option C); `## Instructions for setup` or `### Instructions` empty the section and skip `## Usage`. Upstream now requires Markdown list syntax in the parsed section, but the rule is still hard-coded |
| R4  | Efficiency      | done     | `buzzwords`                | 5   | info      | buzzword anywhere in file                          | `terms`                                                            | Done upstream under this key, with Russian and Chinese terms                                                                                                                                                              |
| R5  | Efficiency      | done     | `reference_names`          | 5   | info      | `references/*.md` stem is vague, numeric, or short | `terms`, `min_chars: 4`, `min_unspaced_chars: 2`; appends filename | Done upstream. `min_unspaced_chars` is new: it covers names written without spaces                                                                                                                                        |
| R6  | Efficiency      | planned  | `nested_references`        | 10  | warning   | a reference links to another .md                   | none; appends filename                                             | Zero-setting rule; needs `PlainRule` from the branch                                                                                                                                                                      |
| R7  | Efficiency      | planned  | `non_doc_reference`        | 5   | info      | code/data file in `references/`                    | `suffixes` (7); appends filename                                   | Suffix match is case-sensitive; **crashes if `references` is a file** (`iterdir`)                                                                                                                                         |
| R8  | Discoverability | done     | `trigger_words`            | 10  | info      | description has no trigger word                    | `terms`                                                            | Done upstream under this key (the plan called it `missing_trigger`), with Russian and Chinese terms                                                                                                                       |
| R9  | Discoverability | done     | `vague_words`              | 15  | warning   | description has vague words                        | `terms`                                                            | Done upstream, with Russian and Chinese terms                                                                                                                                                                             |
| R10 | Discoverability | done     | `person_phrases`           | 15  | warning   | description uses I/you/we                          | `terms`                                                            | Done upstream under this key (the plan called it `first_or_second_person`), with Russian and Chinese terms                                                                                                                |
| R11 | Discoverability | done     | `broad_description`        | 5   | info      | > 100 chars, generic term, no negative term        | `longer_than: 100`, `terms`, `negatives`                           | Done upstream. `negatives` is matched as a regex; AND/NOT logic stays in code                                                                                                                                             |
| R12 | Discoverability | done     | `purpose_heading`          | 5   | info      | no `## Purpose`                                    | `headings`                                                         | Done upstream. D4 went to option A (own rule, a `headings` list). No conflict check against `expected_headers` exists                                                                                                     |
| R13 | Discoverability | planned  | `name_too_short`           | 10  | warning   | folder name < 5 chars                              | `min_chars: 5`; appends name                                       | Checks folder name, not frontmatter name; the name is already at the end of the message, so the `finding_id` doesn't change                                                                                               |
| R14 | Discoverability | planned  | `name_convention`          | 10  | warning   | folder name fails `^[a-z][a-z0-9_-]*$`             | none; appends name                                                 | Same `finding_id` note as R13; regex disagrees with R19 and the schema (allows `_`)                                                                                                                                       |
| R15 | Correctness     | done     | `examples`                 | 5   | info      | no example marker and no `## Examples`             | `markers`, `headings`                                              | Done upstream. D5 went to option A: `has_examples` follows the configured markers and headings whatever `points` is                                                                                                       |
| R16 | Correctness     | planned  | `windows_paths`            | 10  | warning   | `scripts\…`-style path                             | `dirs: [scripts, references, assets]`                              | Build the regex from `dirs` in code, escaping each entry                                                                                                                                                                  |
| R17 | Correctness     | planned  | `readme_reference`         | 5   | warning   | SKILL.md links an existing README.md               | none                                                               | `README.md` stays in code                                                                                                                                                                                                 |
| R18 | Correctness     | refactor | `xml_frontmatter_field`    | 15  | **error** | XML tag in another frontmatter field               | none; appends field                                                | D3: field is mid-message, so `finding_id` changes; only the first field is reported                                                                                                                                       |
| R19 | Correctness     | refactor | `name_format`              | 15  | **error** | name fails `^[a-z0-9-]+$`                          | none; appends name                                                 | D3: `finding_id` changes; `my_skill--` passes here but fails the schema                                                                                                                                                   |
| R20 | Correctness     | planned  | `name_xml`                 | 15  | **error** | XML tag in name                                    | none                                                               | Error-level: test that `points: 0` gives no HIGH finding                                                                                                                                                                  |
| R21 | Correctness     | planned  | `description_xml`          | 15  | **error** | XML tag in description                             | none                                                               | Error-level: same test as R20                                                                                                                                                                                             |
| R22 | Correctness     | refactor | `scripts_dir_missing`      | 25  | **error** | script skill has no scripts/tools dir              | none                                                               | **D1: can never fire**; candidate for deletion instead of moving                                                                                                                                                          |
| R23 | Correctness     | refactor | `scripts_dir_empty`        | 10  | warning   | scripts dir has no executables                     | none                                                               | **D1: can never fire**; D2: suggestion written (see the D2 section)                                                                                                                                                       |
| R24 | Correctness     | done     | `script_docs`              | 10  | warning   | no scripts table                                   | `markers`, `headings`                                              | Done upstream under this key (the plan called it `scripts_table`)                                                                                                                                                         |
| R25 | Correctness     | planned  | `run_script`               | 10  | warning   | no `run_script` mention                            | `markers: ["run_script"]`                                          | Node-only exemption stays in code. Still a literal `10` upstream, even though its neighbour R24 moved                                                                                                                     |
| R26 | Correctness     | planned  | `lib_pyproject`            | 10  | warning   | lib skill has no pyproject.toml                    | none                                                               | —                                                                                                                                                                                                                         |
| R27 | Correctness     | done     | `api_docs`                 | 10  | warning   | lib skill has no import/API docs                   | `terms`                                                            | Done upstream. Explicit Python imports also count as API documentation                                                                                                                                                    |
| R28 | Correctness     | refactor | `lib_module_missing`       | 15  | warning   | lib skill has no `__init__.py` module              | none                                                               | **D1: can never fire**; candidate for deletion                                                                                                                                                                            |
| R29 | Correctness     | done     | `lib_resource_docs`        | 5   | info      | lib skill has resource dirs but no resource terms  | `terms`; appends dirs                                              | Done upstream. D2 went to option B (a suggestion was written); D3 went to option A (appends the dirs)                                                                                                                     |
| R30 | Correctness     | done     | `resource_docs`            | 10  | warning   | resource skill has no resource terms               | `terms`                                                            | Done upstream                                                                                                                                                                                                             |
| R31 | Correctness     | refactor | `guide_min_lines`          | 15  | warning   | guide skill < 20 non-empty lines                   | `min_lines: 20`; appends count                                     | D3: `finding_id` changes; frontmatter and fence lines count                                                                                                                                                               |
| R32 | Correctness     | refactor | `spec_author`              | 5   | warning   | no `metadata.author`                               | none                                                               | D6: split out of the shared loop                                                                                                                                                                                          |
| R33 | Correctness     | refactor | `spec_tags`                | 5   | warning   | no `metadata.tags`                                 | none                                                               | D6: split out of the shared loop                                                                                                                                                                                          |

## Follow-up issues (file them; don't fix them in these PRs)

Line numbers below are for `quality_score.py` and `constants.py` at upstream `38cb609a`. I re-read the code but did not re-run each case, so confirm each issue before filing it.

- **Crash:** quality scoring may still crash when `references` is a regular file. The code calls `refs_dir.iterdir()` at `quality_score.py:1009`, and the plan's earlier trace found the `exists()` check does not rule out a file. Confirm with a test first.
- **Rules that can never fire:** R22, R23 and R28 are still in the code (D1 is open). Decide whether to delete them. Not needed if D1-A is chosen.
- **Three different name checks disagree:** the name-format check (R19, `quality_score.py:658`), the folder-name convention check (R14, `:831`) and the schema (`constants.py`). `my_skill--` passes the quality checks and fails the schema.
- **Out-of-date docs:** `docs/metrics-reference.mdx` said ".py or .sh", but `.mjs`, `.cjs` and `.js` also count. Check whether the upstream docs changes (#927, #931, #933) fixed it.
- **Instruction-section quirks:** upstream's CHANGELOG says `## Instructions` and `## Usage` now fall back to literal heading lines when no other configured section applies. Re-check whether `## Instructions for setup` and `### Instructions` still empty the section.
- **Digest:** a custom-config digest doesn't identify the packaged version underneath it. It also changed once for the multilingual vocabulary work, so any future change adds another packaged-digest change to list in the CHANGELOG.
