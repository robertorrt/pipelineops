# Spec Delta

## Purpose

Analyze a single pipeline execution represented by a local JSON file so platform engineers can identify failed jobs and job-duration bottlenecks without connecting to a CI provider.

## ADDED Requirements

### Requirement: Read a pipeline execution from a local JSON file
The CLI SHALL accept a local JSON document with `pipeline_id` as a JSON integer, `status` as a non-empty JSON string, and `jobs` as an array. Each job SHALL have `name` and `status` as non-empty JSON strings and `duration_seconds` as a non-negative JSON number measured in seconds.

#### Scenario: Read a valid pipeline document
- **WHEN** the user runs the analyzer with a path to a valid JSON document
- **THEN** the analyzer processes the pipeline ID, pipeline status, and every job with its name, numeric duration in seconds, and status

#### Scenario: Accept integer and fractional durations, including zero
- **WHEN** a job duration is a non-negative integer or fractional JSON number, including `0`
- **THEN** the analyzer accepts the duration as seconds and preserves its numeric value in calculations

#### Scenario: Reject missing or null required fields
- **WHEN** a required pipeline or job field is absent or `null`
- **THEN** the CLI exits unsuccessfully with an actionable error identifying the missing or null field and its pipeline or job location

#### Scenario: Reject incorrect field types
- **WHEN** `pipeline_id` is not a JSON integer, a required string field is not a JSON string, `jobs` is not an array, or a duration is not a JSON number
- **THEN** the CLI exits unsuccessfully with an actionable error identifying the field location, expected type, and received type

#### Scenario: Reject empty required strings
- **WHEN** pipeline `status`, a job `name`, or a job `status` is an empty string
- **THEN** the CLI exits unsuccessfully with an actionable error identifying the field location and stating that a non-empty string is required

#### Scenario: Accept an empty jobs array
- **WHEN** the document contains `"jobs": []`
- **THEN** the pipeline is accepted and reported as having no jobs

#### Scenario: Reject a missing or null jobs collection
- **WHEN** the document omits `jobs` or sets `jobs` to `null`
- **THEN** the CLI exits unsuccessfully with an actionable error identifying `jobs` as required to be an array

### Requirement: Accept only the documented CLI command syntax
The CLI SHALL support `pipelineops analyze <file>` with exactly one file argument and SHALL reject missing arguments, extra arguments, and unsupported commands.

#### Scenario: Invoke the supported command
- **WHEN** the user runs `pipelineops analyze <file>` with exactly one file path
- **THEN** the CLI analyzes that file

#### Scenario: Reject an invalid command invocation
- **WHEN** the user omits the command or file path, supplies extra arguments, or uses an unsupported command
- **THEN** the CLI writes a usage error to standard error, returns a non-zero exit code, and shows the supported syntax

### Requirement: Summarize job counts and summed duration
For a valid pipeline, the CLI SHALL report the total number of jobs, the number with status `success`, the number with status `failed`, and the sum of all individual job durations in seconds.

#### Scenario: Summarize jobs with recognized statuses
- **WHEN** a pipeline contains jobs with `success` and `failed` statuses
- **THEN** the report includes total, successful, and failed counts and the sum of all job durations

#### Scenario: Other job statuses are present
- **WHEN** a job has a status other than the exact strings `success` or `failed`
- **THEN** the job contributes to the total count and duration sum but not to either the successful or failed count

#### Scenario: Sum zero and fractional durations
- **WHEN** valid jobs have zero and fractional durations
- **THEN** the summed job duration is the arithmetic sum of those numeric seconds, including zero-valued contributions

#### Scenario: No jobs are present
- **WHEN** the jobs collection is an empty array
- **THEN** the report shows zero total, successful, and failed jobs and a summed duration of zero seconds

### Requirement: Include pipeline identity and status in the report
The CLI SHALL include the input pipeline ID and pipeline status in every successful analysis report.

#### Scenario: Report pipeline identity and status
- **WHEN** the analyzer successfully processes a valid pipeline document
- **THEN** the report includes the pipeline ID as an integer and the pipeline status as supplied

### Requirement: Identify the slowest job
For a non-empty jobs collection, the CLI SHALL report the job with the greatest individual duration; when multiple jobs share the greatest duration, it SHALL report the first such job in input order.

#### Scenario: One job is slower than the others
- **WHEN** a valid pipeline contains jobs with different durations
- **THEN** the report identifies the job with the greatest duration and its duration in seconds

#### Scenario: Slowest duration is tied
- **WHEN** multiple jobs share the greatest duration
- **THEN** the report identifies the first tied job in input order

#### Scenario: No jobs exist
- **WHEN** the jobs collection is an empty array
- **THEN** the report indicates that there is no slowest job

### Requirement: Reject unreadable or invalid pipeline input with specific errors
The CLI SHALL return a non-zero exit code and write actionable errors to standard error for unreadable files, malformed JSON, missing or null required fields, and negative or invalid durations.

#### Scenario: Input file is unreadable or missing
- **WHEN** the supplied path does not identify a readable file
- **THEN** the CLI writes an error to standard error that identifies the path and underlying cause

#### Scenario: JSON is malformed or has an invalid field type
- **WHEN** the input cannot be decoded as the documented pipeline structure or a required field has the wrong JSON type
- **THEN** the CLI writes an error to standard error that identifies the input path, field location, expected type, and actual problem when available

#### Scenario: Required string is empty
- **WHEN** pipeline `status`, a job `name`, or a job `status` is empty
- **THEN** the CLI writes an error to standard error identifying the field location and requiring a non-empty string

#### Scenario: Duration is negative
- **WHEN** any job has a duration less than zero seconds
- **THEN** the CLI writes an error to standard error that identifies the job and states that duration must be non-negative

#### Scenario: Duration is missing or null
- **WHEN** a job omits `duration_seconds` or sets it to `null`
- **THEN** the CLI writes an error to standard error that identifies the job and states that `duration_seconds` must be a numeric value

### Requirement: Distinguish summed job duration from pipeline elapsed time
The CLI SHALL label the duration sum as a sum of individual job durations and SHALL NOT present it as actual pipeline elapsed time.

#### Scenario: Report duration total
- **WHEN** the CLI presents the sum of job durations
- **THEN** the report labels it as summed job duration and does not claim that it is pipeline elapsed time
