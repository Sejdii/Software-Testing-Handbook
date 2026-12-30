# Agent Instructions

## Flaky Tests

- A test that sometimes passes without a relevant code change is a reliability defect. Don't rerun it until it passes and call the change verified.
- Don't skip a flaky test, add fixed delays, or weaken its assertions to hide the failure.
- Fix: preserve failure evidence, investigate the root cause, and verify the repair.
- If the root cause remains unresolved, require human approval before quarantining or deleting the test. Record the reason, the coverage lost, and follow-up ownership; make any quarantine visible in verification results.
