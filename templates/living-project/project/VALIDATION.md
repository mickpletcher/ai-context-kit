# Validation
Replace placeholders before relying on this runbook. Do not report a command as verified until it has run.

| Change area | Required command or procedure | Expected result |
| --- | --- | --- |
| Focused change | [Named unit test or acceptance check] | [Explicit pass condition] |
| Cross-component change | [Integration or end-to-end procedure] | [Expected boundary and error handling] |
| Release or high-risk change | [Full suite and applicable manual checks] | [Explicit release gates] |

For each change report commands actually run, outcomes, skipped checks with reasons, and remaining blockers. Match each required upgrade check to its acceptance criterion.
