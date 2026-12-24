# Bros || Crush

A 2D action-platformer game built with **Java 11**, **libGDX 1.13.0**, and **Box2D**. Battle through 4 Tiled maps filled with enemies, traps, chests, and a final boss fight leading to two story endings (*Bros* or *Crush*).

**[Watch Demo Video on YouTube](https://youtu.be/_yIsIZmzkaY?si=Oo7Q2V0iPWRNlICT)**

---

## Features

- **4 Playable Levels** (`FirstMapScreen` – `FourthMapScreen`) with custom Tiled (`.tmx`) maps and story intro screens.
- **Box2D Physics & Combat**: melee and ranged attacks (`SwordSensor`, `Arrow`, `FireBall`), traps, portals, collectibles (`Potion`, `Book`, `Chest`), and a `bigMode` power-up.
- **Enemy Variety & Boss Battle**: `Goblin`, `Orc`, `Mushroom`, `Skeleton`, `FlyEnemy`, and the final `Boss` fight.
- **Dual Story Endings**: choose between the *Bros* and *Crush* endings (`EndGameChoiceCanvas`, `BrosStoryCanvas`, `CrushStoryCanvas`).
- **UI & Audio**: Scene2D menu, level selector, guide and description screens, health/energy bars, background music, and sound effects.

---

## Controls

| Key | Action |
|---|---|
| `A` / `D` | Move left / right |
| `W` | Jump |
| `J` | Attack 1 |
| `K` | Attack 2 |
| `L` | Attack 3 |
| `O` | Trigger `bigMode` |

---

## Project Structure

```text
bros-crush-platformer/
├── core/        # Shared game logic (Java + libGDX + Box2D)
│   └── src/main/java/com/projectoop/game/
│       ├── manager/   # GameManager, ScreenManager, Singleton
│       ├── screens/   # Map screens (Level 1 – Level 4)
│       ├── scences/   # HUD health & energy bars
│       ├── sprites/   # Knight, enemies, boss, items, traps, weapons
│       ├── tools/     # AudioManager, B2WorldCreator, WorldContactListener
│       └── ui/        # Menus, story screens, descriptions, endings
├── lwjgl3/      # Desktop launcher (LWJGL3) & packaging config
├── assets/      # Sprites, Tiled maps (.tmx/.tsx), audio, backgrounds, UI
├── skin/        # Scene2D UI skin referenced at runtime (`skin/uiskin.json`)
├── build.gradle
└── settings.gradle
```

---

## Getting Started

### Prerequisites
- **JDK 11+**

### Run Desktop Game
```bash
# Windows
.\gradlew.bat lwjgl3:run

# macOS / Linux
./gradlew lwjgl3:run
```

> **Note:** On macOS, `-XstartOnFirstThread` is configured automatically in `lwjgl3/build.gradle`.
> If running directly from an IDE, set the working directory appropriately so `skin/uiskin.json` and `assets/` resources resolve cleanly.

### Build Runnable JAR
```bash
./gradlew lwjgl3:jar
```
The output JAR is generated under `lwjgl3/build/libs/`.

---

## Tech Stack

- **Language**: Java 11
- **Engine**: libGDX 1.13.0 (`gdx`, `gdx-backend-lwjgl3`, `gdx-freetype`)
- **Physics**: Box2D (`gdx-box2d`)
- **Maps**: Tiled (`.tmx` / `.tsx`)
- **Build Tool**: Gradle

---

## Team Members

- **Ho Minh Dung**
- **Le Duc Chinh**
- **Nguyen Quang Duc**
- **Nguyen Ba Duc Anh**
- **Tran Gia Dinh**
