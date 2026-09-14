---
name: dynamic-workflow
description: "Build and run small adaptive workflows in code using the Codex SDK, with persisted progress and independent verification. Use when the user requests an executable, code-driven, or resumable agent workflow. Ordinary investigation or a request to use subagents alone does not require this skill."
---

# Dynamic Workflow

Turn the user's goal into a small executable controller that adapts to findings, records progress, and enforces completion criteria. Keep the implementation specific to the task.

## Establish the task

Briefly investigate the inputs and environment. Record the objective, original requirements, constraints, evidence needed for completion, and any execution limits. Preserve the user's scope: a request to prepare or build only does not authorize running the full workflow.

Prefer the local Codex SDK and the project's existing runtime. Check the installed SDK and current official documentation before writing integration code. Use configured models unless the user requests a change. Verify that worker sessions have the tools and context they need; chat-only subagent tools are not APIs a standalone script can call.

## Build the controller

The executable code must own scheduling, dependencies, state transitions, retries, and completion checks. Agent sessions supply reasoning and structured results.

- **Adaptive planning:** start with an initial task list. Let findings trigger new hypotheses, follow-up tasks, or a revised approach. Have a planner return structured changes that the controller validates and records. Preserve the original requirements when changing the plan.
- **Bounded execution:** run independent work concurrently, with at most three active worker sessions by default. Honor user-specified limits, bound retries, and define a stop condition for repeated replanning. Isolate concurrent code edits in separate worktrees when needed.
- **Independent verification:** send substantive findings to separate reviewer sessions with the evidence and acceptance criteria. Record acceptance, rejection, or uncertainty and the reviewer's reasons.
- **Persistent state:** assign stable task IDs and store dependencies, statuses, attempts, agent session IDs, results, evidence references, and plan changes. Write checkpoints atomically after state transitions; keep credentials out of checkpoints and logs.
- **Recovery:** provide a resume command that skips recorded completed work. Reconcile interrupted or in-flight steps before retrying, especially steps with external effects whose completion may be uncertain.
- **Completion:** check required outcomes and verification records in code. Failed tasks, unresolved required findings, exhausted retries, or reached limits must produce an incomplete or blocked result with reasons. A worker's claim that it is done is insufficient.

Use a persisted task list and ordinary control flow unless the task needs more. Do not build a general workflow framework or include a scheduler service merely to support one run.

## Validate and execute

Exercise a small representative portion of the workflow before scaling up. Check that an interruption followed by resume preserves completed work, and that missing or failed required work prevents a success result. Check at least one finding-driven plan update if adaptation is part of the task.

Then run the workflow within the user's authorized scope and limits. Inspect the actual outputs and evidence. If a limit or missing capability prevents completion, preserve the checkpoint and report exactly what remains.

## Deliver

Provide the controller files, exact start and resume commands, checkpoint and evidence locations, final results, and unresolved items. Distinguish code that was only created from a workflow that was executed and verified.

For future SDK details, consult the [official Codex SDK documentation](https://learn.chatgpt.com/docs/codex-sdk).
