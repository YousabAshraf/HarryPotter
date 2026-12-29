# Stick Fight: Hogwarts (Harry Potter Arena Game)

> 🏆 **4th Place Winner** — First-Year Software Engineering Project Competition, Faculty of Computer and Information Science (Ain Shams University).

A fast-paced **two-player local arena fighting game** built in **C++** and **SFML 2.6**, inspired by the wizarding world of Hogwarts. Two players face off across unlimited or configurable rounds of escalating difficulty, collecting magical spells, navigating dynamic map hazards, and outlasting their opponent.

<p align="center">
  <img src="ConsoleApplication1/menu%20main.jpg" alt="Stick Fight Hogwarts Main Menu" width="48%" />
  <img src="ConsoleApplication1/instructions.png" alt="Game Controls and Instructions" width="48%" />
</p>

---

## Gameplay Overview

1. **Main Menu:** Jump straight into battle (`START`), review controls & mechanics (`INSTRUCTIONS`), view team credits (`DESIGNERS`), or exit.
2. **Match Setup:** Enter custom player names, select characters, pick arena difficulty, and choose the number of rounds (1, 3, 5, or unlimited).
3. **Combat & Spells:** Collect spawned spells across the arena to attack, immobilize, or defend against your opponent.
4. **Dynamic Rounds & Scoring:** Survive both your rival's spells and environmental hazards; scores are tallied at the end of all rounds to crown the winner.

---

## Spells & Abilities

| Spell | Effect |
| :--- | :--- |
| **Fireball** | Launches a projectile dealing 1 point of damage on impact |
| **Freeze** | Temporarily slows down your opponent's movement |
| **Net** | Immobilizes the opponent for several seconds |
| **Shield** | Absorbs one incoming hit before disappearing |
| **Speed Boost** | Grants a temporary burst of movement speed for dodging or rushing |
| **Lava Hazard** | Randomly erupts on map blocks, removing one health bar on contact |

---

## Arenas & Difficulty Levels

### Classic Arenas (Balanced Platforming)
1. **Snowy** — Open multi-platform winter arena with spell gates.
2. **Library** — Hogwarts-themed multi-level platform layout.
3. **Mapp** — Classic tactical block layout focused on spell duels.

### Challenging Arenas (Environmental Hazards)
4. **Space** — Collect spells falling from a spaceship while dodging lethal meteorites.
5. **Lava** — Dodge dragons, navigate moving platforms, and avoid falling into molten lava.
6. **Halloween** — Survive a haunted forest while evading fast-moving bats across three spell platforms.

---

## Tech Stack

- **Language:** C++
- **Multimedia & Graphics:** SFML 2.6.1 (`sfml-graphics`, `sfml-window`, `sfml-system`, `sfml-audio`)
- **IDE / Build:** Visual Studio (`SFML Template.sln`)

---

## Running Locally (Windows / Visual Studio)

1. Clone the repository:
   ```bash
   git clone https://github.com/YousabAshraf/HarryPotter.git
   ```
2. Open `SFML Template.sln` in **Visual Studio** (C++ Desktop Development workload).
3. Select the **x64** (or project-configured) platform and press **F5** to build and play.
   *(Required SFML 2.6.1 headers, libraries, and runtime DLLs are bundled under `ConsoleApplication1/`.)*
