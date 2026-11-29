# AI-TDD Transparency Report

**File:** `test/combat/combat_buff_test.cc`
**Contributor:** Eric Qian
**AI Tool:** DeepSeek Harness (CLI agent) - deepseek-v4.1-flash / glm-5.3

## Input

My prompts were in Chinese; summarized below in English.

This file covers how the buff plugs into Combat. The agreed rules:

- `Combat` exposes its `Buff` object, both as a mutable and as a const view.
- A buff registered by a played card ticks once per round.
- Enemy skills also receive the current combat in their context.
- Buffs run after enemy skills and after the AP handoff, so the order inside a round is fixed.
- BuffNextAp is not wiped by that handoff.
- Old enemy shield is cleared before a skill runs; shield the skill itself adds survives.
- The player's old shield absorbs the attack; shield a buff adds afterwards survives.
- Lethal damage to the player skips the healing buff and the new-round setup.
- An already-dead player skips every round action.

## Output

`test/combat/combat_buff_test.cc` - 9 GoogleTest cases on a `CombatBuffTest` fixture, one per rule above.

## Human Contribution

The round order and the shield-clearing rules are my design; the wiring in `src/combat/combat.cc` is my code. The AI produced the test file only. I built and ran every round myself.

## References

- First batch (buff wiring): `3873f29` -> `788a27f`
- AP handoff and energy-cap cases: `dfc28a4` -> `3855f71`
