# Tier 1 Quality Config: Remaining Rules Implementation Plan

> **For agentic workers:** Rule rows are numbered **R1–R33** and decisions **D1–D6**. If a row contradicts the code you find, stop and report the mismatch. Don't improvise.

**Goal:** Move every remaining hard-coded Tier 1 dimension deduction (Efficiency, Discoverability, Correctness) into `src/skillevaluator/config/quality-default.yaml`. With no custom file, scores and findings must stay the same, except for the `finding_id` changes D3 allows.

**Starting point:** `main` at `914c15c` (#611 merged as `0f3d980`). Reliability is already fully in YAML (`expected_headers`, `error_handling`). The unmerged branch `origin/claude/quality-config-efficiency` already has the table refactor plus all Efficiency and Discoverability rules, written before #611's review. Cherry-pick from it; don't rebase it.

**Out of scope:** dimension weights, grade bands, the pass bar (`QUALITY_DEFAULT_MIN_SCORE`), `QUALITY_CHARS_PER_TOKEN`, per-rule severity, and the `expected_headers` parser. Leave all of these as they are.

---

## Global Constraints

Follow the pattern set by #213, #336 and #611.

1. Each rule moves `points`, `message`, `suggestion` and the data that defines what it looks for (word lists, thresholds, markers, extensions).
2. **Severity stays in code.** So do matching algorithms (regexes, skill-type detection, the instruction-section extraction) and the directory lists used for skill-type detection (`EXECUTABLE_SKILL_DIRS`, `QUALITY_RESOURCE_DIRS`).
3. **Option C:** the instruction headings `## Instructions` / `## Usage` (`quality_score.py:896-904`) stay in code. No `headings` setting.
4. `points: 0` turns a rule off. When it is 0, the call site must skip `dim.deduct()`, as `reserved_name` does (`quality_score.py:597`). This matters most for error-level rules, because an error finding fails the run.
5. A custom file overlays the packaged values sparsely: an omitted key keeps the packaged value, and a list replaces the packaged list.
6. The packaged YAML must list every rule with every key.
7. Preserve current behavior even where it's odd. Note any oddity in a YAML comment, and fix nothing in this plan.
8. Computed values are appended to the configured message as `"{message}: {value}"`, the #611 format (see D3).
9. Each PR adds one CHANGELOG entry under Unreleased. It must say that the packaged `quality_config` digest changes, list any `finding_id` changes, and say that scores are unchanged.
10. Docs live in `docs/tier1-reference.mdx`. The branch's edits target `docs/tier1-validation.mdx`; don't apply them there.
11. Sign off commits (`git commit -s`). Push only the working branch. Open each PR as a draft.

## Decisions (defaults; change them here before executing)

| #   | Decision                                                                                           | Default                                                                                                                      | Rows                         |
|-----|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| D1  | Three rules can never fire, because skill-type detection already guarantees the condition is false | Move them as they are, add a YAML comment saying they can't fire, and record them for the follow-up list. Don't delete them. | R22, R23, R28                |
| D2  | Two rules have no suggestion today                                                                 | Allow `suggestion: null` in rule sections; null means the finding gets no suggestion. Don't invent text.                     | R23, R29                     |
| D3  | Some messages have a computed value in the middle                                                  | Move the value to the end: `"{message}: {value}"`. Accept the new `finding_id`s and list them in the CHANGELOG.              | R13, R14, R18, R19, R29, R31 |
| D4  | `## Purpose` duplicates the `expected_headers` mechanism                                           | Keep it as its own Discoverability rule with a `heading` setting.                                                            | R12                          |
| D5  | The examples markers also set the `has_examples` metric                                            | Set `has_examples` from the configured markers whatever `points` is.                                                         | R15                          |
| D6  | Author and tags are emitted by one loop with generated text                                        | Split them into two rules, each with fixed message and suggestion text equal to today's generated strings.                   | R32, R33                     |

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
| A. Allow `suggestion: null`       | The loader accepts null for every rule              | Model reality; don't invent content                 | Every rule's schema gets a nullable field to serve one rule                                   |
| **B. Write a suggestion for R29** | Add real suggestion text. R23 goes away under D1-A. | Uniform schema; make invalid states unrepresentable | R29's `finding_id` changes, but D3 already changes it, so the extra churn is close to nothing |
| C. Nullable only where declared   | Only rules that opt in may use null                 | Least privilege                                     | More loader complexity than the problem is worth                                              |

Recommend B. It removes the need for the `suggestion: null` loader change.

### D3 options: computed values in the middle of a message (R18, R19, R29, R31)

R13 and R14 already end with the value, so this decision doesn't affect them.

| Option                          | What it means                                                                                | Principle                                 | Trade-off                                                                                                     |
|---------------------------------|----------------------------------------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **A. Append `: {value}`**       | Matches the #611 format                                                                      | Consistency with the existing contract    | Four `finding_id`s change once, and the CHANGELOG lists them                                                  |
| B. Named placeholders           | e.g. `"XML tags in frontmatter field '{field}' …"`. The loader rejects unknown placeholders. | Backward compatibility; fail fast at load | `finding_id`s stay the same, but the config becomes a template language that needs validation, docs and tests |
| C. Value in structured metadata | The message stays fixed text, and the value goes into finding metadata                       | Separate data from presentation           | Biggest change: reporters must render the metadata, and `finding_id` semantics change                         |

Recommend A. Quality findings aren't in suppression baselines, so changing the ids costs little.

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

| Option                      | What it means                                                                                                                                | Principle                              | Trade-off                                                                                                             |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| A. Two fixed rules          | The default: `spec_author` and `spec_tags`                                                                                                   | Explicit over clever                   | Adding a recommended field later needs code                                                                           |
| **B. One data-driven rule** | `spec_fields.fields: [{name: author, suggestion: …}, {name: tags, suggestion: …}]` plus a shared message with `: 'metadata.{name}'` appended | Open/closed: add a field without code  | Keeps today's message and suggestion text exactly, so the `finding_id`s stay the same. One slightly larger validator. |
| C. Points only              | Make only `points` configurable; the field list stays in code as a fact about SKILL_SPEC                                                     | Config for policy, code for spec facts | Doesn't follow Global Constraint 1 (move the detection data)                                                          |

Recommend B.

If you take every recommendation, the `refactor` rows shrink to R12, R15, R18, R19, R29, R31, R32 and R33. R22, R23 and R28 become deletions, and the plan no longer needs the `suggestion: null` loader change.

## Rule Inventory

Columns:
- **Status:** `done` means the rule is already in `quality-default.yaml`. `planned` means move it as described. `refactor` means it needs a rework before it can move, set by the decision named in Comments.
- **Settings** lists the YAML keys besides `points`/`message`/`suggestion`. "Appends" names the computed value added to the message as `"{message}: {value}"`.
- **Sev** stays in code.

| Dim             | Status   | Key                             | Pts | Sev       | Fires when                                         | Settings                                      | Comments                                                                                                                                 |
|-----------------|----------|---------------------------------|-----|-----------|----------------------------------------------------|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Reliability     | done     | `expected_headers[0]`           | 5   | info      | no `## Prerequisites`                              | alt: `## Requirements`                        | —                                                                                                                                        |
| Reliability     | done     | `expected_headers[1]`           | 5   | info      | no `## Limitations`                                | —                                             | —                                                                                                                                        |
| Reliability     | done     | `expected_headers[2]`           | 5   | info      | no `## Troubleshooting`                            | alt: `## Common Issues`, `## FAQ`             | —                                                                                                                                        |
| Reliability     | done     | `error_handling.mentioned`      | 10  | info      | no error terms in SKILL.md                         | `terms` (17 words)                            | —                                                                                                                                        |
| Reliability     | done     | `error_handling.scripts`        | 5   | info      | script lacks handling                              | `markers` (6); appends files                  | Lists only the first 3 files                                                                                                             |
| Reliability     | done     | `error_handling.lib`            | 5   | info      | lib lacks handling                                 | `markers` (5); appends files                  | Lists only the first 3 files                                                                                                             |
| Efficiency      | done     | `token_budget`                  | 15  | warning   | tokens > limit                                     | `max_tokens: 5000`; appends estimate          | Frontmatter counts toward tokens; message must stay short (reports cut at 160 chars)                                                     |
| Discoverability | done     | `description_too_short`         | 20  | warning   | description < min                                  | `min_chars: 20`; appends length               | A null description is counted as the 4-char text "None"                                                                                  |
| Discoverability | done     | `description_too_long`          | 5   | info      | description > max                                  | `max_chars: 200`; appends length              | —                                                                                                                                        |
| Correctness     | done     | `reserved_name`                 | 15  | **error** | name has a reserved word                           | `terms: [anthropic, claude]`; appends matches | The schema check keeps its own reserved list, so the two can disagree                                                                    |
| Efficiency      | planned  | `line_repetition` (R1)          | 10  | info      | unique non-empty lines < 70%                       | `min_unique_ratio: 0.7`                       | Counts frontmatter lines; needs `_validate_ratio` from the branch                                                                        |
| Efficiency      | planned  | `action_verbs` (R2)             | 15  | warning   | instruction section has no action verb             | `terms` (10)                                  | Branch adds a `headings` key that must be removed (option C)                                                                             |
| Efficiency      | planned  | `list_format` (R3)              | 5   | info      | instruction section has no list marker             | `markers: ["- ", "1.", "* "]`                 | Remove `headings` (option C); `## Instructions for setup` or `### Instructions` empty the section and skip `## Usage`                    |
| Efficiency      | planned  | `corporate_language` (R4)       | 5   | info      | buzzword anywhere in file                          | `terms` (5)                                   | Scans code blocks too                                                                                                                    |
| Efficiency      | planned  | `vague_reference_filename` (R5) | 5   | info      | `references/*.md` stem is vague, numeric, or short | `terms` (6), `min_chars: 4`; appends filename | `isdigit()` stays in code; reports only the first match                                                                                  |
| Efficiency      | planned  | `nested_references` (R6)        | 10  | warning   | a reference links to another .md                   | none; appends filename                        | Zero-setting rule; needs `PlainRule` from the branch                                                                                     |
| Efficiency      | planned  | `non_doc_reference` (R7)        | 5   | info      | code/data file in `references/`                    | `suffixes` (7); appends filename              | Suffix match is case-sensitive; **crashes if `references` is a file** (`iterdir`)                                                        |
| Discoverability | planned  | `missing_trigger` (R8)          | 10  | info      | description has no trigger word                    | `terms` (5)                                   | —                                                                                                                                        |
| Discoverability | planned  | `vague_words` (R9)              | 15  | warning   | description has vague words                        | `terms` (5)                                   | —                                                                                                                                        |
| Discoverability | planned  | `first_or_second_person` (R10)  | 15  | warning   | description uses I/you/we                          | `terms` (7)                                   | —                                                                                                                                        |
| Discoverability | planned  | `broad_description` (R11)       | 5   | info      | > 100 chars, generic term, no negative term        | `over_chars: 100`, `terms`, `negative_terms`  | AND/NOT logic stays in code                                                                                                              |
| Discoverability | refactor | `purpose_section` (R12)         | 5   | info      | no `## Purpose`                                    | `heading`                                     | D4: deducts twice if a user also adds `## Purpose` to `expected_headers`                                                                 |
| Discoverability | refactor | `name_too_short` (R13)          | 10  | warning   | folder name < 5 chars                              | `min_chars: 5`; appends name                  | D3: checks folder name, not frontmatter name; **the value is already at the end, so the `finding_id` doesn't change (D3 is wrong here)** |
| Discoverability | refactor | `name_convention` (R14)         | 10  | warning   | folder name fails `^[a-z][a-z0-9_-]*$`             | none; appends name                            | D3: same note as R13; regex disagrees with R19 and the schema (allows `_`)                                                               |
| Correctness     | refactor | `examples` (R15)                | 5   | info      | no example marker and no `## Examples`             | `markers` (3), `heading`                      | D5: `has_examples` must follow the markers even when `points: 0`                                                                         |
| Correctness     | planned  | `windows_paths` (R16)           | 10  | warning   | `scripts\…`-style path                             | `dirs: [scripts, references, assets]`         | Build the regex from `dirs` in code, escaping each entry                                                                                 |
| Correctness     | planned  | `readme_reference` (R17)        | 5   | warning   | SKILL.md links an existing README.md               | none                                          | `README.md` stays in code                                                                                                                |
| Correctness     | refactor | `xml_frontmatter_field` (R18)   | 15  | **error** | XML tag in another frontmatter field               | none; appends field                           | D3: field is mid-message, so `finding_id` changes; only the first field is reported                                                      |
| Correctness     | refactor | `name_format` (R19)             | 15  | **error** | name fails `^[a-z0-9-]+$`                          | none; appends name                            | D3: `finding_id` changes; `my_skill--` passes here but fails the schema                                                                  |
| Correctness     | planned  | `name_xml` (R20)                | 15  | **error** | XML tag in name                                    | none                                          | Error-level: test that `points: 0` gives no HIGH finding                                                                                 |
| Correctness     | planned  | `description_xml` (R21)         | 15  | **error** | XML tag in description                             | none                                          | Error-level: same test as R20                                                                                                            |
| Correctness     | refactor | `scripts_dir_missing` (R22)     | 25  | **error** | script skill has no scripts/tools dir              | none                                          | **D1: can never fire**; candidate for deletion instead of moving                                                                         |
| Correctness     | refactor | `scripts_dir_empty` (R23)       | 10  | warning   | scripts dir has no executables                     | none                                          | **D1: can never fire**; D2: no suggestion today                                                                                          |
| Correctness     | planned  | `scripts_table` (R24)           | 10  | warning   | no scripts table                                   | `markers` (2)                                 | —                                                                                                                                        |
| Correctness     | planned  | `run_script` (R25)              | 10  | warning   | no `run_script` mention                            | `markers: ["run_script"]`                     | Node-only exemption stays in code                                                                                                        |
| Correctness     | planned  | `lib_pyproject` (R26)           | 10  | warning   | lib skill has no pyproject.toml                    | none                                          | —                                                                                                                                        |
| Correctness     | planned  | `lib_api_docs` (R27)            | 10  | warning   | lib skill has no import/API docs                   | none                                          | Detection regexes stay in code                                                                                                           |
| Correctness     | refactor | `lib_module_missing` (R28)      | 15  | warning   | lib skill has no `__init__.py` module              | none                                          | **D1: can never fire**; candidate for deletion                                                                                           |
| Correctness     | refactor | `lib_resource_docs` (R29)       | 5   | info      | lib skill has resource dirs but no resource terms  | `terms` (7); appends dirs                     | D2: no suggestion; D3: `finding_id` changes                                                                                              |
| Correctness     | planned  | `resource_docs` (R30)           | 10  | warning   | resource skill has no resource terms               | `terms` (7)                                   | Keep its own copy of the term list, separate from R29                                                                                    |
| Correctness     | refactor | `guide_min_lines` (R31)         | 15  | warning   | guide skill < 20 non-empty lines                   | `min_lines: 20`; appends count                | D3: `finding_id` changes; frontmatter and fence lines count                                                                              |
| Correctness     | refactor | `spec_author` (R32)             | 5   | warning   | no `metadata.author`                               | none                                          | D6: split out of the shared loop                                                                                                         |
| Correctness     | refactor | `spec_tags` (R33)               | 5   | warning   | no `metadata.tags`                                 | none                                          | D6: split out of the shared loop                                                                                                         |

## Follow-up issues (file them; don't fix them in these PRs)

- **Crash:** quality scoring crashes when `references` is a regular file. `quality_score.py:934` checks `exists()`, then `:964` calls `iterdir()`, which raises `NotADirectoryError`.
- **Rules that can never fire:** R22, R23 and R28. Decide whether to delete them.
- **Three different name checks disagree:** `quality_score.py:588`, `:793` and `constants.py:128` (the schema). `my_skill--` passes the quality checks and fails the schema.
- **Out-of-date docs:** `docs/metrics-reference.mdx:464` says ".py or .sh", but `.mjs`, `.cjs` and `.js` also count.
- **Instruction-section quirks:** `## Instructions for setup`, `### Instructions` or a trailing space empties the section, and `## Usage` is then never tried (`quality_score.py:896-904`).
- **Digest:** a custom-config digest doesn't identify the packaged version underneath it.
