# Proposal

## Why

Platform engineers need a quick, local way to inspect CI/CD execution data and spot failed jobs or unusually slow work. This MVP establishes PipelineOps as a Go CLI that produces useful summaries from a JSON file without requiring provider integrations or hosted services (Linear ROB-61).

## What Changes

- Add a CLI workflow that reads one pipeline execution from a local JSON file.
- Validate the input and summarize job count, successful and failed job counts, total summed job duration, and the slowest job.
- Return actionable errors for missing files, malformed JSON, missing or null required fields, invalid or negative durations, and invalid command arguments.
- Handle a pipeline with no jobs without failing.
- Document the input format and the distinction between summed job durations and actual pipeline elapsed time.
- Out of scope: GitLab or GitHub API integrations, parallel execution or critical path analysis, Kubernetes/containerization, observability integrations, and LLM-based diagnostics.

## Capabilities

### New Capabilities

- `local-pipeline-analysis`: Analyze one pipeline execution supplied as a local JSON file and report a deterministic job summary.

### Modified Capabilities

None.

## Impact

The change adds the initial Go CLI, input model, file decoding and validation, summary calculation, tests, and user documentation. It should use the Go standard library and introduce no external runtime dependencies. No existing code or capability specs are present in the repository.
