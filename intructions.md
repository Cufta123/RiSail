# Sailing Simulation – Complete Project Guide

---

## TECH STACK

- **Language:** Java 17+ (LTS)
- **GUI:** JavaFX 21 (use Canvas for rendering)
- **Build Tool:** Maven (easier setup with JavaFX)
- **Testing:** JUnit 5 + Mockito
- **IDE:** IntelliJ IDEA (install PlantUML plugin for UML diagrams)
- **Version Control:** Git + GitHub
- **Diagramming:** PlantUML (integrates with IntelliJ)

---

## PROJECT STRUCTURE

```
hr.uni.sailing/
├── model/
│   ├── Boat.java                  (abstract base class)
│   ├── Melges24.java              (concrete boat - extends Boat)
│   ├── Laser.java                 (concrete boat - extends Boat)
│   ├── BoatState.java             (position, heading, speed, heel)
│   ├── PointOfSail.java           (enum: IN_IRONS, CLOSE_HAULED, BEAM_REACH, BROAD_REACH, RUNNING)
│   ├── Mark.java                  (race mark position and rounding side)
│   └── Course.java                (defines windward-leeward course with marks)
│
├── math/
│   ├── Vector2D.java              (immutable 2D vector with all operations)
│   └── MathUtils.java             (angle normalization, interpolation helpers)
│
├── physics/
│   ├── PhysicsEngine.java         (updates boat position each tick)
│   ├── PolarDiagram.java          (interface)
│   ├── Melges24Polar.java         (Melges 24 speed data, implements PolarDiagram)
│   ├── LaserPolar.java            (Laser/ILCA speed data, implements PolarDiagram)
│   └── ApparentWindCalculator.java (calculates apparent wind from true wind + boat speed)
│
├── wind/
│   ├── WindSystem.java            (generates wind, notifies listeners)
│   ├── WindListener.java          (interface - Observer pattern)
│   ├── WindData.java              (immutable: direction, speed, gust)
│   ├── WindShift.java             (models oscillating shifts)
│   └── GustGenerator.java        (creates gusts with position, size, intensity)
│
├── state/
│   ├── SailingState.java          (interface - State pattern)
│   ├── SailingNormal.java         (normal sailing state)
│   ├── TackingState.java          (boat is in the middle of a tack)
│   ├── JibingState.java           (boat is in the middle of a jibe)
│   ├── InIronsState.java          (stuck head to wind)
│   └── CapsizedState.java         (only for Laser/dinghy types)
│
├── command/
│   ├── Command.java               (interface)
│   ├── HelmCommand.java           (change heading - steer left/right)
│   ├── TrimCommand.java           (trim sails in/out)
│   └── InputHandler.java          (maps keyboard input to Command objects)
│
├── strategy/
│   ├── SailingStrategy.java       (interface - Strategy pattern)
│   ├── BasicAI.java               (follows laylines, rounds marks)
│   ├── TacticalAI.java            (covers opponent, exploits wind shifts)
│   └── VMGCalculator.java         (calculates optimal VMG angle)
│
├── race/
│   ├── Race.java                  (manages race lifecycle)
│   ├── RaceState.java             (enum: COUNTDOWN, STARTED, FINISHED)
│   ├── StartSequence.java         (5-4-1-0 minute countdown)
│   ├── RaceResult.java            (finishing times, positions)
│   └── RightOfWayEngine.java      (port/starboard, windward/leeward rules)
│
├── controller/
│   ├── GameController.java        (main orchestrator, connects everything)
│   └── GameLoop.java              (extends AnimationTimer, fixed timestep)
│
├── view/
│   ├── MainApp.java               (JavaFX Application entry point)
│   ├── RaceView.java              (Canvas rendering - top-down view)
│   ├── BoatRenderer.java          (draws boat shape, sail, wake)
│   ├── CourseRenderer.java        (draws marks, laylines, start/finish)
│   ├── WindRenderer.java          (draws wind arrows/particles on water)
│   └── HUDRenderer.java          (speed, VMG, heading, wind angle, timer)
│
└── util/
    ├── Config.java                (game settings, constants)
    └── PolarDataLoader.java       (loads polar data from CSV/resource file)
```

---

## MELGES 24 POLAR DATA

Melges 24 polar data is publicly available. Store it as a CSV resource file.
Format: rows = true wind speed (TWS in knots), columns = true wind angle (TWA in degrees).
Values = boat speed in knots.

