# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.15.0] - 2026-12-10

### Changed

- **Kirby:**
  - **Updated to v0.21.0:**
    - Various refinements.
  - **Burning:**
    - Speed 3 → 4.
  - **Inhale:**
    - Advancing is no longer optional when choosing to Push or Pull (for simplicity rather than balance reasons: in most board states it makes little to no difference).
    - Replaced boost with Determined from v0.18.0 (Custom Combo).
  - **Final Cutter:**
    - Reverted boost to Oblivious from v0.19.1.
  - **Hammer Flip:**
    - New boost:

      > Wall of Pain (1F)
      >
      > Advance 1 or 2. Strike.

## [0.14.0] - 2026-12-09

### Changed

- **Kirby:**
  - **Updated to v0.20.0:**
    - Rearrange boost kit to improve gameplan resilience.
  - **Air Drop:**
    - Added "Hit: The opponent must discard a random card."

    - New boost:

      > Desperate (1F)
      >
      > Now: Strike; both players must Wild Swing. Gain 1 Charge.
  - **Back Kick:**
    - Reverted attack changes from 0.19.0.
    - Replaced boost with Juggle (moved from Inhale).
  - **Inhale:**
    - Largely reverted attack changes from 0.19.0:

      > Hit: Choose one:
      >
      > • Advance up to 1, then Push or Pull 2.
      >
      > • Add a random card from the opponent's hand to your Gauge.

    - New boost:

      > Shield Stop (0F)
      >
      > +2 Armor
      >
      > Now: Close 1.
  - **Final Cutter:**
    - Boost renamed to Unbothered, now grants "Hit: Gain Advantage" instead of +1 Speed.
  - **Hammer Flip:**
    - Boost adjusted:

      > Wall of Pain (1F)
      >
      > Now: Strike.
      >
      > You cannot be Pushed or Pulled.
      >
      > The opponent cannot move past you.

## [0.13.1] - 2026-12-07

### Changed

- **Kirby:**
  - **Updated to v0.19.1:**
    - Typo fixes and formatting adjustments.
  - **Back Kick:**
    - Range is now correct (1-2 → 1)

## [0.13.0] - 2026-12-07

### Changed

- **Kirby:**
  - **Updated to v0.19.0:**
    - Revised to better reward bait-and-punish play.
  - **Back Kick:**
    - Reworked.

      > Back Kick
      >
      > 1-2/3/7/-/-
      >
      > Charge 1, Hit: Gain Advantage.

      →

      > Back Kick
      >
      > 1/4/5/-/4
      >
      > If you Initiated, +2 Speed.
      >
      > Charge 1: +0-1 Range.
  - **Burning:**
    - Buffed to flatten reward curve.
      - 1/0/2/-/4 → 1/2/3/-/4
      - +3 Power for unclosed spaces → +2 Power for unclosed spaces.
  - **Inhale:**
    - Buffed.

      > Charge 1, Hit: Choose one:
      >
      > • Push or Pull 3.
      >
      > • The opponent discards a random card. If a card was discarded this way, add it to your Gauge.

      →

      > Hit: Push or Pull 2. If the opponent was moved fewer than 2 spaces, add a random card from their hand to your Gauge.
  - **Snack Time!:**
    - Renamed → Determined
    - "After: If you were hit, add this to your Gauge." → "Hit: Gain Advantage."
  - **Squish Down:**
    - Removed.
  - **Snack Time!:**
    - New boost for Stone Smash, to replace Squish Down.

      > Snack Time! (0F)
      >
      > Now: Draw 2.
      >
      > Charge 2: If you Initiated, +2 Power and +2 Speed.

## [0.12.0] - 2026-12-07

### Changed

