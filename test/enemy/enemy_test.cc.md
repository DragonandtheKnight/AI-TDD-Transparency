# AI-TDD Transparency Report

**File:** `test/enemy/enemy_test.cc`
**Contributor:** Eric Qian
**AI Tool:** DeepSeek Harness (CLI agent) - deepseek-v4.1-flash / glm-5.3

## Input

My prompts were written in Chinese; they are reproduced below in English.

The task first: go back to the CS 100 project - the Enemy and Goblin classes are already written, and the TDD tests still need to be added.

Then the behaviour, rule by rule:

- A hit empties the shield first, whatever is left goes to hp, hp stops at zero, and reaching zero makes the enemy dead.
- Replace the shield setter with add and clear; the shield is wiped at the end of every round.
- Healing caps at max hp, and a dead monster cannot be healed.
- Add `get_max_hp()`, needed as the ceiling to clamp healing against.

## Output

`test/enemy/enemy_test.cc` - 24 GoogleTest cases for the Enemy base class, driven through a small stub: starting hp, shield and alive state; damage clamped at zero; the shield absorbing before hp; shields stacking and clearing; a defeated enemy ignoring further damage; healing capped and refused on a corpse; two enemies not sharing state; and `calMove()` dispatched through `Enemy&`.

## Human Contribution

All of `src/enemy/` is my code, including `deal_dmg`, `heal`, `add_shield`, `clear_shield`, `is_alive` and `get_max_hp`. The rules above are my own design decisions; the AI turned them into assertions and did not choose them. I ran cmake and the test binary myself after every change, fixed the compile errors, and adjusted the tests when I changed a difficulty value.

## References

- TDD tests: `fc075a2` "Enemy and Goblin TDD unit tests added" (red: members not yet declared)
- Implementation: `ec033c1` "Implement deal_dmg, shield and death handling, TDD tests passed"
- Heal tests: `4203757` "TDD test for heal function"
- Heal implementation: `78d1101` "Passed TDD test for heal and Enemy_type change"
- Negative-amount rejection (`deal_dmg`, `heal`, `add_shield`): `8e3beeb` "Add TDD test for rejecting negative amounts in deal_dmg, heal and add_shield" -> `0bd1b12` "Passed TDD test for negative input, also added const"
- Alive state after `add_shield`: `f7d7f5a` "Add TDD test for is alive on add shield" -> `b5e3f14` "Passed test for is alive on add shield"


## Update by 1nkWang (PR #69)

**File:** `test/enemy/enemy_test.cc`
**Contributor:** `1nkWang`
**AI Tool:** OpenAI Codex (history review and report preparation; the historical test-generation tool is not recorded in these commits)

### Input

- Test Enemy::SetMaxHp refilling health and clamping a zero maximum.
- Scope reconstructed from the cited file diffs; the original AI prompts are not recorded in git.

### Output

- `f36645e` added SetMaxHpRefillsToTheNewMax. It damages a 90-HP stub enemy, sets its maximum to 22, and checks that both maximum and current HP become 22. It then sets the maximum to zero and checks that the maximum is clamped to 1.
- The new test does not assert current HP after the zero-maximum call.
- No test execution or pass/fail result is claimed from these diffs; tests were not rerun for this documentation update.

### Human Contribution

- Added the SetMaxHp regression test using the existing stub enemy. The cited commits are authored by 1nkWang; git does not distinguish manual edits from assisted edits.

### References

- [Pull request #69](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/69)
- [Commit `f36645e`](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/commit/f36645ef402ca3ebed31c8a8733f6879da42e38b)