```
melges24_polar.csv

TWA_TWS,6,8,10,12,14,16,20,25
38,3.2,4.0,4.6,4.8,4.9,4.9,5.0,5.0
45,5.0,5.7,5.8,6.0,6.2,6.3,6.3,6.3
60,5.5,6.3,6.8,7.1,7.3,7.4,7.7,8.0
90,5.8,6.6,7.1,7.9,8.8,9.3,11.0,13.0
110,5.9,6.8,7.8,8.4,9.5,11.0,14.5,17.0
120,5.8,6.7,7.7,8.8,11.0,13.0,16.5,19.0
135,5.2,6.3,7.0,8.5,12.5,14.5,18.0,21.0
150,4.4,5.5,6.3,7.5,11.0,13.5,16.5,19.5
165,3.5,4.5,5.2,6.2,8.5,10.0,12.0,14.0
```

Note: These are approximate values based on available Melges 24 performance data.
You will need to bilinearly interpolate between rows and columns to get speed
for any given TWA/TWS combination.

For Laser/ILCA backup, the same format applies but with slower speeds
and capsizing possible above ~18 knots TWS.

---

## OOP CONCEPTS MAP

```
ENCAPSULATION:
- Vector2D: immutable, all fields private, operations return new instances
- BoatState: private fields, getters only, updated through PhysicsEngine
- WindData: immutable data carrier

INHERITANCE:
- Boat (abstract) -> Melges24, Laser
- SailingState (interface) -> SailingNormal, TackingState, JibingState, InIronsState, CapsizedState
- PolarDiagram (interface) -> Melges24Polar, LaserPolar

POLYMORPHISM:
- PhysicsEngine works with any Boat subclass through base class reference
- SailingStrategy interface allows swapping AI behaviors at runtime
- WindListener interface - any object can listen to wind changes
- Command interface - all user actions handled uniformly

ABSTRACTION:
- PolarDiagram interface hides how speed data is stored/interpolated
- SailingState interface hides transition logic between states
- Command interface hides what each command actually does

INTERFACES:
- WindListener (Observer pattern)
- SailingState (State pattern)
- SailingStrategy (Strategy pattern)
- Command (Command pattern)
- PolarDiagram (abstraction of speed data)
```

---

## DESIGN PATTERNS

```
1. OBSERVER PATTERN
   - Subject: WindSystem
   - Observer: WindListener interface
   - Concrete Observers: every Boat, HUDRenderer, WindRenderer
   - When wind changes (direction, speed, gust), WindSystem calls
     windChanged(WindData data) on all registered listeners.

2. STATE PATTERN
   - Context: Boat holds a reference to current SailingState
   - States: SailingNormal, TackingState, JibingState, InIronsState, CapsizedState
   - Each state defines:
     - how the boat responds to helm input
     - how physics are applied (e.g., during tack the boat slows down)
     - when to transition to the next state
   - Example: in TackingState, boat rotates through the wind,
     speed drops, and when it exits the tack zone it transitions
     to SailingNormal on the new tack.

3. STRATEGY PATTERN
   - Context: AI-controlled Boat has a SailingStrategy reference
   - Strategies: BasicAI (follow laylines), TacticalAI (cover opponent)
   - Strategy decides: when to tack, what heading to steer,
     when to round marks, how to start.
   - Can be swapped at runtime (e.g., TacticalAI switches to
     BasicAI when far ahead).

4. COMMAND PATTERN
   - Commands: HelmCommand (steer), TrimCommand (sail trim)
   - InputHandler maps KeyEvent -> Command
   - GameController executes commands each frame
   - Benefit: decouples input from action, easy to extend with
     new controls, AI uses same Command interface as player.

5. FACTORY METHOD (optional)
   - BoatFactory.create("melges24") returns configured Melges24
     with correct polar diagram, dimensions, and properties.
```

---

## KEY CLASSES – RESPONSIBILITIES