- **Kirby:**
  - **Updated to v0.18.0:**
    - Adjusted UA to increase reward in corner.
  - **Character Ability:**
    - Revised:

      > Kirby (2G)
      >
      > Charge 1, Hit: Push 2, then **Close 1 or 2**. If the opponent is at the edge of the arena, Draw 2.
      >
      > \\\\\\
      >
      > Kirby (Exceed Mode)
      >
      > Charge 1, Hit: Push 2, then **Close 1 or 2**. If the opponent is at the edge of the arena, **+1 Power and** Draw 2.

      →

      > Kirby (2G)
      >
      > Charge 1, Hit: Push 2, then **Close 2**. If the opponent is at the edge of the arena, Draw 2.
      >
      > \\\\\\
      >
      > Kirby (Exceed Mode)
      >
      > **If the opponent is at the edge of the arena when you set your attack, +1 Power and +1 Speed.**
      >
      > Charge 1, Hit: Push 2, then **Close 2**. If the opponent is at the edge of the arena, Draw 2.
  - **Burning:**
    - 1/1/3/-/3 → 1/0/2/-/4

## [0.11.0] - 2026-11-13

### Changed

- **Kirby:**
  - **Updated to v0.17.0:**
    - Tweaks to decrease degeneracy of advantage state.
  - **Character Ability:**
    - Exceed mode tack-on revised from "and the opponent must discard a card" → "and +1 Power"
  - **Burning:**
    - Numbers adjusted.

      > Burning
      >
      > 1/2/3/–/5
      >
      > Before: Close 2. For each space you couldn't Close, +2 Power.

      →

      > Burning
      >
      > 1/1/3/–/3
      >
      > Before: Close 2. For each space you couldn't Close, +3 Power.
  - **Inhale:**
    - First Hit effect mode revised from "Pull up to 3" → "Push or Pull 3."

## [0.10.0] - 2026-11-09

### Changed

- **Kirby:**
  - **Updated to v0.16.0:**
    - Revise character ability and boost kit to better match source gameplay.
  - **Character Ability:**
    - Reworked.

      > Kirby (4G)
      >
      > Charge 1, Hit: Push 2, then Close 2. If the opponent is at the edge of the arena, +1 Power.
      >
      > \\\\\
      >
      > Kirby (Exceed Mode)
      >
      > When you Exceed, Draw 2.
      >
      > Charge 1, Hit: Push 2, then Close 2. If the opponent is at the edge of the arena, +3 Power.

      →

      > Kirby (3G)
      >
      > Charge 1, Hit: Push 2, then Close 1 or 2. If the opponent is at the edge of the arena, Draw 2.
      >
      > \\\\\
      >
      > Kirby (Exceed Mode)
      >
      > Charge 1, Hit: Push 2, then Close 1 or 2. If the opponent is at the edge of the arena, Draw 2 and the opponent must discard a card.
  - **Burning:**
    - Power 3 → 2.
  - **Shield Stop:**
    - Moved from Inhale → Air Drop.
    - "Now: Spend up to 2 Force. For each Force spent, Close 1." → "Now: You may spend 1 Force. If you do, Close 1."
  - **Snack Time!:**
    - Moved from Burning → Back Kick.
  - **Float:**
    - Moved from Air Drop → Burning.
  - **Juggle:**
    - New boost for Inhale.

      > Juggle (1F)
      >
      > Now: Strike.
      >
      > Hit: +1 Power. You may Advance or Retreat 1. Gain Advantage.
  - **Oblivious:**
    - Reworked.

      > Oblivious (1F)
      >
      > Stun Immunity.
      >
      > Now: You may discard a Boost from play.

      →

      > Oblivious (0F)
      >
      > +1 Speed
      >
      > Now: You may spend 1 Force. If you do, discard another Boost from play.
  - **Squish Down:**
    - Moved from Hammer Flip → Stone Smash.
  - **Wall of Pain:**
    - New boost for Hammer Flip.

      > Wall of Pain (1F)
      >
      > Stun Immunity.
      >
      > The opponent cannot move past you.

## [0.9.0] - 2026-10-05

### Changed

