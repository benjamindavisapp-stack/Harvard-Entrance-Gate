# Gate controller flowchart

Logic for the entrance gate: one ESP32 at the gate runs the motor, two ESP32 room modules can open it, and a Raspberry Pi hub keeps the schedule and the log. Diagrams use Mermaid, which GitHub draws automatically.

## System: One ESP32 at the gate makes every decision

The gate controller ESP32 reads the switches and sensors, keeps the clock and schedule, and drives the motor. The room modules and the Raspberry Pi only send requests and show what the gate reports.

Everything talks over ESP-NOW, the same radio link you range-tested. The Pi reaches it through a second ESP32 plugged in by USB.

The schedule and clock live on the gate, so the gate keeps working if the Pi or the building Wi-Fi is down.

```mermaid
flowchart LR
  subgraph BLD["Building"]
    R1["Room module 1 (ESP32)<br/>OPEN + SILENCE buttons<br/>status LEDs, buzzer"]
    R2["Room module 2 (ESP32)<br/>same as room 1"]
    HUB["Raspberry Pi hub<br/>web page: schedule, status, log<br/>internet time"]
    BR["Bridge ESP32<br/>plugged into the Pi by USB"]
    HUB --- BR
  end
  subgraph GATE["At the gate"]
    GC["Gate controller (ESP32)<br/>makes every gate decision"]
    M["Motor driver + gate motor"]
    LS["Limit switches<br/>OPEN and CLOSED"]
    VS["Vehicle sensors<br/>A street side, B inside"]
    KS["Key switch<br/>AUTO, OPEN, HOLD, MANUAL"]
    CLK["DS3231 clock module"]
    BEA["Flashing beacon"]
    PWR["Solar panel, charger,<br/>battery, INA219"]
  end
  R1 <-->|"ESP-NOW radio"| GC
  R2 <-->|"ESP-NOW radio"| GC
  BR <-->|"ESP-NOW radio"| GC
  GC --> M
  LS --> GC
  VS --> GC
  KS --> GC
  CLK --> GC
  GC --> BEA
  PWR --> GC
```

## Main loop: The gate checks everything 50 times a second

Each pass reads every input, runs the safety checks first, then decides whether the gate should be open.

The key switch outranks everything else. In AUTO, the open hours outrank the buttons, and the buttons outrank auto-close.

A low battery only sends a warning. The gate keeps running normally.

```mermaid
flowchart TD
  S(["Power on"]) --> B1["Load schedule and settings from flash"]
  B1 --> B2["Read clock, limit switches, sensors"]
  B2 --> B3{"Is a limit switch pressed?<br/>(gate position known)"}
  B3 -->|"yes"| L0
  B3 -->|"no"| B4["Close slowly until the CLOSED limit<br/>(stops for cars like any close)"]
  B4 --> L0
  L0["Main loop, every 20 ms"] --> L1["Read inputs: limit switches, sensors A and B,<br/>key switch, clock, battery, radio messages"]
  L1 --> L2["Safety checks and motor control<br/>(see Gate motion)"]
  L2 --> L3["Track cars<br/>(see Entry or exit)"]
  L3 --> K{"Key switch position?"}
  K -->|"MANUAL"| MAN["Ignore schedule and room buttons<br/>each key turn: open, stop, close, stop<br/>exit alarm off"]
  K -->|"HOLD OPEN"| HOLD["Open and stay open<br/>exit alarm off"]
  K -->|"AUTO"| A1{"Inside a scheduled<br/>open hour?"}
  A1 -->|"yes"| A2["Open and stay open<br/>until the hour ends"]
  A1 -->|"no"| A3{"Open request?<br/>room button, or key turned to OPEN"}
  A3 -->|"yes"| A4["Open (or restart the close countdown)<br/>key turn also allows one exit with no alarm"]
  A3 -->|"no"| A5{"Gate open, path clear and<br/>ready to close?"}
  A5 -->|"yes: car passed 5 s ago,<br/>2 min with no car,<br/>or open hour just ended"| A6["Close"]
  A5 -->|"no"| P
  MAN --> P
  HOLD --> P
  A2 --> P
  A4 --> P
  A6 --> P
  P{"Battery below<br/>low level?"} -->|"yes"| PW["Warn rooms and hub<br/>(at most every 30 min), keep working"]
  P -->|"no"| HB
  PW --> HB["Every 2 s: send status to rooms and hub<br/>position, mode, battery, time"]
  HB --> L0
```

