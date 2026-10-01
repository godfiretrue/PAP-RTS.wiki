# Tactical 2D Fantasy Strategy — Wiki Home

Welcome to the official design and technical documentation for **Tactical 2D Fantasy Strategy** (Working Title / **PAP-RTS**). This wiki covers the core gameplay loops, faction lore, system mechanics, and software architecture for contributors and developers.

---

## 📌 Quick Links
* [Core Pitch & Inspirations](#-core-pitch--inspirations)
* [Game Loop & Combat Flow](#-game-loop--combat-flow)
* [The Dynamic Apocalypse](#-the-dynamic-apocalypse)
* [Factions & Asymmetric Mechanics](#-factions--asymmetric-mechanics)
* [Resource & Economic Model](#-resource--economic-model)
* [Technical Architecture](#-technical-architecture)
* [Wiki Directory](#-wiki-directory)
---

## ⚔️ Core Pitch & Inspirations

**Tactical 2D Fantasy Strategy** is a lightweight, optimized hybrid strategy game combining turn-based grand strategy on a world map with real-time 1v1 tactical army combat. Designed to run smoothly on budget hardware, the game emphasizes emergent storytelling, geopolitical consequences, and strict mechanical symmetry.

### Primary Inspirations
* **Conquest of Elysium 5:** Living world events, ecosystem dynamics, and unpredictable emergent narratives.
* **Total War: Warhammer 3:** Hero-led army commands, tactical battle maps, strategic positioning, and deep diplomacy.

---

## 🎮 Game Loop & Combat Flow

[ World Map (Turn-Based) ]  --->  ( Hostile Node Collision )  --->  [ Battle Map (Real-Time 1v1) ]
• Economy & Infrastructure                                          • Micro Unit Control
• Army Maneuvers & Positioning                                     • Flanking & Articulation
• Laws, Decrees & Diplomacy                                         • Hero Morale Anchoring

1. **Strategic Layer (Turn-Based Map):** Players and AI factions manage infrastructure, research political decrees, conduct trade or diplomacy, and move hero-led armies between map nodes.
2. **Tactical Layer (Real-Time 1v1):** When two hostile armies collide on the same node, a real-time battle instance triggers. Players manually direct micro-positioning, flanking maneuvers, spellcasting timings, and artillery bombardments.
3. **Hero Morale Anchor:** Armies cannot exist or move without a **Hero**. During battle, the Hero acts as a global morale anchor across the entire map. Eliminating or routing the enemy Hero triggers immediate severe panic across their remaining forces.
4. **Fair Play Rules (Symmetric AI):** AI-controlled bots follow identical rules, resource costs, cooldowns, and morale formulas as human players—no hidden cheats or artificial stat inflation.

---

## 🌋 The Dynamic Apocalypse

The endgame cataclysm is not a passive clock. It is driven entirely by faction agendas and high-tier legislative decrees.

* **Global Warnings:** As progress toward an apocalyptic project accelerates, world broadcasts alert all factions to the impending disaster.
* **Reactive Endgame:** Players cannot trigger every cataclysm directly; they must maneuver geopolitically to prevent opposing factions from completing their world-altering goals.
* **Survival Coalition:** Passing an Apocalyptic Law (e.g., Elves enacting *"Revive the Life Tree"*) triggers an automatic global ceasefire among all other factions, uniting them into a **World Survival Alliance** tasked with invading and destroying the instigator's capital.

---

## 🛡️ Factions & Asymmetric Mechanics

| Faction | Regime & Lore | Unique Strengths & Mechanics | Primary Strategic Resource |
| :--- | :--- | :--- | :--- |
| **Humans** | **Medieval Democracy**<br>*(Magical Emergency Powers)* | • **Presidential War Powers:** Instant decree passage during wartime.<br>• **Arcane Mastery:** Versatile hero spells & explosive Golems.<br>• **Fast Mobilization:** Rapid army training networks. | **Aether Crystals**<br>*(Plains Biome)* |
| **Elves** | **Technological Dictatorship**<br>*(Fallen Life Tree)* | • **Industrial Economy:** Massive Gold & Manpower output.<br>• **Hyper-Specialized Heroes:** Few, but devastating "Eternal Sinners".<br>• **Unbreakable Capital Defense:** Suicidal defense waves on home soil. | **Iron**<br>*(Mountain Biome)* |
| **Rats** | **Toxic Oligarchy**<br>*(Incurable Curse)* | • **Post-Battle Mutation:** Captures enemy survivors into rat stock.<br>• **Sub-Cities:** Subterranean colonies hidden under enemy nodes.<br>• **Swarm Doctrine:** Cheap massed units (vulnerable to AOE & hero loss). | **Mutagen**<br>*(Combat & Dilemmas)* |

---

## 💰 Resource & Economic Model

### Global Maintenance Resources
* **Gold:** Earned via tax and commerce; spent on infrastructure maintenance, unit upkeep, and diplomatic pacts.
* **Manpower:** Province-based population pool; regenerates per turn to supply standard battalion reserves.

### Faction-Specific Recruitment Resources
* **Humans (Aether Crystals):** Found exclusively in **Plains**. Powers mana-infused muskets, Golem cores, and Aether Beast cavalry.
* **Elves (Iron):** Mined exclusively in **Mountains**. Required for industrial plating, riflemen, howitzers, tanks, and zeppelins.
* **Rats (Mutagen):** Extracted through **Combat Victories** and moral dilemmas. Essential for prisoner transformation, toxic mortar shells, and giant abominations.

---

## 💻 Technical Architecture

The project leverages a dual-language setup within **Godot Engine** to optimize execution performance and development speed:

              +-----------------------------------+
              |         GODOT ENGINE 4.x          |
              +-----------------------------------+
                                |
      +-------------------------+-------------------------+
      |                                                   |
      v                                                   v
[ GDScript Layer ]                                 [ C# Core Layer ]
• Game State Flow                                  • Real-Time Combat Engine
• User Interface (UI/UX)                           • Pathfinding & Unit Micro
• World Map Turn Processing                        • Dynamic Morale Calculations
• Event Systems & Logic                            • AI Battle Decision Trees

---

## 📚 Wiki Directory

1. **01. Core Architecture & Developer Setup** — Engine configuration, repository structure, and build scripts.
2. **02. Tactical Combat Systems** — Detailed calculations for morale decay, hero leadership ranges, and unit rout mechanics.
3. **03. Strategic World Map & Laws** — Node navigation, diplomacy algorithms, and legislative systems.
4. **04. Faction Rosters & Balance** — Stat blocks, unit abilities, and hero skill trees for Humans, Elves, and Rats.
5. **05. Modding & Data Schemas** — JSON/Resource data structures for adding custom units and events.