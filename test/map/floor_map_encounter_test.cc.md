# AI-TDD Transparency Report

**File:** `test/map/floor_map_encounter_test.cc`
**Contributor:** `1nkWang`
**AI Tool:** OpenAI Codex (history review and report preparation; the historical test-generation tool is not recorded in these commits)

## Input

- Test seeded ordinary encounters, then update coverage for the revised weighted encounter rules.
- Scope reconstructed from the cited file diffs; the original AI prompts are not recorded in git.

## Output

- `b39e0fd` added five tests for 2–4 enemies, the one-based budget `[c + 2f, c + 2f + 2]`, no Dragon variants, ordered seed reproducibility, and generation across seeds 0–299 and floors 1–3. A test-only enemy factory reads difficulty and checks type/level consistency.
- `f36645e` replaced the earlier budget and count tests with generator tests for 1–3 enemies, at most one leading heavy, levels no higher than the floor, and lone heavies at the floor level. Separate floor-one coverage requires level-one minions without heavies.
- `f36645e` added checks for a group budget of 4–5 on floor 2, column 0, fewer early-column crowds, harder encounters from a positive budget offset, and rejection of invalid settings, floors and negative columns.
- `f36645e` changed map coverage to 100 seeds across three floors, checking nonempty ordinary encounters and empty boss encounters; it retained ordered seed reproducibility and added floor-range rejection. These are test loop bounds, not claimed execution results.
- No test execution or pass/fail result is claimed from these diffs; tests were not rerun for this documentation update.

## Human Contribution

- Added the initial test file and later replaced its assertions and helpers for the revised encounter rules. The cited commits are authored by 1nkWang; git does not distinguish manual edits from assisted edits.

## References

- [Pull request #69](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/69)
- [Commit `b39e0fd`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/b39e0fdfe787f20fe1c0abfc736f803baa1aeadc)
- [Commit `f36645e`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/f36645ef402ca3ebed31c8a8733f6879da42e38b)
