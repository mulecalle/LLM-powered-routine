# Workout Routine Generation Guide

This repository contains monthly gym routines written as Markdown. When creating or revising a month, use the existing month files as the format and source of truth for continuity.

## Instruction precedence

Apply guidance in this order:

1. The user's current request.
2. Existing repository conventions and the current month files.
3. The defaults in this guide.

Do not let a default in this file override a newer user preference.

## Codex and other harnesses

This file is intentionally named `AGENTS.md`. Codex CLI automatically discovers repository-level files with this name; other LLM harnesses can use it as a normal Markdown instruction file but may require explicit configuration. Keep this guide concise and update it when durable preferences change.

## User profile and durable defaults

- The user runs approximately once per week, usually around 30 km.
- The user participates in multiple street races and recently completed a marathon; they reported being fully recovered.
- The main lower-body goal is strong, durable legs for long-distance running.
- Prioritize complementary exercises, controlled progression, and recovery. Avoid prescribing training through pain or injury.

These are defaults, not permanent medical or scheduling facts. Recheck current running volume, race or marathon recovery, session timing, injuries, and equipment availability when they could change the routine. When applicable, keep the leg session at least 48 hours from the long run.

## Monthly structure

The standard split is three days:

1. Chest + biceps
2. Legs + shoulders
3. Back + triceps

Use the following volume rule unless the user explicitly changes it:

- Primary muscle group: four exercises with 4/4/4/3 sets.
- Secondary muscle group: three exercises with 4/4/3 sets.
- Core and stretching are separate finishers and do not count toward either group.

Each exercise must have a Markdown table whose number of repetition columns matches its set count. Use four working sets by default when the rule calls for four; use three when it calls for three.

## Exercise-selection principles

- Review the recent two or three months before proposing a new month. Identify repeated movements, recent progression, and useful exercise rotations.
- Prefer complementary movement patterns over several exercises that train the same angle or function.
- For legs, cover a hip hinge, a squat or leg-press pattern, and calf work; include unilateral work when it fits the recovery budget. For this runner, posterior chain, quads, calves, trunk stability, and single-leg control matter more than bodybuilding novelty.
- For shoulders, combine pressing with lateral and rear-delt/scapular work.
- For back, combine horizontal pulling, vertical pulling, and a controlled accessory; avoid unnecessary lower-back fatigue when it competes with running.
- For triceps and biceps, combine exercises that differ by joint position, grip, or loading profile.
- Avoid repeating the previous month's complete exercise menu unless the user requests stable progression. When rotating, retain movements that the user values and replace the least complementary or least available movement first.
- Do not claim that an exercise “maximizes gains.” Explain the stimulus and tradeoff, then use progressive overload, clean technique, and appropriate recovery as the progression model.
- Do not invent weights, equipment access, injury status, or medical certainty. Ask when an assumption would materially change the plan.

## Workflow for a new month

1. Confirm the target year/month and inspect only the relevant recent month files, especially the same training day.
2. Summarize what is being retained, progressed, and rotated before editing when the request is exploratory.
3. Resolve only high-impact preferences: training emphasis, injuries or limitations, equipment availability, and session timing relative to the long run.
4. Create or update `month/YY/mon/d1.md`, `d2.md`, and `d3.md` using the existing Markdown style.
5. For a new month, update `.vitepress/config.mts` with its sidebar entries and `index.md` with its navigation link. Keep the links aligned with the created files.
6. Preserve the user's existing changes. Do not rewrite unrelated months or unrelated configuration.
7. Validate exercise counts by muscle group, sequential section numbering, set-table widths, finishers, the volume rule, and all new navigation links.
8. Report the files changed and any assumptions or unverified equipment constraints.

`TODOs.md` is an optional idea list only. It is not an authoritative workout specification and must not override the current request or the existing month format.

## File format

Use this shape for each day:

```md
# Month - MUSCLE GROUPS

## 1 - Exercise name
| Series       | 1  | 2  | 3  | 4  |
|--------------|----|----|----|----|
| Repeticiones | 10 | 8  | 6  | 4  |

...

## 8 - Core exercise
...
## 9 - Estirar
GL HF
```

Use three-set tables for three-set exercises and four-set tables for four-set exercises. Keep section numbering sequential, and keep language consistent with nearby files, including Spanish headings where that is already the local convention.

## Reusable request template

For the next month, a concise user request can be:

> Create the routine for `<month> <year>`. Review the relevant previous two or three months first. Keep the three-day split and the 4/4/4/3 primary plus 4/4/3 secondary set rule. My current goals, available equipment, running schedule, injuries or limitations, and exercises I want to keep or avoid are: `<details>`. Explain the proposed rotations, update the target month's three Markdown files, update `.vitepress/config.mts` and `index.md` with the new month, then validate all tables and links.
