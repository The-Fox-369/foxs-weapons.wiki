# Volcano Hammer

The **Volcano Hammer** is the first weapon released in **Fox's Weapons**.

> **Modrinth version:** `0.1.0-alpha.1`

A heavy volcanic melee weapon built around slow attacks, fire, lava particles, and its **Volcano Smash** ability.

---

## Stats

| Stat | Value |
|---|---:|
| Durability | 1200 |
| Enchantability | 15 |
| Attack Damage Modifier | +8 |
| Attack Speed Modifier | -3.2 |
| Swing Length | 15 ticks |
| Smash Cooldown | 120 ticks / 6 seconds |
| Smash Durability Cost | 3 |

---

## Volcano Smash

Right-click the **top face of a block** with the Volcano Hammer to activate Volcano Smash.

The ability attempts to create a 3x3 ring of fire one block above the clicked surface:

```text
F F F
F . F
F F F
```

`F` = fire  
`.` = safe center

The ability:

- Keeps the center clear
- Can create up to 8 fire blocks
- Uses Minecraft's normal fire-placement rules
- Clears replaceable blocks such as grass or flowers when needed
- Plays the heavy mace-smash sound
- Creates lava, flame, and large-smoke particles
- Has a 6-second cooldown
- Costs 3 durability

If no valid fire positions can be created, the smash does not consume durability or start its cooldown.

---

## Fire Resistance

Holding the Volcano Hammer in either the **main hand or off hand** grants Fire Resistance I.

The effect is refreshed every 10 ticks with a 30-tick duration, so it remains active while the hammer is held and disappears shortly after the weapon is put away.

The effect does **not** activate when the hammer is merely sitting elsewhere in the inventory.

---

## Lava Particles

While held, the hammer produces a dripping-lava particle roughly once every 6 ticks.

An additional brighter lava particle appears every 24 ticks.

The particles are positioned near the arm actually holding the weapon.

---

## Crafting Recipe

```text
M D M
I C I
  B
```

| Symbol | Ingredient |
|---|---|
| M | Magma Block |
| D | Diamond |
| I | Iron Ingot |
| C | Magma Cream |
| B | Blaze Rod |

Produces **1 Volcano Hammer**.

---

## Visuals and Animation

The Volcano Hammer uses:

- Custom 3D model
- Custom texture
- Custom heavy player swing animation
- Dripping lava particles while held
- Lava, flame, and heavy-smoke effects during Volcano Smash

The item itself is rendered through GeckoLib, while the full-body attack pose is handled by Fox's Weapons' custom player animation system.

---

## Version History

### 0.1.0-alpha.1

Initial Fox's Weapons alpha.

Added:

- Volcano Hammer
- Custom 3D model and texture
- Heavy swing animation
- Volcano Smash
- 3x3 fire ring
- Fire Resistance while held
- Passive lava particles
- Smash particles and sound
- Survival crafting recipe
