# Soul Reaper

The **Soul Reaper** is the third weapon added to Fox's Weapons, built around critical hits and direct life stealing.

> **Modrinth version:** `0.3.0-alpha.1`

This alpha has been uploaded to Modrinth. The project is still under review, so it may not be publicly downloadable yet.

Its signature ability activates only when Minecraft confirms a **vanilla jump critical hit**.

---

## Stats

| Stat | Value |
|---|---:|
| Durability | 1450 |
| Enchantability | 15 |
| Attack Damage Modifier | +9 |
| Attack Speed Modifier | -3.1 |
| Swing Length | 16 ticks |
| Life Steal | 1 health / half a heart |

---

## Life Steal

The Soul Reaper's life-steal ability triggers when all of the following are true:

- The attacker is a player
- The Soul Reaper is in the player's main hand
- The attack is direct melee damage
- Minecraft classifies the hit as a vanilla critical
- The target is a living entity
- The target actually loses health

When the critical hit succeeds:

1. The victim takes the normal critical-hit damage
2. The Soul Reaper adds **1 extra health point**, equal to **half a heart**
3. The wielder heals by up to that same **half heart**

This is actual health transfer: the victim loses extra health and the attacker receives the stolen health.

If the target takes no real health damage, there is nothing to steal.

---

## Soul Drain Effect

When life steal succeeds, Soul particles travel from the victim toward the attacker.

The trail is spawned between the victim's upper body and the player's upper body as visible confirmation that the transfer happened.

---

## Critical-Hit Detection

The Soul Reaper does not guess whether a hit was critical using fall distance or attack timing.

It listens for Minecraft's actual vanilla critical-hit event and only marks the exact target that was critically hit.

The following damage event must match that same attacker and same victim before the life-steal effect is applied.

This prevents unrelated damage or projectiles from accidentally triggering the ability.

---

## Crafting Recipe

```text
D S D
  I
  B
```

| Symbol | Ingredient |
|---|---|
| D | Diamond |
| S | Wither Skeleton Skull |
| I | Iron Ingot |
| B | Blaze Rod |

Produces **1 Soul Reaper**.

---

## Visuals and Animation

The Soul Reaper uses:

- Custom 3D model
- Custom texture
- Custom heavy scythe player animation
- Soul particles when life steal succeeds

The item does not use a separate GeckoLib attack animation. Its attack motion is handled by Fox's Weapons' shared player-animation system.

---

## Version History

### 0.3.0-alpha.1

Added:

- Soul Reaper
- Custom 3D model and texture
- Custom heavy scythe player animation
- Critical-hit life steal
- Extra half-heart damage on successful life-steal crits
- Up to half a heart transferred to the wielder
- Soul-particle transfer effect
- Survival crafting recipe

The weapon may still receive balancing, animation, visual, or mechanical changes during alpha development.