## Gate motion: The motor only stops at a limit switch, and closing always gives way to a car

The motor runs until its limit switch is pressed. If no limit switch arrives within 30 s, something is jammed or broken, so the motor stops and the gate reports a fault.

While closing, a car at either sensor (or any new open request) stops the motor, waits 0.5 s and opens the gate again.

The beacon flashes slowly whenever the gate is moving, and fast for an exit alarm.

```mermaid
stateDiagram-v2
  [*] --> CLOSED
  CLOSED --> OPENING : open command
  OPENING --> OPEN : OPEN limit switch pressed
  OPEN --> CLOSING : close command and path clear
  CLOSING --> CLOSED : CLOSED limit switch pressed
  CLOSING --> OPENING : car at sensor A or B, or new open request
  OPENING --> STOPPED : key turn in MANUAL
  CLOSING --> STOPPED : key turn in MANUAL
  STOPPED --> CLOSING : key turn, was opening, path clear
  STOPPED --> OPENING : key turn, was closing
  OPENING --> FAULT : no limit switch after 30 s
  CLOSING --> FAULT : no limit switch after 30 s
  FAULT --> STOPPED : key to MANUAL, gate checked
```

## Entry or exit: Two sensors tell an entry from an exit

Sensor A is on the street side, sensor B inside. A car that blocks A, then B is coming in. B, then A means it is going out.

This is an entrance, so any exit raises the alarm, unless the key switch allowed it (one exit after a key turn to OPEN, or any exit in HOLD OPEN or MANUAL).

While either sensor is blocked, the gate counts as having a car in its path, so it will not start closing.

```mermaid
flowchart TD
  I["IDLE: both sensors clear"] --> Q{"Which sensor is<br/>blocked first?"}
  Q -->|"A (street side)"| E1["Car coming IN"]
  Q -->|"B (inside)"| X1["Car going OUT"]
  E1 --> E2{"Reaches B?"}
  E2 -->|"yes, then both clear"| E3["ENTRY: log it,<br/>start 5 s close countdown"]
  E2 -->|"no, A clears"| E4["Turned back: log only"]
  X1 --> X2{"Reaches A?"}
  X2 -->|"yes, then both clear"| X3["EXIT detected"]
  X2 -->|"no, B clears"| E4
  X3 --> X4{"Exit allowed?<br/>key OPEN turn just used,<br/>or HOLD OPEN, or MANUAL"}
  X4 -->|"yes"| X5["Log allowed exit,<br/>use up the one-exit permission"]
  X4 -->|"no"| X6["EXIT ALARM<br/>beacon fast-flashes 30 s<br/>alert both rooms and hub<br/>log the time"]
  E3 --> I
  E4 --> I
  X5 --> I
  X6 --> I
```

## Room modules: Room modules ask, beep and show status

Each room has an OPEN button, a SILENCE button, status LEDs and a buzzer.

Every request waits for the gate to confirm it, so you know a press got through. If the gate goes quiet for 10 s, the module shows that the link is lost.

An exit alarm sounds for 10 s. The red LED keeps flashing until someone presses SILENCE, and the hub logs which room did.

```mermaid
flowchart TD
  S(["Power on"]) --> S1["Start ESP-NOW,<br/>LEDs blink 'no link' until gate heard"]
  S1 --> L["Loop"]
  L --> Q1{"OPEN button pressed?"}
  Q1 -->|"yes"| O1["Send OPEN request to gate"]
  O1 --> O2{"Gate replied<br/>within 0.3 s?"}
  O2 -->|"yes"| O3["Short beep"]
  O2 -->|"no after 5 tries"| O4["Error beep,<br/>blink 'no link'"]
  Q1 -->|"no"| Q2
  O3 --> Q2
  O4 --> Q2
  Q2{"Message from gate?"} -->|"status"| T1["Update LEDs: green closed,<br/>amber moving, blue open, red fault"]
  Q2 -->|"exit alarm"| T2["Red LED flashing + buzzer 10 s,<br/>LED flashes until SILENCE"]
  Q2 -->|"low battery"| T3["Amber LED double-blinks<br/>until battery recovers"]
  Q2 -->|"none"| Q3
  T1 --> Q3
  T2 --> Q3
  T3 --> Q3
  Q3{"SILENCE pressed?"} -->|"yes"| SL["Stop alarm, tell hub<br/>which room acknowledged"]
  Q3 -->|"no"| Q4
  SL --> Q4
  Q4{"No status from gate<br/>for 10 s?"} -->|"yes"| NL["Blink 'no link'"]
  Q4 -->|"no"| L
  NL --> L
```

