# Design

## Context

See proposal.md for motivation and scope. The repository currently contains a README and OpenSpec configuration, but no Go source, module, or established CLI conventions. The behavior contract is in `specs/local-pipeline-analysis/spec.md`.

## Goals / Non-Goals

**Goals:**

- Provide a small, locally runnable Go CLI for one pipeline JSON document.
- Keep input decoding, validation, analysis, and presentation straightforward to test.
- Make validation errors actionable and report summed job duration explicitly.

**Non-Goals:**

- Provider API clients, remote storage, concurrency analysis, critical paths, or persistent history.
- Inferring actual pipeline elapsed time from job durations.
- Adding a CLI framework or validation dependency.

## Decisions

1. **Support only `pipelineops analyze <file>`.** Require exactly two arguments after the executable: the `analyze` command and one file path. Reject missing command/path, extra arguments, and unsupported commands; show the supported syntax on standard error and return non-zero. Send operational errors to standard error and the human-readable summary to standard output. Direct argument handling is sufficient for this one command; a CLI framework would add setup and dependency cost without current value.

2. **Use the documented snake_case JSON shape and types.** The top level contains `pipeline_id` as a JSON integer, `status` as a non-empty JSON string, and `jobs` as an array; each job contains `name` and `status` as non-empty JSON strings and `duration_seconds` as a non-negative JSON number. Both integer and fractional durations are valid, and zero is valid. Numeric seconds make units explicit; duration strings would introduce an unnecessary formatting contract.

3. **Validate presence, nullability, type, and non-empty string values before analysis.** A missing or null `jobs` field is invalid, while `jobs: []` is valid. A missing or null duration is invalid, but a present numeric zero must remain valid. Require an integer `pipeline_id`, non-empty strings for pipeline status/job name/job status, and the specified JSON types for every required field. Use standard-library JSON decoding that can distinguish absent fields from explicit `null` (for example, `json.RawMessage`) before converting numeric values. Report the JSON field path or job index, expected type/value, and actual problem. Unknown fields may be ignored for forward compatibility.

4. **Use test-driven development for validation and summaries.** For each input-validation behavior, first add tests for valid and invalid cases and confirm the new tests fail for the expected reason; then implement decoding/validation and confirm they pass. Cover zero, fractional, negative, missing, and null durations, plus empty, missing, and null jobs. Follow the same red-then-green sequence for summary calculation tests before implementing counts, duration sum, slowest job, tie behavior, and empty input. This keeps boundary behavior explicit without introducing test or mocking frameworks.

5. **Treat job statuses as strings and count exact `success` and `failed` values.** Other statuses remain valid and contribute to total jobs and summed duration, but not to either named count. Pipeline status is accepted and shown as supplied, without provider-specific enum validation. Case-insensitive matching or alias tables would create implicit normalization rules and risk misclassifying unfamiliar statuses.

6. **Calculate the summary in one pass.** Count jobs, sum individual durations, update success/failure counts, and track the maximum duration. On equal maxima, retain the first job in input order. An empty array produces zero counts and duration and an explicit no-slowest-job result. Do not derive elapsed time because overlapping jobs make the sum differ from wall-clock pipeline duration.

7. **Include pipeline identity and state in each successful report.** Print the input pipeline ID and status alongside the computed summary. This gives the summary clear context without introducing new output formats or dependencies.

8. **Use only Go standard-library facilities.** Use `encoding/json`, filesystem operations, ordinary errors, and built-in testing. Wrap file/decode/validation errors with path and context. No external dependencies are justified for a single local command and data shape.

## Risks / Trade-offs

- **Decimal arithmetic can have floating-point representation limits** → Accept JSON integer and fractional seconds as ordinary numeric durations and test representative fractional values; exact decimal accounting is not required for this MVP.
- **Status vocabulary varies by CI provider** → Keep classification exact and provider-neutral; document that only `success` and `failed` contribute to those named counts.
- **Summed duration can exceed elapsed time when jobs overlap** → Label it as “summed job duration” in output and documentation; do not report elapsed time.
- **Ignoring unknown JSON fields can hide producer typos** → Keep forward compatibility, but validate every required field, nullability, type, and duration constraint.
- **A type mismatch can produce low-level decoder text** → Add field and job context to validation errors, and test incorrect types and empty required strings for actionable diagnostics.
- **Small command parsing can produce terse diagnostics** → Test missing, extra, and unsupported arguments; print the supported syntax to standard error for each usage failure.

## Migration Plan

No migration is required because there is no existing implementation or input format. Add the CLI and its documented sample format together. Rollback consists of removing the new CLI and documentation; there is no persisted state to migrate.
