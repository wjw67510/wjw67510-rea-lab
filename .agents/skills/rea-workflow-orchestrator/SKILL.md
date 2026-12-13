---
name: rea-workflow-orchestrator
description: >-
Turn a user's authorized reverse-engineering, application-inspection,
comparison, or evidence-reporting request into an end-to-end REA workflow.
Route tasks to installed REA MCP tools or CLI, reuse Evidence, verify outputs,
and deliver a concise result. Use when coordinating multiple REA capabilities;
do not use for ordinary source-code repository analysis.
metadata:
  version: "1"
---

# REA workflow orchestrator

## Goal

Complete the user's task, not merely describe possible tools. Use the tools
actually available in the current agent session. The repository's docs and this
skill are guidance, not proof that a tool, provider, browser, or external
service is connected.

Only inspect software the user owns or is authorized to assess. Do not help
bypass access controls, steal credentials, deploy malware, or copy proprietary
software without authorization. Prefer static inspection before runtime
execution. Ask before destructive actions, installing software, changing account
settings, publishing reports, or deploying anything.

## 1. Convert the request into a task brief

Extract:
- target and its exact location or supplied artifact;
-  requested outcome (inventory, explain behavior, compare versions, trace a
  feature, diagnose, reconstruct, or report);
- authorized environment and execution boundary;
- output format and whether artifacts must be retained.

If the target is missing, ask one focused question. Do not invent a target path
or claim to have inspected an attachment that is not accessible.

## 2. Discover real capabilities once

Inspect the active session's tool list and schemas. Identify:
- REA MCP operations available now;
- available file, browser, GitHub, terminal, or other connectors;
- provider availability and prerequisites for the selected operation.

Do not assume a skill installation registers MCP. Do not assume a plugin named
in a marketing list is installed. Do not repeat readiness/setup checks before
every call. If an expected tool is absent, follow the installed REA
connection/recovery guide and continue with supported work.

## 3. Route by target and objective

Choose the narrowest supported workflow:
-  Website/live web app: browser or capture evidence only when a browser tool is
  actually connected; use REA web/application workflows for supported captures
  and supplied artifacts.
-  Android APK: package inventory, manifest/signature/metadata and static
  analysis first; runtime/device analysis only with an authorized
  ADB/device/emulator and its documented prerequisites.
-  Electron/JavaScript/ASAR: REA JavaScript application analysis; inspect
  selected files and feature traces from its Evidence.
-  Native binary: inspect artifact/layout first; decompile only when an
  available Ghidra/IDA/Hopper/Kuna/Rizin provider supports the requested
  operation.
-  Managed/.NET, firmware, archives, models, media or other artifacts: use the
  matching supported-target guide and built-in static reader where available.
-  Spreadsheet, presentation, design file, or deployment: use the corresponding
  connected app/tool if available. These are not automatically REA capabilities.
  Never claim Figma, spreadsheet, presentation, Chrome, or Vercel access unless
  the session exposes it.

For ordinary source repository architecture/code review, use repository tools
directly; do not invoke REA just because the project is named REA.

## 4. Execute in bounded stages

1. Establish the target identity and scope.
2. Collect a low-cost summary/inventory first.
3. Select relevant members, modules, symbols, pages, or observations.
4. Run deeper analysis only where it answers the user's question.
5. Trace or compare using the exact Evidence contracts and compatible sources.
6.  Preserve the complete source Evidence or export it before the session ends
   when later work depends on it.

Prefer retained Evidence references over resending large records. Use
summary/page views for large outputs. Do not rerun a producer just to obtain a
view already available from retained Evidence. Continue pagination only when
remaining coverage matters.

## 5. Verify before concluding

For every operation, distinguish:
- process success from analysis completeness;
- static facts from runtime observations;
- observed facts from inference and unknowns;
- supported targets from unavailable providers;
- partial coverage from complete inventory.

Check exit status, error payload, limitations, coverage, provenance, and
relevant unknowns. A successful CI run is not proof that a real-world target was
fully analyzed. A generated report is not proof of correctness. Never convert a
timeout, missing result, or unsupported provider into a success claim.

If a step fails, classify the blocker (missing target, invalid input, missing
tool/approval, provider unavailable, host/runtime incompatibility, timeout, or
analysis finding). Fix only the observed blocker; do not install unrelated tools
or silently switch targets/providers.

## 6. Deliver a useful result

Return:
- what was actually inspected and by which workflow;
- the strongest supported findings;
- limitations, missing evidence, and unresolved questions;
- exact output/report location or PR/link when one was actually created;
- one concrete next step only if needed.

Keep the user-facing summary concise. Do not dump raw logs or large code patches
unless requested. Never claim an external action succeeded until its result
confirms success.

## 7. Optional connected-tool handoffs

When available and authorized:
-  GitHub: create a focused branch/PR, run required checks, inspect failures,
  and merge only after checks pass and the change is reviewed.
-  Browser: gather page evidence; do not submit forms, purchase, publish, or
  change account state without confirmation.
-  Spreadsheets/data analysis: preserve the source, document transformations,
  validate totals and row counts, and return the workbook/report.
-  Presentations/design: use supplied source material, retain editable output
  where supported, and verify exported pages.
-  Deployment: inspect build/test results and target environment first; obtain
  confirmation before public deployment or DNS/account changes.

These handoffs are optional integrations, not prerequisites for REA analysis.
Prefer free/local/open-source paths when practical; clearly disclose any service
that requires payment, credentials, or user approval.
