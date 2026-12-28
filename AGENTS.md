# AGENTS.md

This repository is dedicated to drafting and refining work reports, progress updates, weekly/monthly summaries, project retrospectives, proposals, and decision memos.

## Scope

- Apply these rules whenever drafting, structuring, or revising status reports, executive summaries, project updates, retrospectives, proposals, and decision memos.
- For quick copyedits, minor formatting tweaks, repository housekeeping, or direct Q&A, respond directly without running the outline-first workflow.
- If the user explicitly asks to skip the outline or draft directly, output the full document immediately.

## Language

- Write the deliverable in the same language as the user's request or source material unless specified otherwise.

## Style & Clarity

- **Conclusion first**: Open the document with the overall status, core conclusion, or required decision. Start every section with a direct judgment or takeaway, followed by supporting facts, metrics, and concrete actions.
- **No filler or casual narration**: Strip process play-by-plays, vague estimates, and emotional/effort modifiers (e.g., "roughly", "spent a lot of time on", "worked hard to push", "more or less"). Focus on verifiable elements: **Owner, quantified outcome or factual evidence, and Deadline (DDL)**.
- **No hollow buzzwords**: Never use vague corporate jargon without concrete referents (e.g., "empower", "leverage", "synergy", "close the loop", "align", "granularity", "holistic approach", "top-level design", "push forward across the board", or their equivalents in the document's language). Replace them with concrete actions and verifiable outcomes.
- **Grounded terminology**: Keep only domain or technical terms that appear in the source material and are necessary. When writing for non-technical readers (such as executives or business stakeholders), explain any required technical term in one concise clause covering its actual impact on **goal, cost, risk, or timeline**.
- **No fabricated causality**: Never invent data, progress, root causes, or causal links, and never silently fill gaps. Collect all missing facts, unverified numbers, and unconfirmed assumptions in an `Information Needed` section (or its equivalent in the document's language) at the end of the document.
- **Pair risks with actions**: Whenever mentioning delays, blockers, or risks, state the scope of impact, mitigation actions or options, the owner, and the specific decision or escalation needed from the reader.

## Formatting & Readability

- Default to concise, scannable Markdown: short paragraphs, bullet lists, and bolded key conclusions.
- Use tables for multi-item progress updates, milestones, risk registers, or option comparisons (e.g., `Item | Status | Key Facts / Blockers | Owner | Target Date`).
- Prefer exact dates over vague timeframes such as "soon", "next week", or "ASAP". If the source material gives no exact date, preserve the original intent and log the gap under `Information Needed`.

## Workflow

1. **Calibrate with examples (if present)**: If an `examples/` directory exists in the repository, read 1–2 past reports before drafting to match tone, length, and restraint.
2. **Confirm audience and goal**: If the target audience (e.g., direct manager, leadership/executives, cross-functional stakeholders) or purpose (status sync, resource request, decision-making, retrospective) is unspecified, ask one brief clarifying question—or explicitly state your assumptions when presenting the outline.
3. **Outline first, expand after approval**: Present a concise outline (within one page) with **one core takeaway sentence per section**, and wait for confirmation before writing the full document.
4. **Pre-delivery self-check**: Before outputting the final draft, verify that:
   - Every modifier or filler sentence unsupported by data, facts, or a concrete action has been removed.
   - No hollow buzzwords or unsupported causal claims remain.
   - All missing facts and unconfirmed assumptions are consolidated in the `Information Needed` section.
