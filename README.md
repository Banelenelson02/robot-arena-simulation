<div align="center">

# Robot Arena Simulation

<img src="https://capsule-render.vercel.app/api?type=waving&height=150&color=0:0d1117,100:2563eb&section=header&text=Robot%20Arena%20Simulation&fontColor=ffffff&fontSize=34" alt="Robot Arena Simulation banner" />

**A grid-based Java simulation exploring object-oriented software design.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven)
![JUnit](https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5)
![Status](https://img.shields.io/badge/Status-Phase%202-2563eb?style=for-the-badge)

[**Completion roadmap**](COMPLETION_PLAN.md)

</div>

---

## Overview

This console-based project models robots within a two-dimensional arena. Its purpose is to practice encapsulation, composition, responsibility separation and the foundations of polymorphism through a small Java simulation.

The current runner uses a hard-coded 10-column by 8-row arena, four robots and three simulation ticks. It demonstrates health changes, state rendering and arena management. It is not a networked game or an autonomous combat system.

## Features

- Create an arena with validated dimensions and robot positions.
- Register robots while rejecting duplicate IDs and out-of-bounds starting positions.
- Represent robot state and health, including damage and repair.
- Advance the simulation through ticks and remove destroyed robots.
- Render arena and robot status in the terminal.
- Exercise core behavior through JUnit tests.

## Architecture

```mermaid
flowchart TD
    A[SimulationRunner] --> B[Arena]
    A --> C[ArenaRenderer]
    A --> D[Robot]
    B -->|contains| D
    D --> E[Position]
    C -->|renders state| B
```
| Class | Responsibility |
| --- | --- |
| SimulationRunner | Creates the demo scenario and runs it |
| Arena | Maintains grid state, registration and ticks |
| Robot | Encapsulates robot identity and state |
| Position | Represents grid coordinates |
| ArenaRenderer | Displays arena and robot status |

## Tech stack

| Component | Technology |
| --- | --- |
| Language | Java 17 |
| Build | Maven |
| Tests | JUnit Jupiter 5.10.2 |
| Documentation | Javadoc |

## Quick start

Install JDK 17 and Maven, then from the repository root:

```bash
mvn clean test
mvn package
java -jar target/robot-arena-simulation-1.0-SNAPSHOT.jar
```
The JAR main class is configured in pom.xml. The runner prints the initial and final arena state and tick logs.

Generate API documentation:

```bash
mvn javadoc:javadoc
```
## Repository layout

```text
src/main/java/com/robotarena/
  SimulationRunner.java
  arena/
    Arena.java
    ArenaRenderer.java
    Position.java
  model/
    Robot.java
src/test/java/com/robotarena/
pom.xml
COMPLETION_PLAN.md
```
## Next steps

- [ ] Verify simulation messages and behavior are consistent with actual robot state.
- [ ] Extend deterministic tests for boundaries and invalid states.
- [ ] Remove tracked generated build output and ensure it is ignored.
- [ ] Add CI and a terminal demo recording.

[Completion plan](COMPLETION_PLAN.md) · [License](LICENSE)

The current demo does not implement the future configurable scenarios or polymorphic autonomous actions described in source comments. Tests have not been rerun for this README update.
