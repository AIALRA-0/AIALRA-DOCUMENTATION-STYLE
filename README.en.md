<div align="center">
  <img src="assets/readme/documentation-style-hero.svg" alt="AIALRA technical documentation flow from verified sources to a first-reader-ready deliverable" />

<h1 align="center">AIALRA Documentation Style</h1>
**Help first-time readers understand the result, judge the boundary, and take the next action**

<sub>Every status, quantity, and date in this document is based on the current `SKILL.md`, Git history, and GitHub repository metadata</sub>

<img src="https://img.shields.io/badge/visibility-public-2EA44F" alt="Public repository" />
<img src="https://img.shields.io/badge/artifact-SKILL.md-7C6CFF" alt="Single-file Skill" />
<img src="https://img.shields.io/badge/language-Simplified%20Chinese-26C6DA" alt="Simplified Chinese first" />
<img src="https://img.shields.io/badge/status-active-2EA44F" alt="Actively maintained" />
<img src="https://img.shields.io/badge/license-not%20declared-D29922" alt="No repository license declared" />

[简体中文](README.md) · [Core rules](#2-core-rules) · [Explanation model](#4-explanation-model) · [Workflow](#6-workflow) · [Scope](#9-scope-boundary)
</div>

<div align="center">
  <sub>Figure 1. Verified facts move through structure and explanation into a first-reader-ready technical document</sub>
</div>

## 1. Project scope

AIALRA Documentation Style is a repository-contained Skill for Chinese technical writing with low information density, clear provenance, and explicit boundaries [1]

A Skill is a reusable set of working instructions. This repository stores its name, trigger description, writing rules, and delivery checklist in one [`SKILL.md`](SKILL.md)

The specification guides documentation collaboration. It does not change implementation logic, guess unverified facts, or replace architecture, security, legal, or domain acceptance

## 2. Core rules

<div align="center">

| Reading problem | Required treatment | Expected outcome |
| --- | --- | --- |
| The reader does not know where to start | Lead with the result, use, or deliverable | The first screen establishes a reading goal |
| A technical term appears as a name only | Add definition, purpose, shape, and source | The object is recognizable on first mention |
| Responsibility is ambiguous | Name the responsible party and action | The reader knows who owns the next step |
| Failure paths are missing | Explain the boundary for risky objects | The result of crossing a boundary is known |
| One sentence contains too many objects | Break four or more items into named list entries | Each information unit remains readable |
| A conclusion cannot be traced | Follow verified code, configuration, material, and standards | Important claims lead back to evidence |
| Terms change across sections | Keep one stable name for each object | Cross-section interpretation remains stable |
| Examples include real data | Use neutral names, obvious placeholders, and `.invalid` domains | Credentials and personal data stay out of documents |

Table 2.1. Reading problems addressed by the specification

</div>

## 3. Decision priority

<div align="center">

| Priority | Source | Treatment |
| ---: | --- | --- |
| 1 | Current instruction | Follow the user's explicit requirement for this task |
| 2 | Factual source | Follow verified code, configuration, material, and external standards |
| 3 | Repository constraint | Follow maintenance rules declared by the current repository |
| 4 | This specification | Apply its writing rules where higher-priority sources are silent |

Table 3.1. Conflict-resolution order

</div>

Only conflicts that materially change the result should be returned to the user. Other conflicts should be explained and resolved directly [1]

## 4. Explanation model

<div align="center">

| Element | Question | Apply it when |
| --- | --- | --- |
| Definition | What is the object and its stable name | Every important first mention |
| Purpose | Which problem does it solve and why is it needed | Every important first mention |
| Shape | Which structure or minimum example identifies it | Every important first mention |
| Source | Where does the fact come from and how is it verified | Every important first mention |
| Responsibility | Who fills, runs, reviews, or maintains it | The object involves an operation |
| Boundary | What happens when a requirement is not met | The object has a failure path |

Table 4.1. Six explanation elements for an important technical object

</div>

Definition, purpose, shape, and source are the base elements. Responsibility and boundary are added when the object involves an operation or failure path [1]

## 5. Document structure

<div align="center">

| Content unit | Structural rule | Common failure |
| --- | --- | --- |
| Paragraph | Carry one main conclusion | Mix background, decision, steps, and limitations |
| List | Explain one named object per item | Continue stacking unnamed objects inside one item |
| Table | Map repeated fields or compare dimensions | Force a simple fact into a large table |
| Mermaid | Show a genuinely complex relationship or sequence | Replace a one-sentence explanation with a diagram |
| Example | Prove one concept in the immediately adjacent text | Prove multiple rules or use real data |
| Identifier | Preserve code, field, command, and standard names | Translate names that machines consume |
| Uncertainty | Label assumptions, pending facts, and inferences | Present an unverified statement as fact |

Table 5.1. Organization of content units

</div>

Chinese prose does not use the Chinese full-stop character. A semicolon can separate clauses inside a paragraph, while paragraphs and list entries end without terminal Chinese punctuation [1]

## 6. Workflow

<div align="center">

```mermaid
%% One documentation task from scope confirmation to delivery
flowchart TB
    Scope[Confirm reader, purpose, and edit boundary] --> Sources[Read factual sources and mark unknowns]
    Sources --> Structure[Create the smallest structure that answers the core question]
    Structure --> Explain[Add explanation elements for important objects]
    Explain --> Safety[Check examples, privacy, and failure boundaries]
    Safety --> Review[Run the one-time delivery checklist]
    Review --> Decision{Are factual and comprehension gaps fixed}
    Decision -->|No| Fix[Fix the issues found in this delivery]
    Fix --> Review
    Decision -->|Yes| Deliver[Deliver and stop this rewrite]
```

Figure 6.1. Execution order for one writing task

</div>

The process performs one check before delivery. Another iteration begins only after user feedback or a change in facts [1]

## 7. Technical-content rules

<div align="center">

| Object | Required content | Failure boundary |
| --- | --- | --- |
| Configuration field | Full path, type, required state, values, default, and minimum example | State the deterministic validation failure |
| Command | Prerequisite, complete shape, key parameters, executor, and success result | State the result of invalid use or execution failure |
| State | Real state value, current meaning, entry source, and next command | State what happens when the command is invalid for the state |
| Protocol | Separate textual protocols from machine rules, then explain responsibility in data-flow order | Name the owner of the final state transition |
| Example | Goal, size, source, safety, and executability | Never present placeholders as deployable production values |

Table 7.1. Facts required for common technical objects

</div>

A textual protocol is interpreted by an Agent, user, or external executor. A machine rule is checked by executable constraints and returns a deterministic state [1]

## 8. Usage

The repository has no installer, dependency manifest, or automated release. [`SKILL.md`](SKILL.md) is the sole specification source

First, after obtaining authorization to use the repository content, place `SKILL.md` in a controlled directory supported for repository or personal Skills

Second, confirm that the runtime can read the `name` and `description` fields in the frontmatter

Third, enable the Skill for Chinese technical reports, plans, status updates, tables, explanations, or project documentation

Fourth, keep current user instructions, factual sources, and repository rules at higher priority than general writing preferences

## 9. Scope boundary

<div align="center">

| Task | Applicable | Reason |
| --- | --- | --- |
| Chinese technical report or project guide | Yes | First-time readers need concepts and boundaries |
| Status update, plan, or review conclusion | Yes | Source, ownership, and next action must be explicit |
| Configuration, command, or protocol explanation | Yes | The specification contains dedicated explanation structures |
| Pure code implementation | No | The Skill does not change implementation logic |
| Fact completion without investigation | No | The specification rejects inference as a substitute for evidence |
| Legal, medical, or security acceptance | No | A writing rule cannot replace domain experts |
| External standard whose format must be preserved | Conditional | Keep the standard structure and identify its source |

Table 9.1. Included and excluded tasks

</div>

## 10. Maintenance

- Record a long-term preference only when the user explicitly requests long-term use

- Keep one-time task requirements in local scope instead of the general specification

- Add a new rule to one corresponding section and merge duplicate expressions

- Keep a single file when existing sections can hold the rule; do not create parallel specifications

- Use Git history to preserve rule changes; the repository currently has 2 specification commits [2]

## 11. Verification record

<div align="center">

| Check | Result | Evidence |
| --- | --- | --- |
| Skill frontmatter | Passed | Stable `name` and `description` are present |
| Specification sections | Passed | Goals, workflow, explanation, structure, technical rules, boundaries, and maintenance are present |
| File count | Passed | One `SKILL.md` existed before landing-page work |
| Git history | Passed | Two commits record initial creation and readability refinement |
| Executable tests | Not applicable | The repository contains no program or test script |
| Privacy review | Passed | The specification requires placeholders and the README contains no deployment detail or user identifier |
| Bilingual structure | Passed | Chinese primary and English backup files correspond |

Table 11.1. Checks completed while building this landing page

</div>

## 12. Known gaps

- The repository has no license file. External users should avoid assuming permission to copy, modify, or distribute the content before explicit authorization

- `SKILL.md` has no explicit version field, so users can only identify changes through Git history

- There is no continuous integration check for frontmatter, heading structure, Chinese punctuation, or example privacy

- The repository contains no example document or failure case, so readers must infer the effect from the rules

## 13. References

[1] AIALRA, “AIALRA documentation collaboration specification,” [`SKILL.md`](SKILL.md), Jul. 21, 2026

[2] AIALRA, “Documentation style repository history,” Git commits `4ee2ba79adf4` and `d5f976f98aeb`, Jul. 21, 2026
