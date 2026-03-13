# ⚔️ RPG Battle Engine

> A console-based RPG battle system built in **C# (.NET)** to demonstrate and strengthen Object-Oriented Programming fundamentals.

---

## 🎯 Project Purpose

This project is part of my personal journey to **prove and improve myself** through hands-on coding practice. Rather than just reading about OOP concepts, I built something tangible — a working RPG battle engine — to apply and solidify every concept from the ground up.

> *"The best way to learn is to build."*

---

## 🕹️ What It Does

A turn-based console RPG where a **Hero** equipped with a weapon battles enemies in a round-by-round combat loop. The system handles:

- ⚔️ Turn-based combat between a Player and Enemy
- 🗡️ Weapon equipping with durability and damage bonuses
- 💀 Death detection and game-over logic
- 🏆 Experience rewards and automatic level-up progression
- 📊 Live stat display after every round

**Sample Output:**
```
══════════ ROUND 1 ══════════
Hero swings their weapon at Goblin!
Goblin takes 28, health now is 22 / 50

══════════ ROUND 2 ══════════
Ouch! Our hero Hero feels a sting!
Hero takes 8, health now is 92 / 100

🏆🏆🏆 VICTORY! Goblin has been defeated! 🏆🏆🏆
⭐ LEVEL UP! Hero reached Level 2!
```

---

## 🧱 OOP Concepts Demonstrated

| Concept | Where It's Applied |
|---|---|
| **Abstract Classes** | `Entity` — base class for all characters |
| **Inheritance** | `Player` and `Enemy` both extend `Entity` |
| **Method Overriding** | `Attack()`, `TakeDamage()`, `GetStats()` overridden in child classes |
| **Encapsulation** | Private/protected fields, public methods, C# properties |
| **Aggregation (HAS-A)** | `Player` HAS-A `Weapon` object |
| **Dependency (USES)** | `Battle` class USES `Player` and `Enemy` |
| **Polymorphism** | Same `Attack()` call behaves differently for Player vs Enemy |

---

## 🗂️ Project Structure

```
RPGBattleEngine/
│
├── Program.cs
│   ├── Entity          (abstract base class)
│   ├── Player          (inherits Entity)
│   ├── Enemy           (inherits Entity)
│   ├── Weapon          (aggregated by Player)
│   └── Battle          (orchestrates combat)
```

### Class Breakdown

**`Entity` (Abstract)**
The foundation of all characters. Holds shared fields (`name`, `health`, `attackPower`, `defensePower`) and provides virtual methods that child classes can override.

**`Player` : Entity**
Extends Entity with experience points, leveling system, and weapon slot. Overrides `Attack()` to factor in weapon damage and `TakeDamage()` to add flavor text.

**`Enemy` : Entity**
Extends Entity with an `experienceReward` field dropped on defeat. Overrides `GetStats()` to display its reward value.

**`Weapon`**
A standalone class that tracks attack bonus, damage, and durability. Demonstrates *aggregation* — the Player HAS-A weapon, but the weapon can exist independently.

**`Battle`**
Manages the full combat loop using a `while` loop. Demonstrates *dependency* — it uses Player and Enemy without inheriting from either.

---



## 📈 What I Learned

- How to design a class hierarchy from scratch using real-world relationships
- The difference between `virtual` and `override`, and when to use `base.Method()`
- Why `protected` fields matter — sharing access within a hierarchy without breaking encapsulation
- How `abstract` forces a contract on all child classes
- Building game loops with `while` and managing state across turns

*Part of my OOP learning series — more projects coming soon.*
