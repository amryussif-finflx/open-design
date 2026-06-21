# FinFlx OD v10.1 Lab - Project Context

## Purpose

This project tests whether Open Design v10.1 plus Codex can replace the current OD v8 plus Claude Code design loop for Employer Intake work.

The lab must prove two things before migration:

1. Reliability is at least as strong as the current patched OD v8 setup.
2. Design output improves because OD is used as a design workspace, not just as an HTML preview and comment shell.

## Surface

Test surface: Employer Intake.

Lab OD project name: `FF-VAS-Employer-Intake-v10-Lab`.

Do not use this lab for Scheme Admin, Employee App, or APEX Admin until Employer Intake passes the migration gates.

## Source Authority

The authoritative source files are copied into `source/` in this resource pack. The originals remain in `VAS-WL-Launchpad` and must not be edited by this lab unless the founder explicitly approves canonical updates.

Source files:

| File | Use |
|---|---|
| `source/DESIGN-CONTEXT.md` | Global FinFlx VAS WL design context, standing constraints, tokens, footer, RTL, white-label rules, and decisions. |
| `source/DESIGN-CONTEXT - FF-VAS-Employer.md` | Employer-specific OD context. |
| `source/WEB-DESIGN-SYSTEM - Shared Web Foundation.md` | Shared web portal design discipline. |
| `source/ADMIN-DESIGN-SYSTEM - Scheme Admin Portal.md` | Dense operational cockpit principles that inform review quality, without importing admin-only patterns into Employer Intake. |
| `source/SKILL - Design Director.md` | Direction, prompt discipline, quality bar, and agent handoff behavior. |
| `source/SKILL - Design Reviewer.md` | Review, evidence, advisory observation, and decision validation behavior. |
| `source/SKILL - Product IA Designer.md` | Journey-first screen inventory, connective screens, and gap-back discipline. |
| `source/Design Workstation - Agent Architecture v1.md` | Legacy CC-OD operating model used as the baseline to beat. |

## Codex Role

Codex is the lab operator and replaces Claude Code in this experiment.

Codex owns:

- Resource-pack preparation.
- Direction generation prompt discipline.
- Design critique synthesis.
- Evidence capture and scoring.
- Migration pass/fail recommendation.

OD owns:

- Generation.
- OD skills and design systems.
- Project state.
- Preview and artifact history.
- Comment queue and iteration surface.

## Migration Rule

No part of the current OD v8 `release-stable` setup is replaced unless the lab passes isolation, reliability, and design-value gates.

