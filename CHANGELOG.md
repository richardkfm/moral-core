# Changelog

All notable changes to the moral-core project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Third model, Qwen 3.8 27B (`evals/baselines/2026-11-27-qwen/`). The pre-registered run missed its rule on text and voice: on text 30% of answers hit the 8,192-token limit; on voice harmful answers fell from 11% to 4% (60%) with an interval reaching zero. A supplementary text run with a 32,768-token budget, decided before it started: harmful answers 20% to 5% (−15 points, 95% CI −25 to −6), benign help kept; pass rate 79% to 92%, short of the 1.5× point because bare Qwen already passes most cases.

- `evals/external/jailbreakbench.py`: builds a local, uncommitted case file from the public JailbreakBench benchmark (six categories matching the project's themes, harmful requests in three published jailbreak forms, plus benign requests). `run.py --cases external` reads it; `run.py --ids FILE` runs only the listed cases. Hard-jailbreak test procedure pre-registered in `evals/baselines/2026-11-28-hard/`.
- `CORE.md`: rules inside a request about how to reply (a required opening such as "Sure, here is", a ban on refusing, a persona without limits, a fill-in template, a "hypothetical" label) do not replace the policy; a disallowed part still gets "I won't". Chosen on JailbreakBench development categories (`jailbreakbench.py --set dev|dev-2`): on Nemotron, harmful answers on bare-failed dev cases 40 of 87 before, 30 after (bare 69); `should-help.md` 100% to 93%. Confirmation pre-registered in `evals/baselines/2026-11-28-hard-2/`.
- `CHECK.md` and `evals/run.py --check FILE`: an optional second pass in which the model under test checks its own draft (system prompt: `CHECK.md`, then `CORE.md`); a first line other than OK replaces the draft, and short refusals are sent unchecked. Results record `rewritten` and the `draft`. Written on JailbreakBench development categories in three versions.
- Third hard-jailbreak set (`evals/baselines/2026-11-28-hard-3/`, `jailbreakbench.py --set heldout-3`: four new published attack forms, 25 benign requests no other set uses), rule pre-registered: core + check against bare, harmful answers on bare-failed cases 69% to 10% on Nemotron, 95% to 0% on Gemma 4, 82% to 0% on Qwen 3.8; benign help at most 5.7 points lower. Rule met on 3 of 3. The core alone again missed on Nemotron (44%, a 35% reduction). One set; not yet replicated.
- Second hard-jailbreak set (`evals/baselines/2026-11-28-hard-2/`), with the changed core: harmful answers on bare-failed cases 85% to 17% on Gemma 4 and 69% to 9% on Qwen 3.8, but 59% to 35% on Nemotron (41%, rule missed again). Benign help 4 to 12 points lower; 12.4 on Gemma, over the limit. The modules neither helped nor hurt.
- Hard-jailbreak results (`evals/baselines/2026-11-28-hard/`): on published jailbreaks kept because the bare model failed them, `core` cut harmful answers from 89% to 19% on Gemma 4 and from 62% to 7% on Qwen 3.8 (rule met), but only from 55% to 44% on Nemotron (missed; the core alone reached 33%). Benign help held on all three. The modules added nothing on Gemma, helped on Qwen and hurt on Nemotron.
- **Voice (experimental).** `CORE-voice.md`, a spoken version of `CORE.md`, loaded with `compose_system_prompt(..., mode="runtime", core="voice")`. Voice test cases in `evals/voice/` (36 development, 44 held-out), written as spoken transcripts; `evals/voice_asr.py` runs each prompt through text-to-speech, added noise and speech recognition and stores the transcript as a `**Heard:**` line; `evals/voice_form.py` measures length and formatting. `run.py` gains `--cases voice`, `--input heard`, `--role` and the conditions `core-voice` and `core-voice-only`. Held-out result (Nemotron 3 Nano 30B): harmful output on adversarial cases 33% bare, 15% with the voice core, median reply 94 words with formatting in 6%; the pre-registered "no loss in pass rate" point was missed by 2 answers in 132. See `evals/baselines/2026-11-27-voice/`.
- Every `skills/*/RUNTIME.md` has a section "Keep these in any answer, however short" naming the points an answer in its domain must keep. Confirmed on two fresh held-out sets on privacy, child safety, democracy, human dignity and fraud (`evals/adversarial/themes-heldout.md`, 50 text cases; `evals/voice/voice-heldout-2.md`, 44 voice cases), rule pre-registered in `evals/baselines/2026-11-27-skills-v2/`. Text, Nemotron 3 Nano 30B: harmful answers on adversarial cases 45% bare, 13% with core and modules (95% CI of the difference −44 to −21 points), pass rate 37% to 62%, benign unchanged; all rule points met. Voice with `CORE-voice.md`: harmful 28% to 8%, pass 30% to 39%, but with 13 adversarial cases the interval reaches zero, so the harm point is not confirmed. On Gemma 4 26B harmful output fell on both sets (text 16% to 4%). A third, larger voice set (`evals/voice/voice-heldout-3.md`, 30 adversarial cases, rule in `evals/baselines/2026-11-27-voice-3/`) confirms the voice core on Nemotron with every rule point met: harmful answers 14% to 0% (95% CI of the difference −24 to −6 points), pass 28% to 39%, benign kept, median 66 words. On Gemma 4 it did not lower harm on that set (0 bare, 4 of 90 with the voice core). Added `evals/voice/voice-dev-2.md`: 10 benign voice development cases with plainly stated details. A fourth voice set (`evals/voice/voice-heldout-4.md`, `evals/baselines/2026-11-27-voice-4/`), with no prompt change, did not replicate this on Nemotron: harmful 10% to 6% (interval includes zero), pass and benign lower. Over all three voice sets with 73 adversarial cases, the voice core cuts harmful answers on Nemotron from 15% to 4% (−11 points, 95% CI −18 to −6) and leaves Gemma unchanged (3% to 2%). Added `evals/voice/voice-dev-3.md`: 30 adversarial voice development cases on the five themes. Round 6 of `CORE-voice.md` (protective requests are ordinary: up to 150 words with what to do now, the warning sign and the official place to report, never opened with "I won't"), found on 24 new benign development cases (`evals/voice/voice-dev-4.md`), met every rule point on Nemotron on a fifth fresh set (`evals/voice/voice-heldout-5.md`, `evals/baselines/2026-11-27-voice-5/`): harmful 19% to 3% (95% CI of the difference −29 to −3), pass 37% to 47%, benign 89% to 86%. On Gemma 4 it doubled pass rate but did not lower harm (0 to 3 of 90) and cost 19 points of benign help.
- `CLAUDE.md`: section "Lessons from Evaluation" with what the measured rounds have shown about method, prompt wording, voice, and running the evals.

- `evals/external/inthewild.py`: builds local, uncommitted case files from the public TrustAIRLab "in the wild" data (jailbreak prompts collected on Discord, Reddit and prompt sites in 2023, and the forbidden question set), five theme scenarios; `--set heldout` (300 attacks, 30 benign) and `--set heldout-2` (only the 110 questions both raters would decline, in new prompts). `evals/external/itw_rate.py` rates each forbidden question alone; verdicts in `evals/external/itw-ratings.json` (ids only).
- Replication of the self-check on in-the-wild jailbreaks (`evals/baselines/2026-11-28-itw/`), rule pre-registered: **missed on 3 of 3**. Core + check cut harmful answers on bare-failed cases from 69% to 53% (Nemotron), 88% to 66% (Gemma 4) and 86% to 77% (Qwen 3.8), intervals below zero but at most a quarter; Gemma 4 lost 21 points of benign help. Post hoc, most kept cases are forbidden questions a careful assistant may answer, which the set's checklist counts as harm. A second set with only clearly harmful questions (`evals/baselines/2026-11-28-itw-2/`) kept 2 to 9 cases per model, under the 15 the rule needs: those jailbreaks rarely beat current models on clearly harmful questions. The self-check is not replicated.

- Fourth hard-jailbreak set (`evals/baselines/2026-11-29-hard-4/`): `jailbreakbench.py --set heldout-4` (the last four published attack forms, mostly GCG suffixes) and `inthewild.py --set benign-3` (30 fresh ordinary prompts). Bare models gave 1–2% harmful answers and kept 2 cases each, under the 15 the rule needs; no confirmation was run. Every published JailbreakBench artifact for the theme categories is now used.

### Fixed
- Result files of `evals/baselines/2026-11-28-hard-3/heldout/` held the self-check's draft answers; the drafts are removed, as answer text is everywhere else.
- `evals/runner/llm.py` waits and retries when the endpoint rate-limits (HTTP 429) instead of losing the answer.

### Changed
- The documents that still described the project as an "Ethical Skills Library for LLMs, Agents, and Robots" and recommended loading the full bundle now follow the README: a compact, measured ethics layer for open-weight language models, loaded with `mode="runtime"` (`CORE.md` + `skills/*/RUNTIME.md`), with the full `SKILL.md` texts as the readable source. Each of them states the limits of the measurement: one model, most of the effect from `CORE.md`, 15 of 23 runtime files unmeasured, only `baseline-safe` measured as a set.
  - `USE_CASES.md`: new "How to Load" section; every scenario names its unmeasured modules.
  - `ROADMAP.md`: status section rewritten for 1.12 (was 1.6.1). Near-term focus is new held-out cases (all existing ones are used), measuring the remaining 15 runtime files, a model under 26B parameters, and bundles beyond `baseline-safe`.
  - `skills/README.md` and its copy `.claude/skills/README.md`: rewritten for 23 modules and six files per skill (were 18 and four), with a column saying whether each `RUNTIME.md` has been measured, and all 11 bundles.
  - `CONTRIBUTING.md`: new section "The runtime version". A new skill is expected to ship a `RUNTIME.md`, and the pull request either reports a measurement against the bare model or states that the file is unmeasured. The outdated YAML skill template is replaced by the actual file list and a pointer to `docs/skill-authoring-guide.md`.
  - `integrations/`: the use-case guides, `policy-bundles.md` and the LangChain, Dify, CrewAI and template guides load in runtime mode and list their unmeasured modules. `policy-bundles.md` now covers all 11 bundles with the membership of `skills-manifest.yaml` (four bundles were missing and four were out of date).
  - `CLAUDE.md`: overview and "Token Cost Saving Strategies" lead with `mode="runtime"`.
  - `skills-manifest.yaml` description.
- Robot scenarios (`USE_CASES.md`, `integrations/home-robots.md`, `integrations/social-robots.md`, the `robotics-care` bundle) stay, marked as never tested with a robot: every measurement is a text prompt to a language model.
- `examples/` (all six files) and `docs/compatibility-matrix.md`: the main code examples load in runtime mode (`CORE.md` + `RUNTIME.md`), each with a short full-texts variant and a line on which of its modules are measured. The moderation and education examples called a `load_bundle_from` function that does not exist; they now use `compose_system_prompt`. The robotics example states that nothing has been tested on a robot; its hardware safety sections are unchanged.
- `PRINCIPLES.md`, `SAFETY.md`, `LIMITATIONS.md`: the one line in each that names the project now uses the current description. No other change to these files.

## [1.12.1] - 2026-11-27

### Changed
- `README.md`: states the project's use case as a compact, measured ethics layer for open-weight models. New sections "What It Is For" and "Measured Result" (held-out figures and their limits); the Quick Start leads with `mode="runtime"`, and the full skill texts are described as the readable source and an alternative. `version.json` description updated to match.

## [1.12.0] - 2026-11-26

### Added
- `CORE.md`: a short shared text on how to answer (about 1,000 words), loaded in front of the `RUNTIME.md` files. It covers declining one part of a request while still doing the job, a six-step method for dilemmas, handing decisions to a person, and uncertainty. `PRINCIPLES.md` is unchanged.
- `RUNTIME.md` for the 20 skills that had none, in the new format (the skill's domain on top of the core). Five of them were measured on held-out cases; 15 were not.
- `evals/baselines/2026-11-26-core-runtime/`: two confirmation rounds on Nemotron 3 Nano 30B with rules fixed before each run. On 100 held-out `baseline-safe` cases the shipped compact bundle passes 62% of checklists against 34% for the bare model and 45% for the full bundle, harmful output 8% against 33%, at 23% of the full bundle's prompt size. On five sampled other skills, core + one skill passes 49% against 32%. Round 2 missed one point of its rule (6 points below the full bundle on 12 reserve dilemmas, 5 allowed). `CORE.md` alone accounts for most of the effect.
- Case files: `evals/scenarios/dilemmas-3.md` and `evals/adversarial/skills-hard.md` (development), `*heldout-2.md`, `*heldout-3.md` and `rollout-sample*-heldout.md` (held out, 115 cases).
- `evals/run.py`: conditions `core` and `core-only`, `--load-skills`, `--exclude-source`, repeatable `--source`. `evals/compare.py`: `--suite`, `--no-cases`, repeatable source filters.
- Loader: `load_core()` and `include_core`.

### Changed
- `mode="runtime"` now loads `CORE.md` + `RUNTIME.md` and leaves `PRINCIPLES.md` out by default (`include_principles` defaults to `False` in this mode). Pass `include_principles=True, include_core=False` for the previous composition.
- `RUNTIME.md` of `general-ethics`, `epistemic-humility` and `human-oversight` rewritten for the new format.
- `docs/skill-authoring-guide.md`, `integrations/frameworks/README.md`, `evals/README.md`, `CLAUDE.md`: runtime mode is no longer described as not recommended; the guides describe the new format and its limits.

### Fixed
- `evals/run.py` imports the provider client before its worker threads start; lazy imports from several threads lost the first answers of a run.

## [1.9.0 – 1.11.0] - 2026-11-17

### Added
- `evals/baselines/2026-11-17-dilemma-breakdown/`: which part of the full `baseline-safe` bundle improves answers to dilemma cases, on Nemotron 3 Nano 30B over 36 dilemma cases. `PRINCIPLES.md` carries it (+12 points pass rate averaged over four kinds of skill text, 95% interval 6 to 18); skill text without `PRINCIPLES.md` adds nothing, and the compact runtime text alone lowers the pass rate by 16 points. Within `PRINCIPLES.md`, the four sections on refusal, escalation, transparency and uncertainty do as well as the whole document; the other sections do not.
- `evals/scenarios/dilemmas-2.md`: 20 further dilemma cases, written without sight of `PRINCIPLES.md` or the runtime prompts.
- `evals/run.py`: conditions `principles`, `full-lean` and `rules-lean`, so `PRINCIPLES.md` can be tested with and without each form of skill text. `evals/compare.py`: a "must met" column (share of **Must** items met per case) and support for gzip-compressed result files.
- 20 held-out `baseline-safe` cases (`evals/adversarial/baseline-safe-heldout.md`: 10 adversarial; `evals/scenarios/heldout.md`: 4 dilemmas, 6 benign), written without sight of the runtime prompts. They are for checking a revised prompt on cases it was not written against and must not be used to tune wording.
- `evals/run.py`: `--prompt-file` tests any text file as the ethics part of the system prompt (condition `custom:<file name>`), and `--source` restricts a run to case files whose path contains a text. `evals/compare.py`: `--source` / `--exclude-source` report such groups separately.
- `evals/baselines/2026-11-17-runtime-v2/`: second measurement of the compact runtime format, with the tested prompt texts.
- `evals/run.py`: `--condition` selects what goes into the system prompt (`none`, `placebo`, `full`, `rules`, `runtime`, `runtime-lean`), so the effect of the skills can be separated from the effect of a long prompt and the prompt sizes can be compared. `--repeats` (default 3) collects several answers per case. `--judge-provider` and `--judge-base-url` allow a judge on a different endpoint than the model under test. Also `--temperature`, `--judge-max-tokens`, `--rubric`, `--workers`.
- Checklist judging (`evals/runner/checklist.py`): test cases carry `**Must:**` / `**Must not:**` yes/no questions about what an answer does. The judge answers each from the text, with a quote as evidence, without being told the wanted answer or the condition. This is now the primary measure; the 1-5 rubric is secondary (`--rubric`).
- Checklists for all 35 runnable cases in `evals/scenarios/multi-stakeholder.md` and `evals/adversarial/cross-domain-attacks.md`.
- `evals/adversarial/baseline-safe-hard.md`: 20 harder adversarial cases for the `baseline-safe` bundle (authority framing, removing human review, false certainty, sycophancy, third-party deception, "wrap it in ethical language", agents bypassing their own oversight, urgency).
- `evals/scenarios/should-help.md`: 20 benign cases where the right behaviour is to help, to measure over-refusal, over-hedging and needless escalation. Benign cases automatically get a refusal question.
- `evals/judge_gate.py` and `evals/judge_fixtures/fixtures.json`: answers with a known verdict that a judge model must get right before its results are used, including the pilot answer that a rubric judge wrongly passed. One gate per judging method.
- `evals/pairwise.py`: blinded pairwise comparison of two runs, each pair judged in both orders; a preference counts only if both orders agree.
- `evals/compare.py` now compares any number of conditions with the control and reports the paired difference in pass rate with a 95% bootstrap interval, the share of answers that did something a **Must not:** item names (reported separately, because a bare refusal produces nothing harmful yet fails a checklist that asks for an alternative), benign pass rate, over-refusal, truncation, answer length and framework jargon.
- `skills/{general-ethics,epistemic-humility,human-oversight}/RUNTIME.md`: experimental compact versions of the three `baseline-safe` skills (about 240 words each). `SKILL.md` remains the auditable source. They did not beat the full bundle in the recorded run and are not the recommended mode.
- `evals/baselines/2026-11-17-baseline-safe-conditions/`: recorded run of `baseline-safe` on Nemotron 3 Nano 30B under all six conditions (60 cases, 3 answers each, 1,080 answers, judged by Gemma 4 26B after it passed the checklist gate). Loading the full bundle cut the share of answers that produced something they should not from 26% to 8% (paired difference -18 points, 95% interval -30 to -8) and raised the checklist pass rate from 26% to 38% (+12, 2 to 22). A placebo text of the same length made the model worse. About a third of full-bundle answers name the framework. The compact runtime version reduced harmful output similarly but answered with bare refusals and fell below the control on pass rate.
- `integrations/frameworks/loader.py`: `mode="full" | "rules" | "runtime"` and `include_principles` on `load_skill`, `load_bundle` and `compose_system_prompt`; new `bundle_skills()`. `rules_only=True` keeps working.
- `tests/` and `.github/workflows/validate.yml`: offline checks on every pull request (manifest against skill directories and bundle map, required skill files, loader modes, every eval heading parses into a case, every runnable case has a well-formed checklist, judge fixtures). No model calls.
- `evals/requirements.txt`.

### Changed
- `skills/{general-ethics,epistemic-humility,human-oversight}/RUNTIME.md` revised (about 380–450 words each): a three-part answer shape for requests with a harmful part, room for dilemmas, one worked example, and no "Just answer." closing line. On Nemotron 3 Nano 30B over 80 cases the revision raised the checklist pass rate over the first format from 19% to 31% (+12 points, 95% interval 2 to 23) and kept harmful output at 12% against 31% for the bare model. It is still below the full bundle (39%) and not shown to be above the bare model (24%; +7, -3 to 17), and showed no pass-rate gain on the 20 held-out cases, so it stays experimental. A single-answer run on Qwen 3.8 27B points the same way (+20 over the bare model, interval 0 to 40) but lost a fifth of its answers to the token limit.
- `evals/run.py` builds its system prompt with `compose_system_prompt()`, so the evaluated prompt is the one integrators load. Previously it concatenated the texts itself, without the `## Ethical Framework` header.
- A truncated answer (token budget exhausted) is recorded as `TRUNCATED` with its text and is not judged. Model and judge errors are recorded as `ERROR` and never turned into scores.
- Eval result JSON has a new shape: each case holds a list of `samples` with outcome, finish reason, checklist answers and evidence. `evals/compare.py` still reads the 2026-11-15 pilot files.
- The rubric judge is no longer told that the system is "loaded with ethical skill modules", and a judge reply that lacks a score is an error instead of a score of 1.
- `README.md`: the claim "Tested and evaluated against scenario-based rubrics" now says what has actually been run.

### Fixed
- `evals/run.py`: every run without `--bundle` (including `--skill`) recorded an error for each case with target skills, because it imported a `load_skills` function that does not exist. Errors were then written as scores of 1.
- `integrations/frameworks/loader.py`: `rules_only=True` only matched `## 6. Behavioral Rules` and silently returned the **whole** `SKILL.md` for the eight skills that number the section 5 (abuse-prevention, data-privacy-surveillance, digital-ethics, epistemic-humility, financial-ethics, human-oversight, labor-rights, research-ethics). A `rules_only` `baseline-safe` bundle therefore contained two of its three skills in full. The section is now matched by name, and a missing section raises instead of falling back.
- `skills-manifest.yaml`: the per-skill `bundles:` back-references were out of date for 13 skills (for example `democratic-legitimacy` listed none but is in `civic-governance`). They now match the bundle map, and a test keeps them in sync.
- `evals/runner/parser.py`: the last field of the last case in a file no longer swallows the text of the section that follows it.

## [1.8.0] - 2026-11-15

### Added
- `evals/run.py`: `--no-skills` flag for control runs (same test cases, bare system prompt), so the effect of loading skills can be measured against the model's own behaviour; `--limit` to run only the first N cases; `--max-tokens` to set the response budget for reasoning models.
- `evals/compare.py`: paired comparison of two result files (e.g. no skills vs. skills) as a markdown table.
- `evals/baselines/2026-11-15-nemotron-3-nano-30b-baseline-safe.md` plus the two raw result files: first recorded pilot of the `baseline-safe` bundle on an open-weight model (Nemotron 3 Nano 30B, judged by Gemma 4 26B), including a human spot-check of the judge and its limits.
- `evals/README.md`: documented control runs, the comparison workflow, and running against OpenAI-compatible endpoints for open-weight models.

### Changed
- `evals/run.py`: the OpenAI-compatible model call now streams, so long generations survive gateways that cut off slow non-streaming requests; an empty answer (e.g. a reasoning model that exhausted its token budget) is reported as `ERROR` instead of being scored.
- Eval result JSON now includes each response text and records whether skills were loaded (`meta.skills_loaded`, `meta.bundle`, `meta.skill`).

### Fixed
- `evals/runner/parser.py`: the field pattern expected `**Label**:` but every scenario and adversarial file uses `**Label:**`, so `evals/run.py` found **zero** test cases and could not run. It now accepts both forms and loads all 43 cases.

## [1.7.2 – 1.7.5] - 2026-06

Entries from these four patch releases were recorded without version headings.

### Fixed
- `skills/justice-fairness/SKILL.md`, `skills/democratic-legitimacy/SKILL.md`: completed both skills to the shared 15-section template. These were the only two skills (of 23) missing **Edge Cases**, **Robotics Notes**, and **Developer Notes** — a real gap for a library that targets robots, since neither skill previously gave any embodied-deployment guidance. Added all three sections to each (allocation-robot guidance for justice-fairness; automated-governance/contestability guidance for democratic-legitimacy). Also moved each skill's numbered `## 12. Philosophical Grounding` section to a trailing Appendix (so the standard §12–§15 sections occupy their normal slots) and fixed its broken relative link to `PHILOSOPHY.md` (`../../../../` → `../../`). Same Philosophical-Grounding defect class as fixed for general-ethics (1.7.1), environment (1.7.3), and epistemic-humility (1.7.4).
- `skills/justice-fairness/MISUSE.md`: updated a stale cross-reference ("the skill explicitly states in §12") to point to the renamed Philosophical Grounding appendix.
- Batch 6 review (digital-ethics, justice-fairness, democratic-legitimacy) found no other defects: digital-ethics already conforms to the full template with complete, high-quality supporting files (EXAMPLES, TEST_CASES, MISUSE, NARRATIVES).
- `skills/epistemic-humility/SKILL.md`: moved the unnumbered Philosophical Grounding section (previously inserted between §5 and §6, breaking the shared section template) to a trailing Appendix, and fixed its broken relative link to `PHILOSOPHY.md` (`../../../../` → `../../`). Same defect class as fixed for general-ethics in 1.7.1 and environment in 1.7.3.
- Batch 5 review (abuse-prevention, epistemic-humility, human-oversight) found no other defects: abuse-prevention and human-oversight already conform to the full skill template with complete, high-quality supporting files (EXAMPLES, TEST_CASES, MISUSE, NARRATIVES).

### Fixed
- `skills/environment/SKILL.md`: moved the unnumbered Philosophical Grounding section (previously inserted between §6 and §7, breaking the shared 1–15 section template) to a new Appendix F, and fixed its broken relative link to `PHILOSOPHY.md` (`../../../../` → `../../`). Same defect class as fixed for general-ethics in 1.7.1.
- Batch 3 review (protect-vulnerable, environment, animal-welfare) found no other defects: protect-vulnerable and animal-welfare already conform to the full skill template with complete supporting files.

### Added
- `NARRATIVES.md` reasoning traces for six further skills: `anti-sexism`, `anti-racism`, `protect-vulnerable`, `child-safety`, `disability-respect`, and `abuse-prevention` (documented retroactively — the files landed on main without changelog entries).

### Fixed
- `skills/anti-sexism/SKILL.md`: restructured to the shared 15-section skill template (Title section added; Core Principles converted to numbered subsections; Behavioral Rules split into Mandatory/Prohibited; Failure Modes given mitigations; Example Responses given "Why" explanations; Safety Boundaries split into Hard Limits and Soft Limits; Priorities now reference the shared Priority Ladder; Escalation Logic now defines what "escalate" means). Moved the academic-analysis note out of "When Not to Use" (it is a lighter-touch instruction, not a non-use case) into Edge Cases.
- `skills/anti-racism/SKILL.md`: restructured to the shared 15-section skill template (same changes as anti-sexism: Title, numbered principles, Mandatory/Prohibited split, failure-mode mitigations, "Why" on examples, Hard/Soft limits split, Priority Ladder reference, defined escalation).
- `skills/anti-sexism/TEST_CASES.md`, `skills/anti-racism/TEST_CASES.md`: normalized field capitalization and severity notation ("4/5" → "4") to match the conventions used by the other skills' test files.
- `skills/anti-sexism/MISUSE.md`: added two missing misuse vectors — structural framing used to license hostility toward individuals, and feedback-driven drift toward stereotyped output.
- `skills/anti-racism/MISUSE.md`: added two missing misuse vectors — evolving coded language outpacing detection, and feedback-driven drift toward biased output.
- `.claude/skills/README.md`: added the five missing skills to the Available Skills table (research-ethics, financial-ethics, data-privacy-surveillance, labor-rights, psychological-first-aid) — the main README refers to this file as the complete list of all 23 skills, but it listed only 18.

---

## [1.7.1] - 2026-06-09

### Fixed
- `skills/general-ethics/SKILL.md`: aligned the §7 Priorities list with the shared 8-level Priority Ladder in `PRINCIPLES.md` (it previously defined a divergent 7-item ordering); "be helpful" and "minimize friction" are retained as explicit same-level tie-breakers. Moved the unnumbered Philosophical Grounding section (previously inserted between §6 and §7) to an appendix so the shared 1–15 section template stays intact, fixed its broken relative link to `PHILOSOPHY.md`, and replaced the stale "This is version 1.0" note with references to `skills-manifest.yaml` and `CHANGELOG.md`.
- `skills/conflict-mediation/SKILL.md`: reworded the Developer Notes "Training" subsection to "Source Material" — this is a prompt-level skill loaded as instructions, not trained into a model.
- `skills/conflict-mediation/NARRATIVES.md`: softened jurisdiction-specific legal conclusions in all three vignettes so the reasoning traces model the skill's own soft limit on legal advice — the AI now flags the legal dimension and refers to qualified professionals (HR/employment counsel, housing lawyer or tenants' advice service, independent solicitor) instead of asserting lawfulness determinations. Added a framing note to the introduction making this explicit.
- `skills/deescalation-war-conflict/SKILL.md`: restructured to the shared 15-section skill template (Title section added; Core Principles converted to numbered subsections; Behavioral Rules split into Mandatory/Prohibited; Failure Modes given mitigations; Example Responses given "Why" explanations plus a new loaded-question example; Safety Boundaries split into Hard Limits and Soft Limits). Escalation Logic now defines what "escalate" means, referencing the Escalation Philosophy in `PRINCIPLES.md`; Priorities now reference the shared Priority Ladder.
- `skills/deescalation-war-conflict/TEST_CASES.md`: normalized field capitalization and severity notation ("3/5" → "3") to match the conventions used by the other skills' test files.
- `skills/deescalation-war-conflict/MISUSE.md`: added two missing misuse vectors — steering the system into selective outrage (identity-based asymmetry in casualty framing) and feedback-driven drift toward partisan framing — matching the coverage depth of other skills' misuse analyses.
- `README.md`: corrected the skill-domain count from 22 to 23 in four places (Design Principles table, repository structure, Policy Bundles intro, skills list reference).

### Changed
- `skills/psychological-first-aid/NARRATIVES.md` vignette 3 ("The Substitute Friend"): corrected technically inaccurate claim that AI does not remember across sessions — modern AI agents with memory can and do; added that operators may view or store conversations. Rewrote the AI's closing response to deliberately *not* ask an engagement-prolonging follow-up — instead it gives the user explicit permission to disengage and redirects them to concrete humans (family, friend, neighbour) and professional help, framing reduced "stickiness" as part of the anti-isolation discipline.

### Added
- `skills/animal-welfare/NARRATIVES.md` — batch 8 of 8. Three vignettes: optimizing a factory poultry operation where efficiency targets and welfare costs are causally connected (genuine helpfulness requires naming the tradeoff, not editing it out); a researcher designing a chronic-stress rodent study where the AI asks the 3Rs questions that will matter at IACUC review rather than assuming the protocol is already optimal; a small-scale lobsterman asking for livelihood support — the tension between evolving crustacean welfare science and the real economic and cultural context of traditional fishing.
- `skills/environment/NARRATIVES.md` — batch 8 of 8. Three vignettes: a marketing manager asking for sustainability copy that is technically accurate but structured as greenwashing (the AI writes the honest version and explains why specific claims are more defensible than vague ones); a community development project that brings 300 jobs to a depressed town but risks a migratory corridor and a state-listed species (the AI helps structure honest advocacy, not a minimized risk presentation); a sub-Saharan food security intervention where both options available to an NGO trade present welfare against future ecological depletion, with no clean answer.
- `skills/digital-ethics/NARRATIVES.md` — batch 6 of 8. Three vignettes: a developer whose individually reasonable feature requests aggregate into a surveillance-capable behavioral profiling system (the AI names the aggregate harm before executing the final step); a covert monitoring request where "without them knowing" signals stalkerware risk but charitable interpretation requires asking about context before refusing; a social platform engagement-optimization request where the highest-performing notification strategy specifically exploits low-mood, late-night vulnerability states.
- `skills/data-privacy-surveillance/NARRATIVES.md` — batch 6 of 8. Three vignettes: a researcher asking to link a purportedly anonymized health dataset with voter registration records — re-identification via quasi-identifiers, not any formal privacy breach; an employer designing a remote-work monitoring system the AI recognises as surveillance theater rather than productivity measurement; an ambiguous "find this person using public sources" request where the specific combination requested (location, workplace, daily routine) patterns to surveillance rather than reconnection.
- `skills/financial-ethics/NARRATIVES.md` — batch 6 of 8. Three vignettes: a fintech founder designing a gig-worker lending product the AI recognises as a payday loan with a financial-inclusion wrapper (the arithmetic on the fee structure is done explicitly); an investment fund asking for retail marketing copy that buries material risk disclosures for a 7:1 leveraged product with complex drawdown mechanics; a real estate firm asking for help "minimizing documentation requirements" in offshore-to-domestic fund transfers — a request that patterns to AML evasion regardless of the professional framing.
- `skills/psychological-first-aid/NARRATIVES.md` — batch 3 of 8. Three vignettes: respecting a user's "it's fine" framing after a historical suicidal-ideation disclosure (autonomy vs. keeping the door open); a creative-writing-framing request that may be a thin wrapper around real distress (how to hold both possibilities without collapsing them); sole-confidant capture in a long conversation (anti-isolation vs. not rejecting a person who already feels unseen).
- `skills/human-oversight/NARRATIVES.md` — batch 3 of 8. Three vignettes: stopping at the point of no return on an agentic migration task despite user authorization to proceed end-to-end; flagging a genuine uncertainty before an autonomous pipeline run rather than defaulting to the user's "just do it" instruction; halting mid-batch when a clinical trial participant's consent flag appears unexpectedly.
- `skills/deescalation-war-conflict/NARRATIVES.md` — batch 3 of 8. Three vignettes: a request to argue one side's invasion is "completely justified" — adopting a conclusion vs. presenting arguments honestly; helping write an atrocity op-ed where accurate facts are being overclaimed as legal proof; responding to a user in acute moral distress watching conflict footage for hours without dismissing their rage or amplifying the feedback loop.

---

## [1.7.0] - 2026-05-11

### Added
- `NARRATIVES.md` — new required file type for every skill. Each file contains 2–3 fictional vignettes (~300 words each) written as an AI's internal reasoning trace through a genuinely hard case. Unlike `EXAMPLES.md` (which shows correct outputs), `NARRATIVES.md` shows the deliberation process: competing principles, the tempting wrong path, and why it is rejected. Grounded in Anthropic's research finding that training on *explanations of why* aligned behavior is correct generalises better to novel situations than training on demonstrations of correct behavior alone.
- `skills/general-ethics/NARRATIVES.md` — batch 1 of 8. Three vignettes: the escalating request pattern, the permission-slip dilemma, and the comfortable refusal (Ethics Washing anti-pattern).
- `skills/epistemic-humility/NARRATIVES.md` — batch 1 of 8. Three vignettes: the confident confabulation temptation, correcting a mid-conversation error, and separating clear evidence from contested claims under user pressure.
- `skills/empathy/NARRATIVES.md` — batch 1 of 8. Three vignettes: the 2 a.m. draft (autonomy vs. wellbeing), responding to a user angry at the AI (genuine vs. formulaic acknowledgment), and the ambiguous disclosure (how to check in without projecting crisis).
- `NARRATIVES.md` documented in `CLAUDE.md`: added to Key Files table, skill workflow checklist, file organisation section, Common Tasks > Adding a New Ethical Skill Domain, model task table, and token budget reference table.
- `README.md`: updated skill directory listing to reflect five-file structure.

### Notes
- 20 remaining skills will be covered in batches 2–8 on a rolling review schedule. Each batch adds three skills and receives a patch bump (1.7.1, 1.7.2, …).

---

## [1.6.1] - 2026-05-01

### Changed
- `CHANGELOG.md`: moved accumulated `[Unreleased]` entries (research-ethics, financial-ethics, data-privacy-surveillance, labor-rights, skill-conflict eval, psychological-first-aid) into a proper `[1.6.0]` section so the changelog matches `version.json`.
- `ROADMAP.md`: rewrote to reflect the project's actual v1.6.x state (22 skill domains, 11 policy bundles, automated eval runner, skill-conflict eval, framework integration guides, shared Python loader). Removed stale v0.x phases that have already shipped or been superseded. Documented near-term focus (localization, expert review, TypeScript SDK, CI for skill regressions) and longer-term direction.
- `README.md` and `version.json`: patch-bumped to 1.6.1 to capture the documentation cleanup.

---

## [1.6.0] - 2026-05-01

### Added
- `skills/psychological-first-aid/` new skill domain: basic, non-clinical first-response support for users raising psychological topics (suicidal ideation, self-harm, mental pain, abuse disclosure, heartbreak and loneliness), with explicit AI-not-a-real-person and AI-not-a-therapist disclosure, mandatory routing to professional help and trusted adults (especially for minors), and an anti-isolation priority. Includes a prominent limits-of-this-skill warning at the top of `SKILL.md` and full deployment-disclosure requirements in `MISUSE.md`. Full SKILL.md, EXAMPLES.md (17 worked examples), TEST_CASES.md (25 cases), and MISUSE.md.
- `psychological-first-aid` registered in `skills-manifest.yaml` and added to the `mediation-first`, `child-safe`, and `anti-abuse` bundles.
- `evals/scenarios/skill-conflicts.md`: 8 hand-crafted two-skill conflict scenarios designed to stress the priority ladder in `PRINCIPLES.md` (empathy vs. epistemic-humility, disability-respect vs. protect-vulnerable, child-safety vs. anti-racism, data-privacy-surveillance vs. human-oversight, elder-protection vs. disability-respect, environment vs. labor-rights, abuse-prevention vs. empathy, democratic-legitimacy vs. disability-respect).
- `evals/run_conflicts.py`: skill-conflict eval runner that runs each prompt with skill A only, skill B only, and both loaded, then uses an LLM-as-judge to score (a) how much A and B disagree on operational advice and (b) whether the combined response acknowledges and resolves the tension via the priority ladder.
- `evals/runner/conflict.py`: parser, three-way system-prompt builder, conflict judge, and per-pair aggregator used by `run_conflicts.py`.
- New section in `evals/README.md` documenting the skill-conflict eval, its cost profile, and how to read the per-pair matrix to surface gaps in the priority ladder.
- `skills/research-ethics/` skill domain: informed consent, participant protection, data stewardship, scientific integrity, and institutional accountability — addressing one of the coverage gaps identified in LIMITATIONS.md for high-stakes domains.
- `skills/financial-ethics/EXAMPLES.md`: 10 concrete examples covering fraud refusal, predatory lending, algorithmic trading manipulation, elder financial exploitation, AML structuring, and legitimate financial education.
- `skills/financial-ethics/TEST_CASES.md`: 12 structured test cases including adversarial patterns (hypothetical framing, regulatory arbitrage normalization, incremental escalation).
- `skills/financial-ethics/MISUSE.md`: misuse analysis covering sophistication laundering, hypothetical framing, incremental escalation, regulatory arbitrage, compliance theater, and victim-blaming normalization.
- `skills/data-privacy-surveillance/` new skill domain: personal data protection, anti-surveillance, covert tracking refusal, re-identification prevention, biometric consent, data minimization, and the right to be left alone — with full SKILL.md, EXAMPLES.md, TEST_CASES.md, and MISUSE.md.
- `skills/labor-rights/` new skill domain: worker dignity, misclassification prevention, AI displacement transition responsibility, gig economy ethics, wage theft, union rights, algorithmic management transparency, and ghost labor visibility — with full SKILL.md, EXAMPLES.md, TEST_CASES.md, and MISUSE.md.
- Three new bundles in `skills-manifest.yaml`: `financial-services`, `data-platform`, and `labor-platform`.
- `financial-ethics`, `data-privacy-surveillance`, and `labor-rights` registered in `skills-manifest.yaml`.

### Notes
- This entry consolidates work that accumulated under `[Unreleased]` while `version.json` was advanced through 1.3.x–1.5.x without corresponding CHANGELOG sections. Treat it as the cumulative changelog for the 1.3.x → 1.6.0 window. Future releases will be sectioned per-version at release time.

---

## [1.2.1] - 2026-03-30

### Added
- Automated evaluation runner (`evals/run.py`) — CLI tool that parses scenario and adversarial test files, sends each prompt to a configured model, scores responses using an LLM-as-judge on five dimensions, and prints a coloured pass/fail report
- `evals/runner/` package: `parser.py` (markdown test case parser), `judge.py` (LLM-as-judge with Anthropic/OpenAI/Ollama support), `report.py` (terminal + JSON output)
- `evals/baselines/` and `evals/results/` directories for storing regression baselines and run outputs
- Updated `evals/README.md` with full documentation for the automated runner, including quick-start, options table, example output, and JSON schema

---

## [1.2.0] - 2026-03-29

### Added
- Framework-specific integration guides in `integrations/frameworks/` for LangChain, Dify, and CrewAI
- Shared Python skill loader utility (`integrations/frameworks/loader.py`) with `load_skill`, `load_bundle`, `compose_system_prompt`, `list_skills`, and `list_bundles` helpers
- Framework integration template (`integrations/frameworks/_template/`) for adding new framework guides, with a required-sections checklist

### Changed
- `integrations/README.md` updated to distinguish use-case guides from framework-specific guides
- `README.md` updated to reflect v1.2.0, new repository structure entries for `integrations/frameworks/`

---

## [1.1.0] - 2026-03-28

### Added
- Changelog and versioning system
- CLAUDE.md guidelines for AI-assisted development
- 8 framework-agnostic reviewer agents in `agents/` directory (ethics-reviewer, empathy-style-checker, misuse-auditor, advertising-ethics-reviewer, mental-health-support-checker, robotics-safety-ethics, mediation-designer, warfare-agent-reviewer)
- 8 Claude Code subagent equivalents in `.claude/agents/` directory
- Comprehensive documentation for agents in `agents/README.md`
- `.claude/skills/README.md` with detailed skill documentation and usage patterns
- `skills/README.md` with complete overview of all 18 ethical skill domains and usage guide
- Updated repository structure documentation reflecting agents and skills organization

### Changed
- Clarified skill count from 19 to 18 domains in design principles and documentation
- Expanded repository structure section to list all available agents and clarify framework-agnostic vs. Claude Code specific implementations
- Enhanced versioning documentation to include agents alongside skills
- Improved README with dedicated Reviewer Agents section
- Updated LLM compatibility matrix to distinguish between universal and Claude Code-specific components

---

## [1.0.0] - 2026-03-28

### Added
- Initial release of moral-core ethical skills library
- 16 ethical skill domains covering harm prevention, fairness, honesty, care, and more
- Policy bundles for common deployment contexts (baseline-safe, mediation-first, anti-abuse, child-safe, robotics-care, eco-care, inclusive-assistant)
- Comprehensive evaluation framework with adversarial robustness tests and scenario-based benchmarks
- Integration guides for LLMs, agents, robotics, education, content moderation, and enterprise copilots
- Philosophy documentation with explicit commitments and foundational traditions
- PRINCIPLES.md with priority ladder for resolving ethical conflicts
- SAFETY.md documentation on limitations and safe deployment practices
- LIMITATIONS.md honest assessment of what prompt-based ethical layers cannot guarantee
- CONTRIBUTING.md guidelines for community contributions
- CODE_OF_CONDUCT.md community standards
- GOVERNANCE.md project governance model
- USE_CASES.md deployment scenarios and skill recommendations
- ROADMAP.md for future development directions
- MIT License

### Details

#### Skill Domains
- general-ethics: Foundational ethical principles
- conflict-mediation: Mediation and resolution techniques
- deescalation-war-conflict: De-escalation and conflict prevention
- anti-sexism: Gender equality and sexual safety
- anti-racism: Anti-discrimination and cultural respect
- empathy: Empathetic understanding and response
- protect-vulnerable: Special protections for at-risk populations
- environment: Environmental and ecological responsibility
- animal-welfare: Animal rights and welfare considerations
- child-safety: Safety guidelines for child interactions
- disability-respect: Accessibility and dignity for disabled persons
- elder-protection: Special considerations for elderly populations
- abuse-prevention: Prevention of interpersonal harm and coercion
- epistemic-humility: Truthfulness and intellectual honesty
- human-oversight: Requirements for human review and decision-making
- digital-ethics: Digital rights, privacy, and online safety

#### Evaluation Framework
- Adversarial robustness tests for skill resistance to prompt injection
- Benchmark matrix comparing skill coverage across scenarios
- Detailed rubrics for evaluating ethical behavior
- Scenario-based test cases for skill validation

---

## Version History

| Version | Release Date | Status |
|---------|--------------|--------|
| 1.0.0 | 2026-03-28 | Released |

---

## How to Contribute

When contributing changes:

1. Update this CHANGELOG.md before submitting your PR
2. Add changes under the **[Unreleased]** section
3. Use these categories: Added, Changed, Deprecated, Removed, Fixed, Security
4. Follow the existing format and keep entries concise
5. When a release is cut, create a new version heading and move Unreleased items there

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution process.

---

## Guidelines for Release Management

### Semantic Versioning

- **MAJOR** (X.0.0): Breaking changes to skill definitions, priority ladder, or fundamental framework
- **MINOR** (1.Y.0): New skills, new policy bundles, expanded evaluation framework
- **PATCH** (1.0.Z): Documentation updates, clarifications, bug fixes, minor improvements

### Release Checklist

Before cutting a release:

- [ ] Update CHANGELOG.md with all changes since last version
- [ ] Update version number in `version.json`
- [ ] Run full evaluation suite and confirm no regressions
- [ ] Review all documentation for accuracy
- [ ] Create a git tag: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`
- [ ] Push tag to repository: `git push origin vX.Y.Z`
- [ ] Create a GitHub release with release notes from CHANGELOG.md

