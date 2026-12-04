# AI-TDD Transparency Report — Supplementary Development Report

**Project:** Dragon and the Knight  
**Contributor:** Jingtong Hu ([TNY233](https://github.com/TNY233))  
**AI Tools:** ChatGPT and OpenAI Codex  
**Development Period:** November 16 – December 3, 2026  
**Last Updated:** December 4, 2026  
**Status:** Implemented and merged into the main branch, except for explicitly identified planned test modules.
## 1. Overview

This report supplements my previous AI-TDD transparency reports for the Card system, Deck system, and basic Card Effects.

Following the development of the initial Card and Deck infrastructure, I continued working on the Card Effect system, Card Factory, card pricing and reward pools, Combat Log system, and several gameplay and user interface improvements.

Throughout these development stages, I used ChatGPT and OpenAI Codex to assist with test design, development, debugging, and verification. Test-first development was requested where appropriate, with regression tests also added for existing functionality and bug fixes.

This report covers the following pull requests:

| Pull Request | Development Scope |
|---|---|
| #55 | Basic Card Effects |
| #59 | Shared Card Effects, Card Factory, Pricing, Card Pools, and Buff Cards |
| #84 | Combat Log System |
| #91 | User Interface and Gameplay Clarity Improvements |
| #94 | AOE Card Targeting Fix |

All five pull requests were merged into the main project repository.

## 2. Input

### 2.1 Basic Card Effects

The first development stage focused on implementing and testing three fundamental card effects:

- DamageEffect
- HealEffect
- BlockEffect

I requested separate GoogleTest files for each effect to keep their responsibilities independent and make the tests easier to maintain.

The expected behavior included damage calculation, shield absorption, maximum HP restrictions, non-positive effect values, and effect cloning.

Additional test contracts were prepared for future functionality, including persistent effects, target selection, status management, and buff calculations.

### 2.2 Shared Card Effects and Card Factory

After completing the basic effects, I expanded the Card system to support more complex card behavior.

The development requirements included:

- Supporting multiple effects within a single Card.
- Executing card effects in their specified order.
- Supporting self-targeting, single-enemy targeting, and group targeting.
- Allowing Player and Enemy actions to use shared effect interfaces.
- Preventing invalid target selections from consuming cards or action points.
- Preserving independent effect ownership when cards are copied.
- Creating cards through a centralized Card Factory.
- Supporting card rarity, gold prices, reward pools, and shop pools.

I requested that tests be developed before the corresponding new implementations where possible, including the initial four player cards and the additional nine player cards.

### 2.3 Combat Log System

The Combat Log was developed to provide players with detailed information about actions and state changes during combat.

The main requirements were:

- Record player card usage and enemy actions.
- Record actual HP damage, healing, shield gain, and shield loss.
- Record enemy defeats and round transitions.
- Record buff additions, triggers, and expiration.
- Preserve the chronological order of events.
- Support scrolling and pagination during combat.
- Preserve the combat history after combat ends.
- Allow players to review the final combat log from the Loot and Game Over screens.

The development was divided into smaller Red–Green stages rather than implementing the entire system at once.

The testing scope also included integration between the Card, Combat, Buff, and UI modules.

### 2.4 User Interface Improvements and Bug Fixes

During later gameplay development and testing, several additional issues were addressed:

- Issue #75: Clarify the shrine shield reward and its duration.
- Issue #76: Improve defeat screen information.
- Issue #79: Explain AP carryover and display the next-turn AP preview.
- AOE targeting: Remove unnecessary enemy selection for cards that affect all enemies.

Regression tests were added to verify the corrected behavior and prevent these issues from recurring.

## 3. Output

### 3.1 Basic Card Effect Tests — PR #55

The initial proposed Card Effect tests were subsequently incorporated into the main project.

| Test Suite | Number of Tests | Coverage |
|---|---:|---|
| DamageEffectTest | 6 | Damage, shield absorption, fatal damage, cloning, and card integration |
| HealEffectTest | 5 | Healing, maximum HP, dead recipients, and invalid amounts |
| BlockEffectTest | 5 | Shield generation, stacking, damage protection, and invalid amounts |
| **Total** | **16** | |

The pull request also introduced 42 future TDD test cases covering additional effect contracts.

The basic Damage, Heal, and Block modules were enabled in CMake. Future modules were maintained separately so that unfinished functionality would not prevent the existing project from building.

The recorded commit sequence included:

1. `test(card): add card effect TDD`
2. `feat(card): implement basic damage, heal and block effects`
3. `feat(card): add combat access to EffectContext`

**Reference:** [Pull Request #55](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/55)

### 3.2 Shared Card Effects — PR #59

The Card Effect system was expanded to support shared targeting behavior and multiple effects.

| Testing Area | Behavior Verified |
|---|---|
| Effect Targeting | Self, single-target, and group-target effects |
| Multiple Effects | Correct effect execution order |
| Target Validation | Invalid targets do not consume AP or cards |
| Group Effects | Dead enemies and empty slots are excluded |
| Effect Cloning | Copied cards preserve independent effects |
| Combat Integration | Card effects interact correctly with the combat system |
| Enemy Compatibility | Existing enemy skills remain compatible |

Tests were organized into dedicated files, including:

- `test/card/effect_target_test.cc`
- `test/card/card_multi_effect_test.cc`
- `test/combat/combat_card_integration_test.cc`

The recorded Git history includes test commits preceding the corresponding implementation commits for several feature groups.

### 3.3 Card Factory Tests — PR #59

The Card Factory was developed to create cards with predefined metadata, AP costs, target types, and effects.

#### Basic Player Cards

| Card | Tested Behavior |
|---|---|
| Strike | Single-target damage |
| Defend | Shield generation |
| Life Drain | Damage followed by self-healing |
| Whirlwind | Damage to all living enemies |

A test-first suite containing 20 tests was prepared for these four cards.

#### Additional Player Cards

| Card | Tested Behavior |
|---|---|
| Heavy Strike | Single-target damage |
| Recovery | HP restoration |
| Guard | Shield generation |
| Shield Bash | Damage followed by shield generation |
| Cleave | Damage to all living enemies |
| First Aid | Healing followed by shield generation |
| Fortress | Increased shield generation |
| Execution | Heavy single-target damage |
| Dragon's Fury | Group damage followed by shield generation |

The additional card test suite contained 24 tests, covering card metadata, effect behavior, effect ordering, independent copies, and Deck integration.

A local development verification report recorded **495/495 tests passing** after the additional cards were implemented. This result represents that development stage rather than the final repository-wide test count.

### 3.4 Initial Deck, Card Pricing, and Card Pools — PR #59

Additional test suites were developed for card distribution and economic behavior.

| Test Suite | Number of Tests |
|---|---:|
| Initial Deck | 6 |
| Card Price | 11 |
| Reward Card Pool | 6 |
| Shop Card Pool | 6 |
| Card Pool Eligibility | 1 |
| **Total** | **30** |

The tests verified:

- The initial deck contains the expected starting cards.
- Cards preserve their metadata and effects when copied or drawn.
- Gold prices are determined by rarity unless explicitly overridden.
- Gold prices and AP costs are independent.
- Reward and shop pools contain eligible cards.
- Rarity filters return the correct cards.
- Modifying one returned card collection does not affect other collections.

Relevant test files include:

- `test/card/initial_deck_test.cc`
- `test/card/card_price_test.cc`
- `test/card/card_pool_test.cc`

### 3.5 Persistent Effects and Buff Cards — PR #59

Additional tests were prepared for persistent effects, including Poison, Bleeding, Healing over Time, buff calculations, and status management.

The implemented Buff Card functionality included:

| Card | Tested Behavior |
|---|---|
| Continued Healing | Restores HP across multiple rounds |
| Continued Damage | Damages living enemies across multiple rounds |
| Defense Potion | Provides shield across multiple rounds |

These Buff Cards were developed collaboratively, and the relevant Git history contains co-author attribution.

The corresponding implemented behavior is tested in `test/combat/buff_cards_test.cc`.

**Important scope distinction:** The planned Poison, Bleeding, HoT, Buff, Calculation, Status Manager, and Enemy Card Factory test modules remain disabled by default in CMake. They represent proposed or unfinished test contracts and are not counted as successfully executed tests in this report.

**Reference:** [Pull Request #59](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/59)

### 3.6 Combat Log System — PR #84

The Combat Log system was developed through multiple incremental testing and implementation stages.

#### Stage 1 — Combat Log Container

Tests verified:

- A new Combat Log starts empty.
- Log entries are stored in insertion order.
- Clearing the log removes existing entries.
- New entries can be added after clearing.

#### Stage 2 — EffectContext Callbacks

Tests verified:

- Before-effect and after-effect callbacks execute in the correct order.
- Each effect can use its own EffectContext.
- Existing cards remain functional when callbacks are absent.

#### Stage 3 — Combat State Snapshots

Tests verified:

- Actual HP damage and restoration are recorded.
- Shield gain and loss are recorded independently.
- Enemy defeat is recorded only when an enemy transitions from alive to defeated.
- Unchanged states do not produce unnecessary log entries.
- Empty enemy slots are handled correctly.
- State changes are recorded in a deterministic order.

#### Stage 4 — Player and Enemy Action Logging

Tests verified:

- Card usage is recorded before its effects.
- Enemy actions are recorded before their effects.
- Damage logs reflect actual HP loss instead of the nominal damage value.
- Fully blocked attacks record shield loss without HP damage.
- Multiple effects are recorded in execution order.
- Invalid card usage does not modify the log.
- Defeated enemies and empty slots do not generate invalid actions.

#### Stage 5 — Round and Buff Logging

Tests verified:

- Starting a new battle clears the previous log and records Round 1.
- Actions and effects are associated with the correct round.
- Buff additions, triggers, and expiration are recorded.
- Buff stacking preserves the expected duration.
- Buff callbacks do not interfere with unrelated effects.
- Player defeat prevents invalid round transitions.

#### Stage 6 — Combat Log User Interface

Tests verified:

- The Combat Log appears below the battle controls.
- Log events are displayed in chronological order.
- PageUp, PageDown, and End support log navigation.
- New entries do not unexpectedly change the player's history position.
- Terminal resizing preserves the visible history position.
- Log navigation does not interfere with normal combat controls.

#### Stage 7 — Post-Battle Combat Log

Tests verified:

- The Loot screen preserves the final player action and enemy defeat.
- The Game Over screen preserves the final enemy action and damage.
- Reviewing the log does not claim or skip rewards.
- Starting a new battle creates a new combat history.
- The final boss combat log remains accessible after the Combat object is destroyed.

The main test files involved were:

- `test/card/card_test.cc`
- `test/combat/combat_log_test.cc`
- `test/combat/combat_test.cc`
- `test/combat/combat_buff_test.cc`
- `test/combat/buff_cards_test.cc`
- `test/combat/combat_card_integration_test.cc`
- `test/ui/combat_log_view_test.cc`
- `test/ui/battle_screen_test.cc`
- `test/ui/app_test.cc`

#### Combat Log Verification Results

According to the verification results documented in PR #84:

| Verification | Result |
|---|---|
| Newly added tests | 57 |
| Standard test build | 693/693 passed |
| Coverage test build | 693/693 passed |
| ASan and UBSan build | 693/693 passed |
| Changed production code line coverage | 96.9% (413/426) |
| Changed production code branch coverage | 86.9% (172/198) |
| Repository-wide cpplint | Passed |
| Changed-line clang-format | Passed |
| Git diff check | Passed |

During cross-platform CI verification, two UI tests initially failed because of portability-related test assumptions. A subsequent test-only correction was made in `test/ui/app_test.cc`, after which the reported CI result was 693/693 passing. No production behavior was changed in that portability correction.

**Reference:** [Pull Request #84](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/84)

### 3.7 User Interface and Gameplay Regression Tests — PR #91

Seven additional regression tests were introduced to verify gameplay information and user interface improvements.

| Feature | Number of New Tests |
|---|---:|
| Shrine shield duration | 1 |
| Defeat screen enemy information | 2 |
| AP carryover and next-turn preview | 4 |
| **Total** | **7** |

These tests verified:

- Shrine shield remains available through the first enemy turn.
- The defeat screen displays the original enemies in their correct order.
- Empty enemy slots are excluded from displayed enemy information.
- AP previews correctly account for carryover limits.
- AP previews respect upgraded maximum energy.
- Large AP values do not interfere with the UI layout.

These tests are documented as regression tests because the available Git history does not independently establish a separate executed RED phase for every change.

**Reference:** [Pull Request #91](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/91)

### 3.8 AOE Card Targeting — PR #94

The original battle interface could incorrectly require enemy selection when playing cards that affected all enemies.

The corrected behavior determines whether manual enemy selection is necessary based on the card's actual effect target types rather than its primary CardType.

Four regression tests were introduced:

| Test | Expected Behavior |
|---|---|
| `AllEnemyCardsPlayImmediately` | Group-target cards do not require manual enemy selection. |
| `ClickingCleaveResolvesLivingEnemiesOnce` | Cleave affects each living enemy exactly once. |
| `UnaffordableCleaveIgnoresClickAndEnter` | Cards cannot be played when AP is insufficient. |
| `MixedAreaAndSingleEnemyEffectsStillNeedATarget` | Cards with a single-enemy effect still require target selection. |

The recorded commit sequence was:

1. `test(ui): cover AoE card target selection`
2. `fix(combat): remove unnecessary target selection for AoE cards`

This establishes that the test commit preceded the implementation commit in the recorded development history.

**Reference:** [Pull Request #94](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/94)

## 4. TDD Methodology and Verification

The development generally followed the Red–Green–Refactor methodology where applicable.

### RED

- Define the expected behavior before implementing new functionality.
- Create GoogleTest cases based on feature requirements.
- Identify missing interfaces or incorrect behavior.
- Check compilation failures or failing test assertions where recorded.

### GREEN

- Introduce the implementation required to satisfy the expected behavior.
- Execute the relevant test suites.
- Verify that existing functionality remains compatible.

### REFACTOR

- Improve code organization and maintainability.
- Reduce unnecessary dependencies and duplicated logic.
- Correct formatting and style issues.
- Execute regression tests and additional verification.

Not every test documented in this report represents a complete, independently verified Red–Green–Refactor cycle. Some tests were introduced for existing functionality, some were regression tests, and some remain proposed contracts.

Git commit ordering provides evidence of the recorded development sequence but does not, by itself, establish that a failing test was executed before every implementation.

## 5. Human Contribution

My contributions to these development stages included:

- Defining the intended behavior and requirements of the Card system.
- Selecting a multiple-effect architecture with shared effect interfaces.
- Establishing the targeting requirements for different card effects.
- Determining the expected behavior of player cards.
- Defining requirements for the Card Factory, card pricing, and card pools.
- Organizing development into smaller testing and implementation stages.
- Defining the Combat Log requirements and its integration with combat and UI functionality.
- Reviewing proposed test cases and development results.
- Requesting test-first development and separate test and implementation commits where appropriate.
- Reviewing identified bugs and determining the expected corrected behavior.
- Coordinating feature integration with other project contributors.
- Creating and managing development branches and pull requests.
- Reviewing test execution, coverage, and verification reports.

Collaborative contributions are acknowledged through the corresponding pull requests and Git co-author records.

## 6. AI Contribution Disclosure

ChatGPT assisted with:

- Explaining Test-Driven Development methodology.
- Discussing feature requirements and expected behavior.
- Designing GoogleTest test cases.
- Identifying boundary conditions and potential regression cases.
- Reviewing testing strategies and verification results.
- Organizing development stages and documentation.

OpenAI Codex assisted with:

- Repository and source code inspection.
- Generating and modifying GoogleTest test code.
- Assisting with production implementation, including the additional player cards.
- Supporting debugging and incremental development.
- Running or reporting compilation and test verification.
- Supporting code coverage and sanitizer verification.
- Correcting formatting and cross-platform test issues.

AI assistance was not limited exclusively to test generation in every development stage. Production implementation assistance is disclosed where established by the development records.

The available records do not establish the exact human-versus-AI authorship of every production-code line. Therefore, this report does not claim that all production code was independently handwritten or that every feature completed an independently verified RED phase.

ChatGPT also assisted in organizing and drafting this supplementary transparency report using the existing development history and repository records.

## 7. References

### Project Repositories

- [Main Project — Dragon and the Knight](https://github.com/DragonandtheKnight/Dragon-and-the-Knight)
- [AI-TDD Transparency Repository](https://github.com/DragonandtheKnight/AI-TDD-Transparency)

### Pull Requests

- [PR #55 — Basic Card Effects](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/55)
- [PR #59 — Shared Card Effects](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/59)
- [PR #84 — Combat Log System](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/84)
- [PR #91 — UI and Gameplay Improvements](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/91)
- [PR #94 — AOE Targeting Fix](https://github.com/DragonandtheKnight/Dragon-and-the-Knight/pull/94)

### Recorded Merge Commits

| Pull Request | Commit |
|---|---|
| #55 | `fc3b21e` |
| #59 | `af9dfba` |
| #84 | `401a75c` |
| #91 | `7027a38` |
| #94 | `34ec2d1` |

### Previous Transparency Reports

- [Card System Report](https://github.com/DragonandtheKnight/AI-TDD-Transparency/blob/main/card/card_test.cc.md)
- [Deck System Report](https://github.com/DragonandtheKnight/AI-TDD-Transparency/blob/main/test/game/deck_test.cc.md)
- [Initial Card Effect Report](https://github.com/DragonandtheKnight/AI-TDD-Transparency/blob/main/card/card_effect_tests.md)

---

**Scope Note:** This report supplements the previous transparency reports and updates the development status of the initially proposed Card Effect tests. Verification results refer to the corresponding development stages and pull requests rather than a newly executed test run. Planned and disabled test modules are excluded from passing-test claims.