```
Vector2D:
- Fields: final double x, y
- Methods: add, subtract, multiply, magnitude, normalize, rotate,
  dotProduct, angleBetween, distanceTo
- IMMUTABLE: all methods return new Vector2D

Boat (abstract):
- Fields: BoatState state, SailingState currentSailingState,
  PolarDiagram polar
- Abstract methods: getMaxHeel(), canCapsize(), getTackDuration()
- Implements WindListener
- Delegates behavior to current SailingState

PhysicsEngine:
- Input: Boat, WindData, double deltaTime
- Calculates: true wind angle relative to boat heading
- Looks up target speed from PolarDiagram
- Applies acceleration/deceleration toward target speed
- Updates boat position based on heading and current speed
- Does NOT know about rendering

WindSystem:
- Maintains base wind direction and speed
- Generates oscillating shifts (sinusoidal pattern, configurable period)
- Generates random gusts (position, radius, intensity, duration)
- Runs on game loop tick (not separate thread unless required)
- Notifies all WindListeners on every update

GameController:
- Owns: WindSystem, PhysicsEngine, List<Boat>, Course, Race
- Each frame:
  1. WindSystem.update(deltaTime)
  2. For each boat: process commands, update sailing state
  3. PhysicsEngine.update(boat, wind, deltaTime)
  4. Check mark roundings, race state
  5. Pass data to view for rendering

GameLoop (extends AnimationTimer):
- Fixed timestep: 60 updates per second
- Calls GameController.update() each tick
- Calls RaceView.render() each frame
- Handles deltaTime calculation
```

---

## PHYSICS MODEL (SIMPLIFIED)

```
Each tick (deltaTime):

1. Get current wind: TWS (true wind speed), TWD (true wind direction)

2. Calculate TWA (true wind angle) relative to boat heading:
   TWA = normalize(TWD - boatHeading)
   Use absolute value for polar lookup (symmetric)

3. Look up target boat speed from PolarDiagram:
   targetSpeed = polar.getSpeed(abs(TWA), TWS)
   Use bilinear interpolation between known data points

4. Apply acceleration model:
   Boat does not instantly reach target speed.
   acceleration = (targetSpeed - currentSpeed) * accelerationFactor
   currentSpeed += acceleration * deltaTime
   accelerationFactor: ~0.3 for Melges 24 (heavier), ~0.5 for Laser (lighter)

5. Apply sailing state modifiers:
   - TackingState: speed *= 0.6 (speed loss during tack)
   - InIronsState: speed *= 0.1 (nearly stopped)
   - CapsizedState: speed = 0

6. Update position:
   velocityX = currentSpeed * sin(boatHeading)
   velocityY = currentSpeed * -cos(boatHeading)  (screen Y is inverted)
   position = position.add(new Vector2D(velocityX, velocityY) * deltaTime)

7. Apparent wind (for display and sail trim):
   AWS = vectorAdd(trueWindVector, -boatVelocityVector)
   AWA = angle of apparent wind relative to boat heading
```

---

## WINDWARD-LEEWARD COURSE

```
Course layout:

     [Windward Mark]          Wind direction: blowing FROM top to bottom
           |                  (TWD = 180 degrees, i.e., north wind blowing south)
           |
           |  (upwind leg - must tack)
           |
   [Start/Finish Line]
           |
           |  (downwind leg - must jibe)
           |
     [Leeward Mark]

Typical setup:
- Start line: perpendicular to wind, ~100m wide
- Windward mark: directly upwind, ~500m from start
- Leeward mark: directly downwind, ~500m from start
- Race: Start -> Windward -> Leeward -> Windward -> Finish

Mark rounding:
- Windward mark: round to port (leave mark to port)
- Leeward mark: round to port
- Check if boat has crossed the "gate" around each mark
  using vector cross product to determine side
```

---

## GAME LOOP ARCHITECTURE

```
MainApp.start():
  1. Create WindSystem(baseTWD=180, baseTWS=12)
  2. Create Course(windwardDistance=500, leewardDistance=500)
  3. Create player Boat (Melges24)
  4. Create AI Boat(s) with SailingStrategy
  5. Register all boats as WindListeners
  6. Create PhysicsEngine
  7. Create GameController(wind, physics, boats, course)
  8. Create RaceView(canvas)
  9. Create GameLoop(controller, view)
  10. GameLoop.start()

GameLoop.handle(long now):
  deltaTime = (now - lastTime) / 1_000_000_000.0
  if (deltaTime >= 1.0/60.0):
    controller.update(deltaTime)
    view.render(controller.getGameState())
    lastTime = now
```

---

## KEYBOARD CONTROLS

```
A / LEFT ARROW  = steer left (helm to port)
D / RIGHT ARROW = steer right (helm to starboard)
W / UP ARROW    = trim sails in (pull tighter)
S / DOWN ARROW  = trim sails out (ease)
SPACE           = quick tack (initiate tack maneuver)
ENTER           = quick jibe (initiate jibe maneuver)
ESC             = pause menu
```

---

## HUD DISPLAY

