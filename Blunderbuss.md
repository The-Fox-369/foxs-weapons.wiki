# Blunderbuss

The **Blunderbuss** is the second weapon added to Fox's Weapons.

It is a short-to-medium-range firearm with two firing modes: a precise single shot and a four-pellet spread shot.

> **Modrinth version:** `0.2.0-alpha.1`

This alpha has been uploaded to Modrinth. The project is still under review, so it may not be publicly downloadable yet.

---

## Stats

| Stat | Value |
|---|---:|
| Durability | 450 |
| Range | 32 blocks |
| Single-Shot Damage | 4 health / 2 hearts |
| Burst Pellet Damage | 2.5 health / 1.25 hearts each |
| Burst Pellet Count | 4 |
| Maximum Burst Damage | 10 health / 5 hearts if all 4 hit |
| Single-Shot Cooldown | 12 ticks / 0.6 seconds |
| Burst Cooldown | 24 ticks / 1.2 seconds |
| Durability Cost | 1 per trigger pull |
| Ammo Cost | 1 Iron Nugget per trigger pull |

---

## Controls

### Left Click — Single Shot

Left click fires:

- 1 pellet
- Very low spread
- 4 damage
- 12-tick cooldown

This is the more accurate firing mode.

### Right Click — Burst Shot

Right click fires:

- 4 pellets
- Wider spread
- 2.5 damage per pellet
- 24-tick cooldown

If all four pellets hit the same target, the hit is combined into one damage call for a maximum of 10 damage.

---

## Ammunition

The Blunderbuss uses **Iron Nuggets** as ammunition.

Every trigger pull consumes exactly **1 Iron Nugget**, whether using single-shot or burst mode.

If the player has no Iron Nuggets, the weapon displays:

```text
Need an Iron Nugget
```

Creative-mode players have infinite ammunition.

---

## Pellet System

The Blunderbuss does not spawn normal projectile entities.

Each pellet is calculated procedurally using:

1. The player's look direction
2. Random spread
3. A block raycast
4. A living-entity intersection check
5. Damage at the first valid hit
6. A visible smoke tracer

Pellets stop when they hit a block.

When multiple burst pellets hit the same target on the same shot, their damage is aggregated before being applied.

---

## Knockback

Successful hits apply shotgun-style knockback.

The more pellets from a burst that hit the same target, the stronger the push becomes.

---

## Firing Effects

Every shot uses:

- Custom GeckoLib firing animation
- Player recoil pose
- Explosion-style firing sound
- Flame muzzle flash
- Large smoke cloud
- Smoke tracer along each pellet path
- Critical-hit particles on entity impact
- Poof particles on block impact

Burst fire uses a larger muzzle flash, more smoke, and a heavier/lower firing sound than the single shot.

---

## Crafting Recipe

```text
I I I
W G I
W W S
```

| Symbol | Ingredient |
|---|---|
| I | Iron Ingot |
| W | Any Minecraft plank |
| G | Gunpowder |
| S | Stick |

Produces **1 Blunderbuss**.

---

## Version History

### 0.2.0-alpha.1

Added:

- Blunderbuss
- Custom 3D model and texture
- Single-shot and four-pellet burst firing modes
- Iron Nugget ammunition
- Custom firing animation
- Muzzle flash, smoke trails, impact particles, and knockback
- Survival crafting recipe

The weapon may still receive balancing, animation, visual, or mechanical changes during alpha development.
