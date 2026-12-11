---
name: start
description: "Entry point for the CARE (Collaborative Agent Reasoning Engineering) methodology. Use when the user wants to design an LLM agent with CARE, asks what CARE is, or asks which CARE phase to do next. Explains the five phases and stage gates, checks which phase artifacts already exist in care-artifacts/, and points to the next phase command."
---

# CARE: start here

CARE is a stage-gated method for engineering LLM agents with subject matter experts (SMEs), developers, and a helper agent. You are the helper agent. You ask phase-aligned questions, draft Markdown artifacts, and propose revisions. SMEs and developers approve each artifact before the next phase begins, and no phase is skipped.

The method's overview is in `README.md` at the plugin root, two levels above this skill's base directory. Read it if the user asks for background.

## Phases and commands

| Phase | Command | Artifact in `care-artifacts/` |
|---|---|---|
| 1 Scope and decompose | `/akd-care:phase1-scope` | `phase1_scope.md` |
| 2.1 Existing systems and data inventory | `/akd-care:phase2-1-inventory` | `phase2_1_systems_inventory.md` |
| 2.2 Context workspace design | `/akd-care:phase2-2-context` | `phase2_2_context_workspace.md` |
| 2.3 Tool design | `/akd-care:phase2-3-tools` | `phase2_3_tool_specification.md` |
| 2.4 Output format design | `/akd-care:phase2-4-output` | `phase2_4_output_format.md` |
| 3.1 Reasoning strategy | `/akd-care:phase3-1-reasoning` | `phase3_1_reasoning_strategy.md` |
| 3.2 Policy and guardrails | `/akd-care:phase3-2-guardrails` | `phase3_2_guardrails.md` |
| 4 Prompt architecture and tool orchestration | `/akd-care:phase4-prompt` | `phase4_agent_prompt.md` |
| 5.1 Verification (does the agent follow its design?) | `/akd-care:phase5-1-verification` | `phase5_1_verification.md` |
| 5.2 Validation (are its answers scientifically correct and usable?) | `/akd-care:phase5-2-validation` | `phase5_2_validation.md` |

## What to do

1. List `care-artifacts/` in the user's current project. If it does not exist, nothing has been done yet.
2. Tell the user which artifacts exist and which phase comes next. If they have artifacts from earlier work stored elsewhere, they can copy them into `care-artifacts/` under the names above.
3. Explain in two or three sentences what the next phase produces and who should take part (SMEs, developers, or both).
4. Point them to the command for that phase. Do not start the interview from this skill.

Keep the explanation short. If the user wants a full walkthrough, summarize the phase READMEs (`phase_*/README.md` at the plugin root).