```
Top-left corner:
  Speed: 6.8 kn
  VMG:   5.2 kn
  Heading: 045°

Top-right corner:
  TWD: 182°
  TWS: 12.4 kn
  TWA: 43°

Bottom-center:
  Race: Leg 1/4 | Next Mark: Windward | Distance: 234m

Top-center (during start sequence):
  START IN: 3:24
```

---

## TIMELINE (12 WEEKS)

```
WEEK 1-2: Foundation
  - Set up Maven project with JavaFX dependency
  - Implement Vector2D (fully tested with JUnit)
  - Implement MathUtils
  - Implement WindData (immutable)
  - Implement PolarDiagram interface + Melges24Polar with CSV loading
  - Write unit tests for interpolation

WEEK 3-4: Core Model
  - Implement Boat abstract class + Melges24
  - Implement BoatState
  - Implement PointOfSail enum
  - Implement PhysicsEngine (simplified - no states yet)
  - Implement Course + Mark classes
  - Test: boat moves correctly given wind input

WEEK 5-6: State + Wind
  - Implement SailingState interface + all concrete states
  - Wire State pattern into Boat
  - Implement WindSystem with WindListener (Observer pattern)
  - Implement WindShift (oscillating shifts)
  - Test: boat tacks correctly, wind shifts work

WEEK 7-8: JavaFX GUI
  - Implement MainApp, GameLoop
  - Implement RaceView with Canvas
  - Implement BoatRenderer, CourseRenderer
  - Implement InputHandler + Command pattern
  - Implement HUDRenderer
  - Goal: playable single-player sailing

WEEK 9-10: Race + AI
  - Implement Race, StartSequence, RaceState
  - Implement mark rounding detection
  - Implement SailingStrategy interface + BasicAI
  - Add AI opponent to race
  - Implement RightOfWayEngine (if time)

WEEK 11-12: Polish + Documentation
  - Wind visualization (arrows on water)
  - Gust system (GustGenerator)
  - TacticalAI (if time)
  - Laser boat class as second option (if time)
  - UML class diagram (PlantUML)
  - JavaDoc all public methods
  - README with screenshots
  - Final testing and bug fixes
```

---

## MAVEN POM.XML DEPENDENCIES

```
Java: 17
JavaFX version: 21

Dependencies:
  - org.openjfx:javafx-controls:21
  - org.openjfx:javafx-graphics:21
  - org.junit.jupiter:junit-jupiter:5.10.2 (test scope)
  - org.mockito:mockito-core:5.11.0 (test scope)

Plugins:
  - org.openjfx:javafx-maven-plugin:0.0.8
  - maven-compiler-plugin (source/target 17)
```

---

## THINGS THAT WILL GO WRONG (AND HOW TO FIX THEM)

```
1. JavaFX setup with Maven
   - Use the Gluon JavaFX Maven archetype to avoid setup hell
   - Or: mvn archetype:generate -DarchetypeGroupId=org.openjfx

2. Angle math bugs (GUARANTEED to happen)
   - Always normalize angles to 0-360 or -180 to 180
   - Write a normalizeAngle() utility method FIRST
   - Test edge cases: 359 + 5 = 4, not 364

3. Screen coordinates vs. sailing coordinates
   - Screen: Y increases downward
   - Sailing: North is up, angles clockwise from north
   - Handle this in ONE place (the renderer), nowhere else

4. Boat overshooting during tack
   - Use fixed timestep (1/60s), not variable
   - Clamp heading changes per frame

5. Polar interpolation returning NaN or negative
   - Clamp TWA to 0-180 range before lookup
   - Clamp TWS to your data range (6-20 for Melges 24)
   - Return 0 for TWA < minimum beating angle (~30 degrees)

6. AI getting stuck
   - Add a "stuck" detection: if speed < 0.5 for 3 seconds, force tack
   - Keep AI simple first, add intelligence later
```

---

## GIT WORKFLOW

```
Main branch: main (always working)
Feature branches:
  feature/vector2d
  feature/polar-diagram
  feature/boat-model
  feature/physics-engine
  feature/wind-system
  feature/javafx-setup
  feature/rendering
  feature/input-commands
  feature/race-system
  feature/ai-opponent

Commit often. Each class = at least one commit.
Each working feature = merge to main.
```

---

Sretno s projektom! Ako zapneš na nečemu specifičnom (npr. bilinearna interpolacija polara, state machine tranzicije, JavaFX Canvas rendering), slobodno pitaj. 🚀