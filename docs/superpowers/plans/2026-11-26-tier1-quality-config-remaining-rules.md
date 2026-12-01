# Tier 1 Quality Config: Remaining Rules Implementation Plan

> **For agentic workers:** Rule rows are numbered **t1-01 to t1-43** and decisions **D1–D6**. If a row contradicts the code you find, stop and report the mismatch. Don't improvise.
>
> Rule ids have the form `t1-{nn}`, zero-padded to two digits (`t1-03`). Tier 2 and tier 3 rules will use `t2-{nn}` and `t3-{nn}`, so an id names its tier and its number and sorts as text.

## Status as of 2026-11-30

Re-checked against `NVIDIA/SkillEvaluator` `main` at `38cb609a`. This plan was written against `914c15c`; 152 commits have landed since.

| Dimension       | Rows | In YAML on main                          | Still hard-coded                                         |
|-----------------|------|------------------------------------------|----------------------------------------------------------|
| Reliability     | 6    | t1-34 to t1-39                           | none                                                     |
| Efficiency      | 8    | t1-02, t1-04, t1-05, t1-40               | t1-01, t1-03, t1-06, t1-07                               |
| Discoverability | 9    | t1-08 to t1-12, t1-41, t1-42             | t1-13, t1-14                                             |
| Correctness     | 20   | t1-15, t1-24, t1-27, t1-29, t1-30, t1-43 | t1-16 to t1-23, t1-25, t1-26, t1-28, t1-31, t1-32, t1-33 |
| **Total**       | 43   | **23**                                   | **20**                                                   |

