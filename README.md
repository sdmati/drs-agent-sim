# Urban Deposit Return System — Agent-Based Simulation

[![CI](https://github.com/sdmati/drs-agent-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/sdmati/drs-agent-sim/actions/workflows/ci.yml)
![Java 21+](https://img.shields.io/badge/Java-21%2B-ED8B00?logo=openjdk&logoColor=white)
![Gradle 9.5](https://img.shields.io/badge/Gradle-9.5-02303A?logo=gradle&logoColor=white)
![LibGDX 1.14](https://img.shields.io/badge/LibGDX-1.14-E74A45)
![JUnit 5](https://img.shields.io/badge/JUnit-5-25A162?logo=junit5&logoColor=white)

A discrete-time 2D multi-agent simulation modeling an urban Deposit Return System (*system kaucyjny*) on a tile map of Wrocław. Autonomous **Consumers** and **Collectors** interact with **Reverse-Vending Machines** (`BottleMachine`) and **Trash Bins** (`TrashBin`) to study infrastructure capacity, queue saturation, environmental littering, and cascading machine failures.

> **Full Technical Report (PL, 18 pages):** Complete UML diagrams, engineering post-mortem, and experimental charts are available in [docs/Symulacja_Agentowa_Dokumentacja_PL.pdf](./docs/Symulacja_Agentowa_Dokumentacja_PL.pdf).

---

## Key Engineering Highlights

- **A\* Pathfinding with Route Caching:** Agents navigate around obstacles (water, walls, buildings) using priority-queue A\* with a Manhattan distance heuristic (`WorldMap.pathFinder()`). Paths are computed once per target assignment and cached in `currentPath` rather than recalculated every tick, sustaining a smooth **60 FPS** with hundreds of active entities.
- **Finite State Machines (FSM) & Deadlock Prevention:**
  - `Consumer` transitions between idle wandering, target selection, navigation, deposit interaction, and **frustration-driven littering** (after 3 failed deposit attempts at full/broken infrastructure).
  - `Collector` searches LIFO `TrashBin` stacks for refundable bottles and uses a hysteresis flag (`shouldKeepEmptying`) plus per-agent node blacklists (`visitedTargets`) to eliminate oscillation (*yo-yo effect*) and deadlocks when machines saturate.
- **Load-Dependent Hardware Failures & Scheduled Maintenance:** Each bottle accepted by a `BottleMachine` increases its mechanical `stressLevel` (raising random breakdown probability) and decrements receipt `paperStock`. Scheduled municipal maintenance (`TimeManager`, Saturday 06:00) restores machines (`repair()`, `emptying()`, `paperRefill()`) and empties bins.
- **Decoupled Simulation Core & CSV Telemetry:** The simulation engine (`SimulationEngine`, `WorldMap`, `CsvStatsSaver`) is completely decoupled from the `LibGDX` rendering layer (`SimulationGame`), enabling headless **JUnit 5** testing in CI and automated CSV time-series exports for post-run capacity analysis.

---

## Architecture

### Class Hierarchy & Domain Model

```mermaid
classDiagram
    class SimulationEngine {
        -WorldMap map
        -TimeManager timeManager
        -CsvStatsSaver csvStatsSaver
        -boolean isPaused
        +update(float deltaTime)
        +togglePause()
    }

    class TimeManager {
        -long totalTicks
        -float speedMultiplier
        +update(float deltaTime) int
        +shouldAgentsMove() boolean
    }

    class CsvStatsSaver {
        +recordSnapshot(SimulationEngine engine)
        +saveToCsv(String path)
    }

    class WorldMap {
        -int width
        -int height
        -int litterAmount
        +isWalkable(int x, int y) boolean
        +pathFinder(Position start, Position goal) List~Position~
        +nearestTrashBin(Position from, List~Position~ blacklist) Position
        +nearestInteractable(Position from, List~Position~ blacklist) Position
    }

    class MapElement {
        <<interface>>
        +getPosition() Position
        +getType() ElementType
    }

    class Interactable {
        <<interface>>
        +canCollectBottle() boolean
        +addBottle(Bottle bottle) boolean
    }

    class Agent {
        <<abstract>>
        #Position position
        #int backpackCapacity
        #ArrayList~Bottle~ bottles
        #List~Position~ currentPath
        #ArrayList~Position~ visitedTargets
        +moveTowards(Position target, WorldMap map)
        +step(boolean movePhase, WorldMap map)*
    }

    class Consumer {
        -int frustrationLevel
        +step(boolean movePhase, WorldMap map)
    }

    class Collector {
        -boolean shouldKeepEmptying
        +step(boolean movePhase, WorldMap map)
    }

    class BottleMachine {
        -int capacity
        -int paperStock
        -int stressLevel
        -boolean isBroken
        +processDeposit(Agent agent)
        +repair()
        +emptying()
        +paperRefill()
    }

    class TrashBin {
        -Stack~Bottle~ bottles
        -int capacity
        +addBottle(Bottle bottle) boolean
        +takeBottle() Bottle
        +emptying()
    }

    class Bottle {
        -boolean refundable
        +isRefundable() boolean
    }

    SimulationEngine *-- WorldMap
    SimulationEngine *-- TimeManager
    SimulationEngine *-- CsvStatsSaver
    WorldMap o-- Agent
    WorldMap o-- BottleMachine
    WorldMap o-- TrashBin

    MapElement <|.. Agent
    MapElement <|.. BottleMachine
    MapElement <|.. TrashBin
    Interactable <|.. BottleMachine
    Interactable <|.. TrashBin

    Agent <|-- Consumer
    Agent <|-- Collector
    Agent o-- Bottle
    BottleMachine o-- Bottle
    TrashBin o-- Bottle
```

### Reverse-Vending Machine (`BottleMachine`) State Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> ProcessingDeposit : processDeposit
    ProcessingDeposit --> Broken : stress threshold fault
    ProcessingDeposit --> ResourceIssue : full or paperStock == 0
    ProcessingDeposit --> Ready : deposit accepted and paid

    Ready --> WeeklyMaintenance : Saturday 06_00
    ResourceIssue --> WeeklyMaintenance : Saturday 06_00
    Broken --> WeeklyMaintenance : Saturday 06_00
    WeeklyMaintenance --> Ready : repair, empty, refill paper
```

---

## Experimental Capacity & Bottleneck Analysis

Three simulation scenarios were evaluated using telemetry snapshots exported by `CsvStatsSaver` to test system stability over a 7-day virtual cycle (stop conditions: 7 days survived, total infrastructure saturation, >75% broken machines, or street litter exceeding 10% of total capacity):

| Scenario | Configuration (Machines / Bins / Consumers / Collectors) | Observed Behavior | Key Finding |
| :--- | :--- | :--- | :--- |
| **A — Equilibrium** | `50 / 50 / 20 / 20` | Stable 7-day cycle with predictable weekly peak and maintenance reset | 100 infrastructure nodes comfortably handle 40 active agents without cascading congestion. |
| **B — High-Density Littering** | `50 / 50 / 50 / 50` | Exponential growth in street littering (`>10%` failure threshold around ~4,000 ticks) | At 1:1:1:1 ratios, localized bin/machine saturation triggers a positive feedback loop of agent frustration. |
| **C — Bottleneck Cascade** | `8 / 50 / 50 / 50` | Rapid cascading machine breakdowns (`>75%` broken within ~1,000 ticks) | Under-provisioned reverse-vending machines act as the primary bottleneck; queue concentration spikes `stressLevel` and paralyzes the network. |

---

## Repository Structure

```text
drs-agent-sim/
├── .github/workflows/ci.yml   # GitHub Actions CI (JDK 21, Gradle, JUnit 5, JAR build)
├── core/                      # Decoupled simulation engine, A*, FSM agents, LibGDX UI & JUnit 5 tests
│   └── src/
│       ├── main/java/pl/butelkomat/simulation/
│       │   ├── agents/        # Agent, Consumer, Collector
│       │   ├── engine/        # SimulationEngine, TimeManager
│       │   ├── gui/           # SimulationGame (LibGDX 2D renderer & HUD)
│       │   ├── infrastructure/# BottleMachine, TrashBin, Interactable
│       │   ├── item/          # Bottle
│       │   ├── utils/         # DataLoader, CsvStatsSaver, LoggerService
│       │   └── world/         # WorldMap (A* pathfinder), Position, Zone, MapElement
│       └── test/java/         # Headless JUnit 5 unit tests
├── lwjgl3/                    # Desktop launcher & fat-JAR packaging
├── assets/                    # Wrocław ASCII map, entity configs, textures, UI skin
└── docs/                      # Full 18-page technical documentation (PDF, PL)
```

---

## Quick Start

### Prerequisites
- **JDK 21+** (project compiles cleanly to Java 21 bytecode via Gradle Wrapper — no separate Gradle install required)

### Run Unit Tests
```bash
./gradlew test
```

### Launch the 2D Desktop Simulation (LibGDX)
```bash
./gradlew lwjgl3:run
```

### Build Runnable Fat JAR
```bash
./gradlew lwjgl3:jar
# Output: lwjgl3/build/libs/drs-agent-sim-1.0.0.jar
```

---

## Authors & Context

Developed as an Object-Oriented Programming course project in **Teleinformatics** at **Wrocław University of Science and Technology (Politechnika Wrocławska)**:
- **Mateusz Siudy** ([@sdmati](https://github.com/sdmati))
- **Adam Rzepecki**
- **Wiktor Całus**

Forked from `Bepasio/symulacja_agentowa` and refactored with Java 21 build standardization, repository hygiene, and GitHub Actions CI.
