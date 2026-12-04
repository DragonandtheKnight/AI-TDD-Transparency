# AI-TDD Transparency Report

**File:** `test/combat/combat_test.cc`
**Contributor:** Eric Qian
**AI Tool:** DeepSeek Harness (CLI agent) - deepseek-v4.1-flash / glm-5.3

## Input

My prompts were in Chinese; summarized below in English.

Combat was built in rounds. Each round we went over one slice of behaviour first, and once it made sense I had the AI write the tests for that slice. The slices:

- Constructor: slots stay in order, AP starts at 0, an empty slot reads as dead, next-acts start as AlreadyDead, and a slot vector that is too short, too long, or contains null is rejected.
- GetEnemy / GetNextAct: a negative index and a past-the-end index are both rejected.
- IsOver: not over while any enemy lives; over when every slot is empty or the player is dead.
- StartBattle: draw a hand of hand size from the deck, intents ready, first round grants the default AP.
- UseCard: spend the AP cost and apply the card on the player or on one living enemy. Reject a bad card index, a card that costs more than the current AP, and an empty, dead, or out-of-range target slot. If an effect changes the hand mid-play, the card that was played is still the one discarded.
- EndRound: draw a new hand, clear enemy shields, grant next round's AP, refresh intents; a dead player skips everything.
- AP accumulation: leftover AP carries into the next round, the next-AP buff stacks on top, the total is capped at the player's max energy and follows that cap if it is raised; AddNextAp raises the next handoff, and an event upgrade survives into the next battle.
- ResolveOneSkill: the skill card applies with the player as victim, the caster slot is passed as the context target, all four slots go in with no deck, and a missing skill card does not crash the round.
- The combat constants must be usable by reference from other translation units.

## Output

`test/combat/combat_test.cc` - 42 GoogleTest cases in nine suites:

- `CombatConstructorTest` (7), `CombatSlotAccessTest` (4), `CombatIsOverTest` (3), `CombatStartBattleTest` (4), `CombatUseCardTest` (8), `CombatEndRoundTest` (5), `CombatApAccumulationTest` (6), `CombatResolveOneSkillTest` (4), `CombatConstantsTest` (1).

## Human Contribution

`src/combat/combat.h` and `src/combat/combat.cc` were written by me, one slice at a time after its test commit. Two rounds were regression tests for bugs I wanted pinned (UseCard discarding the wrong card; a constant that would not link). The AI produced test code only. I ran every build and test binary myself and fixed the failures. One commit below is cpplint-only with no behaviour change.

## References

- Skeleton / constructor / StartBattle: `b108bd3` (tests) -> `4bd15d9` (passed); the StartBattle cases it added passed at `9409283`
- UseCard: `037f165` -> `dbac6f9`
- EndRound: `e74f8cc` -> `b777aee`
- ResolveOneSkill: `76d5491` -> `6925d50`
- cpplint only: `bd810ad`
- Bug fix, UseCard discarded the wrong card: `e913957` -> `08f7219`
- Bug fix, combat constants would not link: `2d47458` -> `cf29bea`
- Enemy slot validation: `ee0d0e0` -> `9fce803`
- AP accumulation, energy cap, next-AP buff: `dfc28a4` -> `3855f71`
- Guard test, event upgrade reaching the next battle: `aab82b7` (added green, guards a regression)


## Update by 1nkWang (PR #69)

**File:** `test/combat/combat_test.cc`
**Contributor:** `1nkWang`
**AI Tool:** OpenAI Codex (history review and report preparation; the historical test-generation tool is not recorded in these commits)

### Input

- Test revised enemy-intent damage, percentage scaling, and round-based enrage.
- Scope reconstructed from the cited file diffs; the original AI prompts are not recorded in git.

### Output

- `f36645e` changed only NextActCardDescribesTheIntent: the expected Goblin description now says 3 damage instead of 5.
- `3d37475` added three CombatRulesTest cases: 150% enemy damage changes a 10-damage hit to 15; 50% player healing changes a 10-point heal to 5; and enrage changes the enemy damage percentage from 120 to 130 at round 3 and 140 at round 4.
- No test execution or pass/fail result is claimed from these diffs; tests were not rerun for this documentation update.

### Human Contribution

- Updated the intent-description assertion and added focused percentage/enrage tests. The cited commits are authored by 1nkWang; git does not distinguish manual edits from assisted edits.

### References

- [Pull request #69](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/69)
- [Commit `f36645e`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/f36645ef402ca3ebed31c8a8733f6879da42e38b)
- [Commit `3d37475`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/3d37475d5451950c06b97dfbc13842520d19ce3f)
