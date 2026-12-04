# AI-TDD Transparency Report

**File:** `test/ui/floor_transition_screen_test.cc`
**Contributor:** `1nkWang`
**AI Tool:** OpenAI Codex (history review and report preparation; the historical test-generation tool is not recorded in these commits)

## Input

- Test the floor-transition message for partial healing.
- Scope reconstructed from the cited file diffs; the original AI prompts are not recorded in git.

## Output

- `3d37475` added ShowsAPartialHeal. It renders a transition with a 50% healing argument, checks `50% of missing HP restored.`, and rejects the full-restoration message. It checks displayed text, not actual player healing.
- No test execution or pass/fail result is claimed from these diffs; tests were not rerun for this documentation update.

## Human Contribution

- Added the partial-heal message regression test. The cited commits are authored by 1nkWang; git does not distinguish manual edits from assisted edits.

## References

- [Pull request #69](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/69)
- [Commit `3d37475`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/3d37475d5451950c06b97dfbc13842520d19ce3f)
