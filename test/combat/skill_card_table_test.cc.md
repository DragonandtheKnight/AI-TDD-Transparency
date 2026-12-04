# AI-TDD Transparency Report

**File:** `test/combat/skill_card_table_test.cc`
**Contributor:** Eric Qian
**AI Tool:** DeepSeek Harness (CLI agent) - deepseek-v4.1-flash / glm-5.3

## Input

My prompts were in Chinese; summarized below in English.

This file pins the enemy skill table, which is game content I decided. Row by row:

- A dead slot maps to no card.
- Slime level 1/2/3: Slap for the level's damage; levels 2 and 3 may instead heal for 8 / 12.
- Goblin level 1: Hit. Level 2: Hit for 8 or Hard Slam for 12. Level 3 adds a dash behind a shield.
- Shaman level 1: curses the player or heals every enemy; level 2 also shields the healthiest enemy; level 3 heals itself below half health.
- Giant level 1: slam or defend; level 2 adds charge; level 3 adds super charge hitting for 34.
- Dragon level 1: claw or breathe; level 2 adds fly and a 25 drop slam; level 3 has a 35 drop slam and roars once below a quarter health.
- Shaman shield skills are typed Defense, not Attack.
- The `kAlreadyDead` intent maps to no card.

## Output

`test/combat/skill_card_table_test.cc` - 25 GoogleTest cases: one or more per skill row above, plus the empty-slot and `kAlreadyDead` cases.

## Human Contribution

The table itself - which skills exist, their numbers and their triggers - is my content, written by me in `src/combat/enemy_skill_cards.cc`. The AI produced the test file only. Some cases I later adjusted myself when I changed a number or a level band. I ran the builds and tests myself.

## References

- Slime level 1: `eae0d19` -> `205f72b`
- Slime levels 2-3 and goblin: `3366fff` -> `23d76fe`
- Giant and dragon: `bbffecf` -> `0001158`
- Shaman shield card typed Defense: `2a75341` -> `a1fb340`
- `kAlreadyDead` maps to no card: `91bdd7e` -> `73e814c`
- cpplint only: `6e60b05`


## Update by 1nkWang (PR #69)

**File:** `test/combat/skill_card_table_test.cc`
**Contributor:** `1nkWang`
**AI Tool:** OpenAI Codex (history review and report preparation; the historical test-generation tool is not recorded in these commits)

### Input

- Update existing enemy-skill expectations for rebalanced damage and level-three Shaman self-healing.
- Scope reconstructed from the cited file diffs; the original AI prompts are not recorded in git.

### Output

- `f36645e` updated expected damage, resulting player HP and explanatory comments across existing Slime, Goblin, Shaman, Giant and Dragon skill-table tests. Existing multi-seed behavior checks remain in place.
- Changed the level-three Shaman self-heal expectation from 20 to 10, Giant super-charge damage from 34 to 20, and Dragon level-two/three drop-slam damage from 25/35 to 15/21. Renamed the three special-attack tests to match their new values.
- This commit retuned existing tests; it did not introduce the original skill-table suite.
- No test execution or pass/fail result is claimed from these diffs; tests were not rerun for this documentation update.

### Human Contribution

- Adjusted the existing balance assertions, related comments and special-attack test names. The cited commits are authored by 1nkWang; git does not distinguish manual edits from assisted edits.

### References

- [Pull request #69](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/69)
- [Commit `f36645e`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/f36645ef402ca3ebed31c8a8733f6879da42e38b)
