# Design, Functionality, and End-to-End Workflows

## Derive tests from business rules

- Align the requirements, prototype, and design for the same version. Compare scope, roles, modes, inputs, defaults, validation, states, feedback, gradual rollout, configuration, retention, legacy data, dependencies, and rollback. Record conflicting sources and impact. For each key rule, identify the trigger, observable result, and failure path.
- Derive valid and invalid classes, boundaries, and adjacent values from field and calculation contracts. Distinguish omission, null, zero, and defaults. Test dependent field resets, precision, rounding, timing boundaries, and reconciliation against independent expectations.
- Derive legal transitions, expected rejections, repeated actions, cancellations, recovery, and end states from the state machine. Assert user feedback and synchronous or asynchronous side effects. Reuse the shared baseline for lists, forms, and other common capabilities, then cover module-specific behavior.
- Check that users can reach the entry point and complete the primary task. Verify relevant default, loading, empty, error, permission, and extreme-content states. Use the project's supported device, operating system, viewport, browser, keyboard, touch, zoom, and accessibility matrix. Record the actual locale, viewport, and interaction outcomes.

Link requirement IDs to views or components, operations or jobs, state definitions, and cases. Compare overview and feature-level documents, diagrams and transition tables, and prototypes and implementation. Apply the actual delivery contract when a design artifact is missing. Cover interruption and recovery using [Risk patterns](risk-patterns.md).

## Terminology across a workflow

Compare terminology in the domain glossary, screens, help text, contracts, and translations. For example, switching among “store,” “merchant,” and “shop” for the same entity within a workflow can obscure what the user is acting on. Confirm whether the words denote one entity or distinct roles or objects. Report unexplained terms for the same entity at low severity (`S3` by default), with the affected locations and the established term where one exists. [Reporting](reporting.md)

## Execute an end-to-end workflow

1. Define role, scenario, seed data, build, environment, and expected end state. Map actual user entry points, role or platform handoffs, API calls, persistence, queues or jobs, dependencies, and where the user sees the outcome. Identify live, sandboxed, and simulated dependencies.
2. Run the candidate through its normal entry point. Use fixtures to set up and clean up. At key steps, assert user feedback, intermediate and final state, related data, downstream effects, and required traceability. Reconcile the observations using a synthetic record or correlation ID.
3. Wait for observable conditions within the contract limit or a documented measurement timeout. Treat those two limits separately. Check relevant interruptions such as cancellation, reconnection, dependency delay, and ordinary retry. Verify side-effect counts and recovery.
4. Capture client version, role, viewport where relevant, screenshots, response summaries, state changes, and trace identifiers. Verify that clients agree within the defined propagation window. Clean up the synthetic records or report their status.

Record which links were simulated. Keep API integration, actual interface interaction, sandbox integration, and the cross-client end state as separate claims. A screenshot or successful HTTP status provides evidence for the observation it contains.
