# Tasks

## 1. Go and CLI foundation

- [ ] 1.1 Create the Go module and executable skeleton; verify `go build ./...` succeeds.
- [ ] 1.2 Add command-line tests for `pipelineops analyze <file>` and verify tests fail for missing command/path, extra arguments, and unsupported commands before implementing argument handling.
- [ ] 1.3 Implement exact CLI argument validation, usage diagnostics on stderr, and non-zero failure exits; verify all command-line tests pass and errors do not appear on stdout.

## 2. Input validation (TDD)

- [ ] 2.1 Add decoder/validation tests for integer pipeline IDs; non-empty and invalid-type pipeline/job strings; integer, fractional, and zero durations; negative, missing, null, and wrong-type durations; missing/null fields; empty, missing, null, and wrong-type jobs; malformed JSON; and missing files. Verify new tests fail for the expected unimplemented behavior before writing validation logic.
- [ ] 2.2 Implement JSON decoding and required-field validation, preserving the distinction between absent/null duration and explicit zero; reject incorrect types and empty required strings with errors that identify the file path and field or job location. Verify the input test suite passes with `go test ./...`.
- [ ] 2.3 Document the JSON schema and sample input in the README, including numeric seconds and valid empty jobs; verify the sample is accepted by the decoder tests.

## 3. Summary calculation (TDD)

- [ ] 3.1 Add summary tests for total/success/failed counts, exact status matching, integer and fractional sums, slowest job, first-in-order ties, zero durations, and empty jobs. Verify the new tests fail for the expected unimplemented behavior before writing summary logic.
- [ ] 3.2 Implement the one-pass summary calculation and deterministic slowest-job selection; verify the summary test suite passes with `go test ./...`.
- [ ] 3.3 Add report tests asserting the output includes the input pipeline ID and status and labels the duration as a sum; verify the new tests fail before report rendering is implemented.
- [ ] 3.4 Render pipeline ID/status, job counts, slowest job, and clearly labeled summed job duration; verify report tests pass and a sample invocation does not call the sum pipeline elapsed time.

## 4. Integration and documentation

- [ ] 4.1 Complete README command usage and validation-error guidance; verify the documented invocation and sample input match the CLI contract.
- [ ] 4.2 Run `go test ./...` and `go vet ./...`; verify successful sample analysis includes pipeline ID/status and non-zero stderr-only failures for invalid command and input cases.
