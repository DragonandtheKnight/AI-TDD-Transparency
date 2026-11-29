# AI-TDD Transparency Report

**File:** `test/combat/heal_enemies_effect_test.cc`
**Contributor:** Eric Qian
**AI Tool:** DeepSeek Harness (CLI agent) - deepseek-v4.1-flash / glm-5.3

## Input

My prompts were in Chinese; summarized below in English.

The shaman heals its whole side, relative to each enemy's own pool:

- Every enemy in the context is healed by a percentage of its own max hp, not a flat number.
- The stored percentage does not change across uses.
- No enemies in the context: nothing happens.
- `Clone()` carries the percentage over.
- The effect runs when a `Card` owns it.

## Output

`test/combat/heal_enemies_effect_test.cc` - 5 GoogleTest cases, one per rule above.

## Human Contribution

`src/combat/skill_cards/heal_enemies_effect.h` and `heal_enemies_effect.cc` were written by me, including the percentage-of-own-max-hp rule. The AI produced the test file only. I built and ran it myself.

## References

- Tests (whole effect batch): `c0d7cf1` "Add TDD tests for heal and shield effects"
- Implementation: `9f8a328` "Passed TDD for heal and shield effects"