## Raspberry Pi hub: The Pi keeps the schedule and the log, not the safety

The Pi serves a web page for changing the open hours, seeing the gate live, and reading the event log.

It sends schedule changes to the gate and only shows them as saved once the gate confirms. Once a day it corrects the gate clock from internet time.

Nothing the Pi does can make the gate unsafe. The gate still applies its own rules to everything.

```mermaid
flowchart TD
  S(["Pi boots"]) --> S1["Start web page and event log,<br/>open USB link to bridge ESP32"]
  S1 --> L["Loop"]
  L --> Q1{"Message from gate?"}
  Q1 -->|"status"| A1["Update live page"]
  Q1 -->|"event: opened, closed, entry,<br/>exit alarm, fault, low battery"| A2["Save to event log with time"]
  Q1 -->|"none"| Q2
  A1 --> Q2
  A2 --> Q2
  Q2{"Schedule changed<br/>on web page?"} -->|"yes"| B1["Check the times are valid"]
  B1 --> B2["Send schedule to gate"]
  B2 --> B3{"Gate saved it?"}
  B3 -->|"yes"| B4["Page shows 'saved on gate'"]
  B3 -->|"no"| B5["Page shows 'not delivered', retry"]
  Q2 -->|"no"| Q3
  B4 --> Q3
  B5 --> Q3
  Q3{"Once a day: internet<br/>time available?"} -->|"yes"| C1["Send correct time to gate clock"]
  Q3 -->|"no"| Q4
  C1 --> Q4
  Q4{"Gate silent for 30 s?"} -->|"yes"| D1["Page shows 'gate offline'"]
  Q4 -->|"no"| L
  D1 --> L
```

## Radio messages

| Message | From | To | What it carries |
|---|---|---|---|
| OPEN request | Room module | Gate | Button pressed. Gate replies with ACK. |
| STATUS | Gate | Rooms, hub | Every 2 s: position, mode, battery, time. |
| EVENT | Gate | Rooms, hub | Opened, closed, entry, exit alarm, fault, low battery. |
| SILENCED | Room module | Hub | Who acknowledged an exit alarm. |
| SET SCHEDULE | Hub | Gate | New open hours. Gate saves to flash and replies. |
| SET TIME | Hub | Gate | Daily clock correction from internet time. |

## Gate controller inputs and outputs

| Part | Type | Notes |
|---|---|---|
| Motor driver | Output | Two pins: OPEN direction, CLOSE direction. Never both on. |
| Limit switch OPEN | Input | Pressed when fully open. Stops the motor. |
| Limit switch CLOSED | Input | Pressed when fully closed. Stops the motor. |
| Vehicle sensor A | Input | Street side. Blocked = car present. |
| Vehicle sensor B | Input | Inside. Blocked = car present. |
| Key switch | Inputs | Positions AUTO, OPEN (spring return), HOLD OPEN, MANUAL. |
| Beacon | Output | Slow flash moving, fast flash exit alarm. |
| DS3231 clock | I2C | Keeps time through power cuts (coin cell). |
| INA219 | I2C | Solar and battery voltage, current, power. |

## Assumptions (change any of these)

- **Key switch:** One 4-position key switch: AUTO (normal), OPEN (turn and release: opens and allows one exit), HOLD OPEN (open, no exit alarm), MANUAL (automation off, each turn opens, stops, closes; the car sensors still stop it closing).
- **Open hours:** Sample times 07:30 to 08:30 and 15:00 to 16:00, changeable on the Pi page.
- **Auto-close:** 5 s after a car has cleared both sensors, or 2 min if no car comes.
- **Motor limit:** 30 s maximum run. Longer means a fault.
- **Power-up:** If neither limit switch is pressed, the gate closes slowly to find its position, stopping for cars as usual.
- **Exit alarm:** Beacon fast-flashes 30 s. Rooms buzz 10 s, then the LED flashes until SILENCE.
- **Low battery:** Warning only. The level depends on your battery type.

## Still to decide

- Vehicle sensors: IR beam pairs, ground loop detectors, or radar? It changes the wiring, not the logic.
- Gate type: sliding or swing, one leaf or two, and the motor voltage.
- The real open-hour times, and whether weekends differ.
- Battery type and voltage, so the low-battery level can be set.