13 of the 23 rows in YAML arrived in one upstream change (#885, "Stop quality-check penalizing skills written in Russian or Chinese"; see the CHANGELOG entry that starts "`quality-check` recognizes English, Russian, and Chinese vocabulary"). Their keys are not always the ones this plan chose, so the inventory below now shows the upstream key.

What this changes for the remaining 20 rows:

- **The loader has a new shape.** `_RULE_SECTIONS` maps each rule to a dict of settings, not a `(key, validator)` tuple, and shares `_TERMS`, `_MARKERS` and `_validate_headings`. A rule can have several settings. The old branch's loader code does not apply.
- **`origin/claude/quality-config-efficiency` is obsolete.** Its table refactor, and the Efficiency and Discoverability rules it carries, are replaced by the upstream versions. For t1-01, t1-03, t1-06, t1-07, t1-13 and t1-14, read its code for the rule logic only. Do not cherry-pick; it targets the old loader.
- **Rules can carry a `headings` setting.** Upstream added `headings` to `action_verbs`, `examples`, `script_docs` and `purpose_heading`. That drops Global Constraint 3 (option C). See the note under the constraints.
- **Matching is Unicode-aware.** Terms and headings are matched with Unicode word boundaries and canonical equivalence, and term lists include Russian and Chinese. New terms lists should follow the same `matching=` options as their neighbours.
- **Decisions D1-D6:** D4 and D5 are settled by upstream. D3 is settled as option A (append `: {value}`, the #611 and #944 format). D2 is settled as option B: every rule has a suggestion. D6 is settled as option A (two rules). D1 is settled as option C: keep t1-22, t1-23 and t1-28 and move them. A follow-up reworks the skill-type branching so they can fire. Every decision is now settled. See "Decision status".

**Goal:** Move every remaining hard-coded Tier 1 dimension deduction (Efficiency, Discoverability, Correctness) into `src/skillevaluator/config/quality-default.yaml`. With no custom file, scores and findings must stay the same, except for the `finding_id` changes D3 allows.

**Starting point:** `main` at `38cb609a` (updated 2026-11-30; the plan was first written against `914c15c`, where #611 had merged as `0f3d980`). 23 of the 43 rows are already in YAML. The unmerged branch `origin/claude/quality-config-efficiency` is superseded; see the Status section above.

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

| #   | Decision                                                                                           | Default                                                                                                               | Rows                       |
|-----|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|----------------------------|
| D1  | Three rules can never fire, because skill-type detection already guarantees the condition is false | Move them as they are, with a YAML comment that they can't fire today. A follow-up reworks the branching so they can. | t1-22, t1-23, t1-28        |
| D2  | Two rules have no suggestion today                                                                 | Write a suggestion for t1-23, as upstream did for t1-29. No `suggestion: null`; every rule has text.                  | t1-23, t1-29               |
| D3  | Some messages have a computed value in the middle                                                  | Move the value to the end: `"{message}: {value}"`. Accept the new `finding_id`s and list them in the CHANGELOG.       | t1-18, t1-19, t1-29, t1-31 |
| D4  | `## Purpose` duplicates the `expected_headers` mechanism                                           | Keep it as its own Discoverability rule with a `heading` setting.                                                     | t1-12                      |
| D5  | The examples markers also set the `has_examples` metric                                            | Set `has_examples` from the configured markers whatever `points` is.                                                  | t1-15                      |
| D6  | Author and tags are emitted by one loop with generated text                                        | Split them into two rules, each with fixed message and suggestion text equal to today's generated strings.            | t1-32, t1-33               |

### D1 options: rules that can never fire (t1-22, t1-23, t1-28)

| Option                  | What it means                                                                                                          | Principle                                         | Trade-off                                                                                                             |
|-------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| A. Delete them          | Remove the three checks. Add a test that pins the skill-type detection guarantee that makes them unreachable.          | Dead-code removal / YAGNI                         | Scores can't change. Removes a follow-up issue, and t1-23 no longer needs D2.                                         |
| B. Keep as an invariant | Replace each check with an `assert`, or a log line if the impossible state ever happens. Leave them out of the config. | Design by contract; keep the public surface small | Documents the assumption, but adds code that never runs                                                               |
| **C. Move as planned**  | Add them to the YAML with a "can't fire" comment                                                                       | Uniformity: every deduction is configurable       | Adds three public keys that do nothing. Once custom files set them, removing them is a breaking change (Hyrum's law). |

**Decision: C.** Keep the three rules. Move them into the YAML with their current points, messages and settings, and add a comment saying they can't fire today, because skill-type detection already guarantees the condition is false. The branches that make them unreachable are the next thing to rework, as a follow-up with its own PR (see "Follow-up issues"). That rework can change scores, so it needs its own exception to Global Constraint 7. This plan changes no scores. Each of the three keys gets a YAML comment saying it can't fire today. The message for t1-23 keeps its list of extensions (`.py, .sh, .mjs, .cjs or .js`) as plain text, with a comment that points at `EXECUTABLE_SCRIPT_PATTERNS`, so the text can be checked against the constant. The rework follows the move.

### D2 options: rules with no suggestion (t1-23, t1-29)

| Option                              | What it means                                    | Principle                                           | Trade-off                                                                                       |
|-------------------------------------|--------------------------------------------------|-----------------------------------------------------|-------------------------------------------------------------------------------------------------|
| A. Allow `suggestion: null`         | The loader accepts null for every rule           | Model reality; don't invent content                 | Every rule's schema gets a nullable field to serve one or two rules                             |
| **B. Write a suggestion for t1-29** | Add real suggestion text. t1-23 keeps it (D1-C). | Uniform schema; make invalid states unrepresentable | t1-29's `finding_id` changes, but D3 already changes it, so the extra churn is close to nothing |
| C. Nullable only where declared     | Only rules that opt in may use null              | Least privilege                                     | More loader complexity than the problem is worth                                                |

**Decision: B.** Every rule has a suggestion, so the schema stays uniform and the loader needs no `suggestion: null` path. Upstream wrote one for t1-29. For t1-23 (`scripts_dir_empty`), the message stays as it is and the suggestion is:

```yaml
scripts_dir_empty:
  points: 10
  message: "scripts/ or tools/ exists but contains no .py, .sh, .mjs, .cjs or .js files"
  suggestion: "Add at least one .py, .sh, .mjs, .cjs or .js script to the directory, or remove the directory if the skill needs no scripts"
```

t1-23's `finding_id` changes because the suggestion is part of the hash. The check can't fire today (D1), so no real report changes. D1-C keeps the rule, so the text stays.

### D3 options: computed values in the middle of a message (t1-18, t1-19, t1-29, t1-31)

t1-13 and t1-14 already end with the value, so this decision doesn't affect them.

| Option                          | What it means                                                                                | Principle                                 | Trade-off                                                                                                     |
|---------------------------------|----------------------------------------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **A. Append `: {value}`**       | Matches the #611 format                                                                      | Consistency with the existing contract    | Four `finding_id`s change once, and the CHANGELOG lists them                                                  |
| B. Named placeholders           | e.g. `"XML tags in frontmatter field '{field}' …"`. The loader rejects unknown placeholders. | Backward compatibility; fail fast at load | `finding_id`s stay the same, but the config becomes a template language that needs validation, docs and tests |
| C. Value in structured metadata | The message stays fixed text, and the value goes into finding metadata                       | Separate data from presentation           | Biggest change: reporters must render the metadata, and `finding_id` semantics change                         |

**Decision: A.** Follow the #611 and #944 precedent: the YAML holds fixed text and the code appends `: {value}`. Quality findings aren't in suppression baselines, so changing the ids costs little.

Two rules with a configurable limit, t1-01 and t1-31, follow #611 one step further. The message ends with the measured value and the limit, and the suggestion ends with the target, so an agent acting on the finding knows the bar. The code appends both, and the YAML holds the fixed text, which keeps the original wording. No other rule changes for this: t1-13 (#944) and the merged rules t1-05, t1-11 and t1-40 to t1-42 keep their messages and suggestions.

t1-31 (`guide_min_lines`):

```yaml
guide_min_lines:
  points: 15
  min_lines: 20
  message: "Guide-only skill has very little content"
  suggestion: "Guide skills should have detailed instructions since they have no code. Add detail"
```

- Message: `Guide-only skill has very little content: 8 lines, minimum 20`
- Suggestion: `Guide skills should have detailed instructions since they have no code. Add detail: at least 20 non-empty lines`

t1-01 (`line_repetition`):

```yaml
line_repetition:
  points: 10
  min_unique_ratio: 0.7
  message: "High line repetition detected"
  suggestion: "Remove duplicate instructions or use references"
```

- Message: `High line repetition detected: 62% unique lines, minimum 70%`
- Suggestion: `Remove duplicate instructions or use references: at least 70% unique lines`
- The code shows the ratio as a whole percent, rounded, and the limit as `min_unique_ratio` times 100.

With a custom limit, both texts show it, so the `finding_id` differs from the packaged one. This is the same trade-off #611 accepted. For both rules the packaged `finding_id` changes once, because the message and suggestion text change.

### D4 options: `## Purpose` duplicates `expected_headers` (t1-12)

| Option                           | What it means                                                                                          | Principle                                      | Trade-off                                                                |
|----------------------------------|--------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------|
| A. Own rule with `heading`       | Keep the default                                                                                       | Single responsibility: one rule, one dimension | Two ways to require a heading                                            |
| B. Generalize `expected_headers` | Add a `discoverability.expected_headers` list that uses the same parser                                | DRY: one mechanism                             | Changes the `expected_headers` parser, which this plan puts out of scope |
| **C. A, plus a conflict check**  | The loader raises an error, or warns, if `## Purpose` also appears in Reliability's `expected_headers` | Fail fast on conflicting config                | One small validator instead of only a YAML comment                       |

Recommend C.

### D5 options: the examples markers also set `has_examples` (t1-15)

| Option                                                                 | What it means                                  | Principle                                              | Trade-off                                                           |
|------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------|---------------------------------------------------------------------|
| **A. The metric follows the configured markers, whatever `points` is** | The default                                    | Separate measurement from scoring; one source of truth | `has_examples` can mean different things in different orgs' configs |
| B. The metric uses fixed markers in code                               | Only the deduction uses the configured markers | Metrics stay comparable across configs                 | Two marker lists that can drift apart                               |
| C. `points: 0` turns off both                                          | Off means off                                  | Least surprise for the person writing the config       | The metric quietly disappears for anyone who silences the rule      |

Recommend A, unless `has_examples` gets compared across repos or dashboards. In that case, choose B.

### D6 options: author and tags come from one loop (t1-32, t1-33)

| Option                      | What it means                                                                                                                                | Principle                              | Trade-off                                                                                                           |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| **A. Two fixed rules**      | The default: `spec_author` and `spec_tags`                                                                                                   | Explicit over clever                   | Adding a recommended field later needs code                                                                         |
| B. One data-driven rule     | `spec_fields.fields: [{name: author, suggestion: …}, {name: tags, suggestion: …}]` plus a shared message with `: 'metadata.{name}'` appended | Open/closed: add a field without code  | A nested list needs a slightly larger validator. Like A, it keeps today's text, so the `finding_id`s stay the same. |
| C. Points only              | Make only `points` configurable; the field list stays in code as a fact about SKILL_SPEC                                                     | Config for policy, code for spec facts | Doesn't follow Global Constraint 1 (move the detection data)                                                        |

**Decision: A.** Two rules, `spec_author` and `spec_tags`. Each has its own `points`, `message` and `suggestion` in `quality-default.yaml`, so `points: 0` turns one off without the other. The messages and suggestions equal today's generated text, so the `finding_id`s stay the same. Adding a third recommended field later needs a code change.

## Decision status

| #   | Decision                                        | Status after the upstream changes                                                                                                                           |
|-----|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| D1  | Rules that can never fire (t1-22, t1-23, t1-28) | **Settled**: option C. Keep and move all three. A follow-up reworks the branches so they can fire.                                                          |
| D2  | Rules with no suggestion (t1-23, t1-29)         | **Settled**: option B. t1-29 has upstream's text. t1-23 gets one (see the D2 section).                                                                      |
| D3  | Computed value in mid-message                   | **Settled**: option A, following #611 and #944. Upstream already did it for t1-29. t1-18, t1-19 and t1-31 are still hard-coded and will append `: {value}`. |
| D4  | `## Purpose` and `expected_headers`             | **Settled, with a different outcome**: upstream kept it as its own rule (`purpose_heading`, with a `headings` list), option A. No conflict check was added. |
| D5  | `has_examples` and the markers                  | **Settled**: option A. `has_examples` follows the configured markers and headings whatever `points` is.                                                     |
| D6  | Author and tags loop (t1-32, t1-33)             | **Settled**: option A. Two separate rules, `spec_author` and `spec_tags`, each with its own `points`, `message` and `suggestion`.                           |

Every decision is settled. t1-22, t1-23 and t1-28 stay as `refactor` rows (D1-C), and the plan doesn't need the `suggestion: null` loader change (D2-B). This plan changes no scores, so Global Constraint 7 holds.

## Rule Inventory

Columns:
- **Status:** `done/[#NNN](…)` means the rule is already in `quality-default.yaml`, and the number is the NVIDIA/SkillEvaluator PR that put it there. `planned` means move it as described. `refactor` means it needs a rework before it can move, set by the decision named in Comments.
- **Settings** lists the YAML keys besides `points`/`message`/`suggestion`. "Appends" names the computed value added to the message as `"{message}: {value}"`.
- **Sev** stays in code.

| #     | Dim             | Status                                                         | Key                        | Pts | Sev       | Fires when                                         | Settings                                                           | Comments                                                                                                                                                                                                                  |
|-------|-----------------|----------------------------------------------------------------|----------------------------|-----|-----------|----------------------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| t1-01 | Efficiency      | planned                                                        | `line_repetition`          | 10  | info      | unique non-empty lines < 70%                       | `min_unique_ratio: 0.7`; appends share and limit                   | Counts frontmatter lines; needs `_validate_ratio` from the branch; message and suggestion show the limit (#611 style)                                                                                                     |
| t1-02 | Efficiency      | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `action_verbs`             | 15  | warning   | instruction section has no action verb             | `terms`, `headings`                                                | Done upstream. It adds a `headings` setting, so Global Constraint 3 (option C) was not followed. Terms now include Russian and Chinese                                                                                    |
| t1-03 | Efficiency      | planned                                                        | `list_format`              | 5   | info      | instruction section has no list marker             | `markers: ["- ", "1.", "* "]`                                      | Remove `headings` (option C); `## Instructions for setup` or `### Instructions` empty the section and skip `## Usage`. Upstream now requires Markdown list syntax in the parsed section, but the rule is still hard-coded |
| t1-04 | Efficiency      | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `buzzwords`                | 5   | info      | buzzword anywhere in file                          | `terms`                                                            | Done upstream under this key, with Russian and Chinese terms                                                                                                                                                              |
| t1-05 | Efficiency      | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `reference_names`          | 5   | info      | `references/*.md` stem is vague, numeric, or short | `terms`, `min_chars: 4`, `min_unspaced_chars: 2`; appends filename | Done upstream. `min_unspaced_chars` is new: it covers names written without spaces                                                                                                                                        |
| t1-06 | Efficiency      | planned                                                        | `nested_references`        | 10  | warning   | a reference links to another .md                   | none; appends filename                                             | Zero-setting rule; needs `PlainRule` from the branch                                                                                                                                                                      |
| t1-07 | Efficiency      | planned                                                        | `non_doc_reference`        | 5   | info      | code/data file in `references/`                    | `suffixes` (7); appends filename                                   | Suffix match is case-sensitive; **crashes if `references` is a file** (`iterdir`)                                                                                                                                         |
| t1-08 | Discoverability | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `trigger_words`            | 10  | info      | description has no trigger word                    | `terms`                                                            | Done upstream under this key (the plan called it `missing_trigger`), with Russian and Chinese terms                                                                                                                       |
| t1-09 | Discoverability | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `vague_words`              | 15  | warning   | description has vague words                        | `terms`                                                            | Done upstream, with Russian and Chinese terms                                                                                                                                                                             |
| t1-10 | Discoverability | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `person_phrases`           | 15  | warning   | description uses I/you/we                          | `terms`                                                            | Done upstream under this key (the plan called it `first_or_second_person`), with Russian and Chinese terms                                                                                                                |
| t1-11 | Discoverability | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `broad_description`        | 5   | info      | > 100 chars, generic term, no negative term        | `longer_than: 100`, `terms`, `negatives`                           | Done upstream. `negatives` is matched as a regex; AND/NOT logic stays in code                                                                                                                                             |
| t1-12 | Discoverability | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `purpose_heading`          | 5   | info      | no `## Purpose`                                    | `headings`                                                         | Done upstream. D4 went to option A (own rule, a `headings` list). No conflict check against `expected_headers` exists                                                                                                     |
| t1-13 | Discoverability | planned                                                        | `name_too_short`           | 10  | warning   | folder name < 5 chars                              | `min_chars: 5`; appends name                                       | Checks folder name, not frontmatter name; the name is already at the end of the message, so the `finding_id` doesn't change                                                                                               |
| t1-14 | Discoverability | planned                                                        | `name_convention`          | 10  | warning   | folder name fails `^[a-z][a-z0-9_-]*$`             | none; appends name                                                 | Same `finding_id` note as t1-13; regex disagrees with t1-19 and the schema (allows `_`); the regex stays in code                                                                                                          |
| t1-15 | Correctness     | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `examples`                 | 5   | info      | no example marker and no `## Examples`             | `markers`, `headings`                                              | Done upstream. D5 went to option A: `has_examples` follows the configured markers and headings whatever `points` is                                                                                                       |
| t1-16 | Correctness     | planned                                                        | `windows_paths`            | 10  | warning   | `scripts\…`-style path                             | `dirs: [scripts, references, assets]`                              | Build the regex from `dirs` in code, escaping each entry                                                                                                                                                                  |
| t1-17 | Correctness     | planned                                                        | `readme_reference`         | 5   | warning   | SKILL.md links an existing README.md               | none                                                               | `README.md` stays in code                                                                                                                                                                                                 |
| t1-18 | Correctness     | refactor                                                       | `xml_frontmatter_field`    | 15  | **error** | XML tag in another frontmatter field               | none; appends field                                                | D3: field is mid-message, so `finding_id` changes; only the first field is reported; first-field-only is kept (settled)                                                                                                   |
| t1-19 | Correctness     | refactor                                                       | `name_format`              | 15  | **error** | name fails `^[a-z0-9-]+$`                          | none; appends name                                                 | D3: `finding_id` changes; `my_skill--` passes here but fails the schema; the regex stays in code (see Follow-up issues)                                                                                                   |
| t1-20 | Correctness     | planned                                                        | `name_xml`                 | 15  | **error** | XML tag in name                                    | none                                                               | Error-level: test that `points: 0` gives no HIGH finding                                                                                                                                                                  |
| t1-21 | Correctness     | planned                                                        | `description_xml`          | 15  | **error** | XML tag in description                             | none                                                               | Error-level: same test as t1-20                                                                                                                                                                                           |
| t1-22 | Correctness     | refactor                                                       | `scripts_dir_missing`      | 25  | **error** | script skill has no scripts/tools dir              | none                                                               | **D1: can't fire today**; kept (D1-C). The follow-up reworks the branching.                                                                                                                                               |
| t1-23 | Correctness     | refactor                                                       | `scripts_dir_empty`        | 10  | warning   | scripts dir has no executables                     | none                                                               | **D1: can't fire today**; kept (D1-C). Has a suggestion (D2-B). The follow-up reworks the branching.                                                                                                                      |
| t1-24 | Correctness     | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `script_docs`              | 10  | warning   | no scripts table                                   | `markers`, `headings`                                              | Done upstream under this key (the plan called it `scripts_table`)                                                                                                                                                         |
| t1-25 | Correctness     | planned                                                        | `run_script`               | 10  | warning   | no `run_script` mention                            | `markers: ["run_script"]`                                          | Node-only exemption stays in code. Still a literal `10` upstream, even though its neighbour t1-24 moved                                                                                                                   |
| t1-26 | Correctness     | planned                                                        | `lib_pyproject`            | 10  | warning   | lib skill has no pyproject.toml                    | none                                                               | —                                                                                                                                                                                                                         |
| t1-27 | Correctness     | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `api_docs`                 | 10  | warning   | lib skill has no import/API docs                   | `terms`                                                            | Done upstream. Explicit Python imports also count as API documentation                                                                                                                                                    |
| t1-28 | Correctness     | refactor                                                       | `lib_module_missing`       | 15  | warning   | lib skill has no `__init__.py` module              | none                                                               | **D1: can't fire today**; kept (D1-C). The follow-up reworks the branching.                                                                                                                                               |
| t1-29 | Correctness     | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `lib_resource_docs`        | 5   | info      | lib skill has resource dirs but no resource terms  | `terms`; appends dirs                                              | Done upstream. D2 went to option B (a suggestion was written); D3 went to option A (appends the dirs)                                                                                                                     |
| t1-30 | Correctness     | done/[#885](https://github.com/NVIDIA/SkillEvaluator/pull/885) | `resource_docs`            | 10  | warning   | resource skill has no resource terms               | `terms`                                                            | Done upstream                                                                                                                                                                                                             |
| t1-31 | Correctness     | refactor                                                       | `guide_min_lines`          | 15  | warning   | guide skill < 20 non-empty lines                   | `min_lines: 20`; appends count and limit                           | D3, #611 style: `finding_id` changes; frontmatter and fence lines count; message and suggestion show the limit; suggestion keeps the original wording                                                                     |
| t1-32 | Correctness     | refactor                                                       | `spec_author`              | 5   | warning   | no `metadata.author`                               | none                                                               | D6: split out of the shared loop                                                                                                                                                                                          |
| t1-33 | Correctness     | refactor                                                       | `spec_tags`                | 5   | warning   | no `metadata.tags`                                 | none                                                               | D6: split out of the shared loop                                                                                                                                                                                          |
| t1-34 | Reliability     | done/[#169](https://github.com/NVIDIA/SkillEvaluator/pull/169) | `expected_headers[0]`      | 5   | info      | no `## Prerequisites`                              | alt: `## Requirements`                                             | —                                                                                                                                                                                                                         |
| t1-35 | Reliability     | done/[#169](https://github.com/NVIDIA/SkillEvaluator/pull/169) | `expected_headers[1]`      | 5   | info      | no `## Limitations`                                | —                                                                  | —                                                                                                                                                                                                                         |
| t1-36 | Reliability     | done/[#169](https://github.com/NVIDIA/SkillEvaluator/pull/169) | `expected_headers[2]`      | 5   | info      | no `## Troubleshooting`                            | alt: `## Common Issues`, `## FAQ`                                  | —                                                                                                                                                                                                                         |
| t1-37 | Reliability     | done/[#336](https://github.com/NVIDIA/SkillEvaluator/pull/336) | `error_handling.mentioned` | 10  | info      | no error terms in SKILL.md                         | `terms` (17 words)                                                 | —                                                                                                                                                                                                                         |
| t1-38 | Reliability     | done/[#336](https://github.com/NVIDIA/SkillEvaluator/pull/336) | `error_handling.scripts`   | 5   | info      | script lacks handling                              | `markers` (6); appends files                                       | Lists only the first 3 files                                                                                                                                                                                              |
| t1-39 | Reliability     | done/[#336](https://github.com/NVIDIA/SkillEvaluator/pull/336) | `error_handling.lib`       | 5   | info      | lib lacks handling                                 | `markers` (5); appends files                                       | Lists only the first 3 files                                                                                                                                                                                              |
| t1-40 | Efficiency      | done/[#611](https://github.com/NVIDIA/SkillEvaluator/pull/611) | `token_budget`             | 15  | warning   | tokens > limit                                     | `max_tokens: 5000`; appends estimate                               | Frontmatter counts toward tokens; message must stay short (reports cut at 160 chars)                                                                                                                                      |
| t1-41 | Discoverability | done/[#611](https://github.com/NVIDIA/SkillEvaluator/pull/611) | `description_too_short`    | 20  | warning   | description < min                                  | `min_chars: 20`; appends length                                    | A null description is counted as the 4-char text "None"                                                                                                                                                                   |
| t1-42 | Discoverability | done/[#611](https://github.com/NVIDIA/SkillEvaluator/pull/611) | `description_too_long`     | 5   | info      | description > max                                  | `max_chars: 200`; appends length                                   | —                                                                                                                                                                                                                         |
| t1-43 | Correctness     | done/[#611](https://github.com/NVIDIA/SkillEvaluator/pull/611) | `reserved_name`            | 15  | **error** | name has a reserved word                           | `terms: [anthropic, claude]`; appends matches                      | The schema check keeps its own reserved list, so the two can disagree                                                                                                                                                     |

## Follow-up issues (file them; don't fix them in these PRs)

Line numbers below are for `quality_score.py` and `constants.py` at upstream `38cb609a`. I re-read the code but did not re-run each case, so confirm each issue before filing it.

- **Crash:** quality scoring may still crash when `references` is a regular file. The code calls `refs_dir.iterdir()` at `quality_score.py:1009`, and the plan's earlier trace found the `exists()` check does not rule out a file. Confirm with a test first.
- **Rules that can't fire today:** t1-22, t1-23 and t1-28 stay in the code and move to the YAML (D1-C). Rework the skill-type branching so each one can fire: for example, decide how a skill that has a `scripts/` or `tools/` directory but no executable files, or a lib folder without `__init__.py`, should be typed and scored. This can change scores, so it needs an exception to Global Constraint 7, and it should be its own PR.
- **Three different name checks disagree:** the name-format check (t1-19, `quality_score.py:658`), the folder-name convention check (t1-14, `:831`) and the schema (`constants.py`). `my_skill--` passes the quality checks and fails the schema.
- **Configurable name patterns:** t1-19 and t1-14 keep their regexes in code in this plan. A later PR can add a `pattern` setting. The quality config has no user-written regex today (`terms` are escaped to literal text), so the PR needs a `_validate_pattern` that compiles the value and caps its length, one `_RULE_SECTIONS` entry per rule, and call sites that use the configured pattern with `re.fullmatch`. The loader's overlay, unknown-key check and digest need no change. A custom pattern also needs a custom `message`, because the packaged text names the character set. A hostile pattern can make the validator hang, and stdlib `re` has no timeout, so document the risk. Do this after the name checks are reconciled.
- **Out-of-date docs:** `docs/metrics-reference.mdx` said ".py or .sh", but `.mjs`, `.cjs` and `.js` also count. Check whether the upstream docs changes (#927, #931, #933) fixed it.
- **Instruction-section quirks:** upstream's CHANGELOG says `## Instructions` and `## Usage` now fall back to literal heading lines when no other configured section applies. Re-check whether `## Instructions for setup` and `### Instructions` still empty the section.
- **Digest:** a custom-config digest doesn't identify the packaged version underneath it. It also changed once for the multilingual vocabulary work, so any future change adds another packaged-digest change to list in the CHANGELOG.
