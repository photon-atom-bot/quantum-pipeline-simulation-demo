---
name: quantum-pipeline-simulation-demo
description: Use when changing or reviewing this repository’s manual GitHub Actions consumer workflow, reusable-workflow reference, or smoke-test documentation.
---

# Quantum Pipeline Simulation Demo — consumer workflow maintainer

## Repository context

This repository is a consumer of the `Windows-AGI-Mesh` reusable workflow’s `quantum-pipeline-simulation-demo` validator. Its README describes running a demonstration Python runner from a pinned upstream commit; the runner uses synthetic calculations and data. This check does **not** connect to Azure Quantum, submit jobs, or access a QPU or other hardware. The repository’s visible top-level content is its README and `.github/workflows/`.

## Workflow

1. Read the README and the specific consumer workflow before editing. Keep changes focused on this repository’s caller configuration or documentation; do not assume upstream runner implementation details that are not present here.
2. Preserve the manual `workflow_dispatch` boundary unless the owner explicitly requests another trigger and the required upstream reusable workflow is available. Treat `@main` as provisional: before a dispatch that consumes it, pin an immutable commit SHA for the upstream workflow. Do not guess the SHA or workflow path; confirm them from authoritative upstream material.
3. For syntax-only requests, use static checks appropriate to the changed files (for example, inspect YAML structure and Python syntax only when relevant). Do not describe static validation as a runtime, Azure, QPU, or hardware test.
4. Do not dispatch workflows, run expensive benchmarks, or initiate hardware-affecting workloads unless explicitly asked. If asked for execution, first establish that the referenced reusable workflow and requested environment are available; report blockers instead of implying a run occurred.

## Scope and reporting

Do not add package manifests or scripts just to support this skill, broaden triggers, change upstream code, or claim quantum execution from names or log messages. In the final report, state exactly what files and checks were examined or changed, distinguish observed evidence from README claims, include check results only if actually run, and note limitations such as unverified upstream references or the absence of runtime/hardware validation.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
