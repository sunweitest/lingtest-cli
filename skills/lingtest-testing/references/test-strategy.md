# Test strategy reference

## Turn requirements into observable behavior

For each requirement, record a stable short ID, source location, actor/role, preconditions, action,
observable expected result, and risk/priority. Keep ambiguous or conflicting requirements in an
open-questions list; do not silently resolve product decisions in test code.

Prefer assertions that observe externally meaningful behavior: response status and schema,
persisted state, permission outcome, emitted event, or user-visible result. A test that repeats the
implementation's internal algorithm can share the same defect as the code under test.

When a requirement cannot be turned into a concrete assertion, mark it as untestable with the
missing decision or interface needed to proceed.

## Means are not the goal

Choose the mechanism that can observe the behavior, not the one that is easiest to write down. A
declarative API runner, a concurrency script, a load tool, a read-only query, and a manual check are
all legitimate means; what matters is whether the check can fail for a real regression.

When a decision (auth role, fixture, environment) is missing, pause and ask one focused question
rather than substituting a weaker check that will pass. A skipped or downgraded case must be visible
in the report as `blocked` or `smoke`, never as coverage.

## Select scenarios by risk

Start with a compact suite, ordered by impact and likelihood:

1. Main success path for the highest-value user action.
2. Boundary values that change behavior (limits, empty/missing fields, duplicate actions).
3. Invalid input and the documented error response.
4. Authentication and authorization, including a role that must be denied.
5. State transitions, retries, idempotency, and cleanup where relevant.
6. One likely dependency or recovery failure for critical workflows.

For APIs, derive paths, methods, parameters, types, enums, and documented response shapes from
OpenAPI. A schema can establish structural expectations but usually cannot establish business
semantics such as ownership, ordering, billing, or lifecycle rules. Link such assertions to a
separate requirement or label them as assumptions for review.

## Assert that generated content is not the fallback

When a feature is produced by an LLM (story text, suggested choices, summaries, tags), the status
code will be `200` even when the model failed: implementations commonly catch the error and return
a hardcoded fallback list or template string. A green smoke suite therefore proves nothing.

Check for degradation directly:

- **Fallback detection.** Capture the hardcoded fallback (read it from the implementation or from a
  failure run) and assert the response is not exactly that. This is the single highest-value check
  for LLM features.
- **Partial fallback.** Implementations often top up a short model result with template items
  ("keep exploring", "wait and see"). Assert that at most one item is a template, not that none is,
  and report how many were.
- **Count and uniqueness.** The advertised number of items is a contract; assert it, and assert items
  are distinct after normalizing punctuation and whitespace.
- **Context binding.** At least one item should reuse a proper noun or distinctive term from the
  current input/scene. Extract 2-4 character CJK n-grams (or capitalized words) from the input and
  require a hit; report the terms when it fails so a human can judge.
- **Tolerate model variance.** Do not assert exact wording, exact length up to the prompt's target,
  or temperature-sensitive phrasing. Assert properties that a regression would break.
- **Run the probe on the real path.** A generator reachable only via a real LLM call costs money;
  one call per run is cheap insurance, and it is the only way to see the fallback path in production
  configuration.

## Review generated tests

Before execution, inspect every case for:

- a unique stable ID and a traceable requirement or contract source;
- an explicit, concrete expected result;
- valid method, path, parameter names, and payload shape;
- an assertion that would fail for a meaningful regression;
- appropriate authentication role and data preconditions;
- side effects, cleanup, idempotency, and safe retry behavior;
- duplicate scenarios that add no distinct behavior.

Reject invented endpoints, fields, status codes, or product rules. Preserve deterministic contract
cases when using a model to suggest additional scenarios.

## Interpret evidence carefully

Use separate statuses for pass, fail, error, skipped, and blocked. `error` means the test could not
produce a reliable product verdict (for example, a timeout or runner failure). `blocked` means a
required user decision, credential, fixture, or environment was unavailable. Neither is a pass.

Coverage has multiple meanings. Distinguish at least:

- requirement coverage: requirements linked to one or more planned scenarios;
- execution coverage: planned scenarios actually executed;
- assertion effectiveness: checks capable of detecting a behavior difference;
- code coverage: instrumented source lines/branches reached by tests.

Do not equate generated case count or code coverage with confidence in product behavior. Report
the measurement method and denominator whenever presenting a percentage.

## Diagnose without hiding the raw result

Keep the original request/response or test output immutable. A diagnosis is a second artifact with
evidence references and a confidence label. Test defects and environment failures should not be
counted as product bugs. Retries should create separate attempts linked to the same case, with a
reason for the retry.
