# Contributor guidance

This guidance is advisory; existing checks and approvals still apply. Read the
[capability specification](docs/capability-specification.md), authoritative definitions and tests,
and review the base revision and overlapping work before changing behavior.

- Before implementation, propose the affected rule's spec delta with concrete positive and
  negative acceptance examples. Identify owners, affected versions and compatibility implications;
  ask the owner to resolve disputed intent rather than inferring it from code or tests.
- Verify the examples and synchronize affected specifications, schemas, examples and operational
  runbooks in the same PR. Record checks, unverified cases, gaps and open decisions.
- For an internal change, explain why it has no observable effect and identify regression evidence.
- Keep domain tests in this repository; follow the existing [contribution checks](CONTRIBUTING.md).