- **Kirby:**
  - **Updated to v0.15.0:**
    - Rearrange boost kit to mesh better with attacks and make neutral less awkward.
  - **Inhale:**
    - Revised effects.

      > Hit: Push or Pull until the opponent is at Range 3.
      >
      > After: If this did not hit, Pull 1.

      →

      > Charge 1, Hit: Choose one:
      >
      > • Pull up to 3.
      >
      > ⹀ Add a random card from the opponent's hand to your Gauge.
  - **Snack Time:**
    - Moved from Air Drop → Burning.
    - Renamed to Snack Time!
  - **Float:**
    - Moved from Back Kick → Air Drop.
  - **Star Warrior:**
    - Moved from Burning → Back Kick.
  - **Copy Ability:**
    - Removed.
  - **Wall of Pain:**
    - New boost for Stone Smash.

      > Wall of Pain (0F)
      >
      > Charge 1, Hit: Draw 1. Retreat up to 1. Sustain this.
  - **Final Cutter:**
    - Reverted art from v0.14.0 to v0.13.0.

## [0.8.0] - 2026-10-03

### Changed

- **Kirby:**
  - **Updated to v0.14.0:**
    - Adjustments to further discourage nonspecific early aggression and improve advantage state in the corner.
  - **Air Drop:**
    - Speed 4 → 3.
    - Removed "Hit: The opponent must discard a random card."
    - Added "Charge 1, Before: Close 1."
  - **Burning:**
    - Revert power scaling nerf from v0.13.0.
  - **Final Cutter:**
    - Power 2 → 3.
    - Removed "Attacks at Range 5+ do not hit you."
    - Added "Charge 1: +2 Speed."
    - New art.
  - **Assault:**
    - New art.

## [0.7.0] - 2026-10-03

### Changed

- **Kirby:**
  - **Updated to v0.13.0:**
    - Adjustments to reduce noncommittal movement and improve defensive options.
  - **Burning:**
    - Power 3 → 1.
    - Guard 4 → 5.
    - "Before: Close 2. **+2 Power** for each space you couldn't Close." → "Before: Close 2. **+3 Power** for each space you couldn't Close."
  - **Inhale:**
    - "Hit: Pull until the opponent is at Range 1, then Push or Pull until the opponent is at Range 3" → "Hit: Push or Pull until the opponent is at Range 3."
    - Added "After: If this did not hit, Pull 1."
  - **Final Cutter:**
    - New art.

    - Reworked into a Special.

      > Final Cutter (2G)
      >
      > 1-3/3/2/1/4
      >
      > Attacks at Range 4+ do not hit you.
      >
      > Before: If the opponent is at Range 1 or 2, +2 Power. Then, Advance up to 2.

      →

      > Final Cutter
      >
      > 1-2/2/5/-/3
      >
      > Attacks at Range 5+ do not hit you.
      >
      > Before: If the opponent is at Range 1–2, +2 Power. Then, Advance up to 2.
  - **Stone Smash:**
    - Power 5 → 6.
  - **Float:**
    - Moved from Air Drop → Back Kick.
  - **Oblivious:**
    - Moved from Back Kick → Final Cutter.
  - **Snack Time:**
    - Moved from Burning → Air Drop.
  - **Juggle:**
    - Removed.
  - **Star Warrior:**
    - New boost for Burning.

      > Star Warrior (0F)
      >
      > +1 Power and +1 Speed
      >
      > Now: If you are in Exceed Mode, Strike.
  - **Grasp:**
    - New art.
  - **Assault:**
    - New art.

## [0.6.0] - 2026-10-02

### Changed

- **Kirby:**
  - **Updated to v0.12.0:**
    - Revamped boost kit to discourage early rushdown gameplan.
  - **Character Ability:**
    - Exceed Cost 3 → 4.
    - Added "When you Exceed, Draw 2."
  - **Back Kick:**
    - Power 2 → 3.
  - **Final Cutter:**
    - Armor 0 → 1.
    - Guard 5 → 4.
  - **Stone Smash:**
    - Range 1 → 1–2.
    - Power 6 → 5.
    - Armor 2 → 3.
    - "Before: Close 1." → "After: Lose all Armor."
  - **Shorthop:** 
    - Removed.
  - **Juggle (Old):**
    - Removed.
  - **Float:**
    - Moved from Burning → Air Drop.
  - **Shield Stop:**
    - 1F → 0F.
    - +2 Armor → +1 Armor and +3 Guard.
    - "Now: Close 2" → "Now: Spend up to 2 Force to Close that many spaces."
  - **Star Warrior:**
    - Removed.
  - **Oblivious:**
    - New boost for Back Kick.

      > Oblivious (1F)
      >
      > Stun Immunity.
      >
      > Now: You may discard a Continuous Boost from play.
  - **Snack Time:**
    - New boost for Burning.

      > Snack Time (0F)
      >
      > Now: Draw 2.
      >
      > Before: If you were hit, add this to your Gauge.
  - **Juggle (New):**
    - New boost for Final Cutter.

      > Juggle (0F)
      >
      > Now: If you are in Exceed Mode, Strike.
      >
      > Hit: Push, Pull, Advance, or Retreat 1. Gain Advantage.

