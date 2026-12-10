# API Contracts and Defensive Security

## Reconcile the published contract and runtime

For an HTTP service that publishes or requires OpenAPI, obtain or generate the final JSON or YAML for the candidate build. Record its version or digest, generation command, spec version, and provenance. If the expected artifact is unavailable, record the affected scope as blocked. If the project uses a different contract format, compare that contract with registered routes, configured gateway behavior, and client usage.

1. Inventory all in-scope operations. Normalize only documented prefixes and path variables, then match each `METHOD /path` to its implementation. Record undocumented routes, stale operations, duplicate `operationId` values, conflicts, and justified exclusions. Use a structured inventory for complete comparison and document the runtime sample and denominator.
2. Compare method semantics, paths, parameters, defaults, nullability, array encoding, request bodies, content types, response schemas, status codes, errors, pagination, filtering, and sorting. Check the applicable OpenAPI version, inherited and operation-level security, and declared versus implemented access. Check shared schemas and read/write visibility where they affect a client contract.
3. Compare against the published compatibility baseline. Look for removals, renames, narrowed inputs, enum or serialization changes, and altered success or error behavior. Record generated SDK or client impact. For contracts covering webhooks, messages, real-time channels, or other protocols, verify versioning, duplicate delivery, correlation, and recovery.
4. Use existing contract tests and ordinary product operations to verify actual behavior, validation, and business boundaries. Cite the contract line or JSON Pointer, route, observed evidence, and client impact. For write operations, verify the idempotency scope, response, and actual side effects.

## Verify defensive controls

Map requirements and threats to checkable protections. Use code and configuration review, dependency inventory, authorization rules, and existing control-test evidence. Inspect enforcement for reads, writes, exports, attachments, background jobs, and secondary paths such as lookup, printing, notifications, and reports. Use synthetic identities for ordinary product paths and permitted policy checks. Review session lifecycle, secrets, parameter binding, validation, output encoding, least privilege, redaction, and required traceability. Evaluate existing scanner findings and false positives, and identify affected dependency versions and remediation.

Cover tenant boundaries, peer resources, elevated roles, and unauthenticated state, as applicable. Confirm use of trusted server-side identity. Check that policy responses and post-denial data state satisfy the documented contract, including bulk operations. Inspect how untrusted input is separated from formatting, rendering, query construction, filesystem operations, logs, and templates.

For security findings, cite the protection requirement, source location, reachability evidence, impact, and a defensive regression assertion. Retain redacted evidence. Keep security validation to defensive review, existing control evidence, and ordinary product operations.