## [0.5.0] - 2026-09-28

### Changed

- **Kirby:**
  - **Updated to v0.11.0:**
    - Balance and flavor adjustments.
  - **Back Kick:**
    - Power 3 → 2.
    - "Hit: Pull up to 2" → "Charge 1, Hit: Gain Advantage."
  - **Inhale:**
    - Range 1–3 → 1–2.
  - **Final Cutter:**
    - Range 1–4 → 1–3.
  - **Hammer Flip:**
    - "Ignore Armor" → "Charge 1, Hit: Ignore Armor."
  - **Shorthop:**
    - "Now Advance up to 1" → "Now: Advance or Retreat up to 1."
  - **Tilt Attack:**
    - Removed.
  - **Juggle:**
    - Inhale → Back Kick.
  - **Shield Stop:**
    - New Boost for Inhale.

      > Shield Stop (1F)
      > +2 Armor
      > Now: Close 2.
  - **Jump In:**
    - Renamed to Star Warrior.
    - "Advance 1. Draw 3." → "Draw 3. Strike."

## [0.4.0] - 2026-09-26

### Changed

- **Kirby:** 
  - **Updated to v0.10.0:**
    - Tweaks to increase reward for using UA.
  - **Character Abiilty:**
    - Bonus power now triggers even if the opponent is pushed exactly to the edge of the arena.
  - **Burning:**
    - Speed 2 → 3.
    - Retouched art to better match other cards.
  - **Inhale:**
    - Hit effect now Pushes/Pulls to Range 3 rather than 1 or 2 spaces.
  - **Hammer Flip:**
    - New art.
  - **Ultra Sword:**
    - Speed 5 → 4.
    - New art.
  - **Spike:**
    - New art.
  - **Cardback:**
    - Fixed outdated color scheme.

## [0.3.0] - 2026-09-21

### Changed

- **Kirby:**
  - **Updated to v0.9.0:**
    - Substantial overhaul to go all-in on corner carry gameplan.
    - Replaced placeholder art.
- **General:**
  - Reorganized archive directories by version for better clarity and maintainability.

## [0.2.0] - 2026-09-19

### Changed

- **Kirby:**
  - **Updated to v0.8.0:**
    - Several changes mostly aimed at giving him a more real advantage state.
  - **Character Ability:**
    - No longer restricted to Initiate.
  - **Air Drop:**
    - Added "Hit: Draw 1. Push 2, then Close up to 2."
  - **Stone Smash:**
    - Added "You cannot be Pushed or Pulled."
  - **Insatiable:**
    - Renamed to Jump In.
    - +2 Power → +1 Power.
    - 1F → 0F.
  - **Juggle:**
    - Renamed to Insatiable.
  - **Copy Ability:**
    - Targets opponent's hand rather than discard pile.
    - No longer restricted to Specials and Ultras.
    - No longer grants +1 Power.
  - **Squish Down:**
    - Gauges itself at end of next turn rather than on After.
- **General:**
  - Reorganized archive directories for better clarity and maintainability.

## [0.1.1] - 2026-09-18

### Removed

- Extraneous Jigglypuff costume images.

## [0.1.0] - 2026-09-17

### Added

- Kirby v0.7.0.
- Jigglypuff v0.7.1.

### Changed

- **General:**
  - Reorganized project files for better clarity and maintainability.
  - Rearranged Character Status table in readme.
