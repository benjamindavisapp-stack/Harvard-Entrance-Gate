# Gate controller flowchart

The whole entrance gate system in one chart. One ESP32 at the gate makes every decision and drives the motor. Two ESP32 room modules can ask it to open, and a Raspberry Pi hub keeps the schedule and the event log. Dotted arrows are radio messages (ESP-NOW). GitHub draws the chart automatically; use its zoom controls to read it.

```mermaid
flowchart LR
  subgraph ROOM["ROOM MODULES 1 and 2 (an ESP32 in each room)"]
    direction TB
    R0(["Power on: start radio,<br/>blink 'no link' until gate heard"]) --> RL["Room loop"]
    RL --> R1{"OPEN button<br/>pressed?"}
    R1 -->|"yes"| R2["Send OPEN request<br/>to gate (radio)"]
    R2 --> R3{"Gate replied<br/>within 0.3 s?"}
    R3 -->|"yes"| R4["Short beep"]
    R3 -->|"no after 5 tries"| R5["Error beep,<br/>blink 'no link'"]
    R1 -->|"no"| R6
    R4 --> R6
    R5 --> R6
    R6{"Message from<br/>gate (radio)?"} -->|"status"| R7["LEDs: green closed,<br/>amber moving, blue open,<br/>red fault"]
    R6 -->|"exit alarm"| R8["Red LED flashing +<br/>buzzer 10 s, LED keeps<br/>flashing until SILENCE"]
    R6 -->|"low battery"| R9["Amber LED<br/>double-blinks"]
    R6 -->|"none"| R10
    R7 --> R10
    R8 --> R10
    R9 --> R10
    R10{"SILENCE<br/>pressed?"} -->|"yes"| R11["Stop alarm, tell hub<br/>which room acknowledged"]
    R10 -->|"no"| R12
    R11 --> R12
    R12{"No status from<br/>gate for 10 s?"} -->|"yes"| R13["Blink 'no link'"]
    R12 -->|"no"| RL
    R13 --> RL
  end

  subgraph GATE["GATE CONTROLLER (ESP32 at the gate: makes every decision)"]
    direction TB
    G0(["Power on"]) --> G1["Load schedule from flash,<br/>read clock, switches, sensors"]
    G1 --> G2{"Limit switch pressed?<br/>(position known)"}
    G2 -->|"no"| G3["Close slowly to find the<br/>CLOSED limit (stops for cars)"]
    G2 -->|"yes"| GL
    G3 --> GL
    GL["MAIN LOOP, every 20 ms"] --> G4["Read limit switches, sensors A and B,<br/>key switch, clock, battery,<br/>radio messages from rooms and hub"]
    G4 --> D1{"Car passing<br/>the sensors?"}
    D1 -->|"no"| K
    D1 -->|"yes"| D2{"Order the sensors<br/>were blocked?<br/>A street side, B inside"}
    D2 -->|"A then B,<br/>now both clear"| D3["ENTRY: log it,<br/>start 5 s close countdown"]
    D2 -->|"B then A,<br/>now both clear"| D4{"Exit allowed?<br/>key OPEN turn used,<br/>or HOLD OPEN, or MANUAL"}
    D2 -->|"still passing,<br/>or turned back"| K
    D4 -->|"yes"| D5["Log allowed exit,<br/>use up one-exit permission"]
    D4 -->|"no"| D6["EXIT ALARM<br/>beacon fast-flashes 30 s,<br/>alert rooms and hub"]
    D3 --> K
    D5 --> K
    D6 --> K
    K{"Key switch<br/>position?"} -->|"MANUAL"| K1["Ignore schedule and room buttons.<br/>Each key turn: open, stop, close, stop"]
    K -->|"HOLD OPEN"| K2["Want OPEN,<br/>exit alarm off"]
    K -->|"AUTO"| S1{"Inside a scheduled<br/>open hour?"}
    S1 -->|"yes"| S2["Want OPEN<br/>until the hour ends"]
    S1 -->|"no"| S3{"Open request?<br/>room button, or<br/>key turned to OPEN"}
    S3 -->|"yes"| S4["Want OPEN, restart countdown.<br/>Key turn allows one exit"]
    S3 -->|"no"| S5{"Ready to close?<br/>car passed 5 s ago,<br/>2 min with no car,<br/>or open hour ended"}
    S5 -->|"yes"| S6["Want CLOSED"]
    S5 -->|"no"| S7["Keep current<br/>position"]
    K1 --> MOT
    K2 --> MOT
    S2 --> MOT
    S4 --> MOT
    S6 --> MOT
    S7 --> MOT
    MOT{"MOTOR<br/>What is wanted?"} -->|"OPEN,<br/>not open yet"| M1["Run motor OPEN,<br/>beacon slow flash"]
    MOT -->|"CLOSED,<br/>not closed yet"| M2{"Path clear?<br/>sensors A and B<br/>both clear"}
    MOT -->|"already there"| P1
    M2 -->|"no"| M3["Do not close: if moving,<br/>stop, wait 0.5 s, reopen"]
    M2 -->|"yes"| M4["Run motor CLOSE,<br/>beacon slow flash"]
    M1 --> M5{"Limit switch<br/>reached?"}
    M3 --> M5
    M4 --> M5
    M5 -->|"yes"| M6["Stop motor:<br/>gate OPEN or CLOSED"]
    M5 -->|"no, under 30 s"| P1
    M5 -->|"no, over 30 s"| M7["FAULT: stop motor,<br/>alert rooms and hub.<br/>Key to MANUAL to recover"]
    M6 --> P1
    M7 --> P1
    P1{"Battery<br/>low?"} -->|"yes"| P2["Warn rooms and hub<br/>(every 30 min at most),<br/>keep working"]
    P1 -->|"no"| P3
    P2 --> P3["Every 2 s: send status<br/>position, mode, battery, time"]
    P3 --> GL
  end

  subgraph HUB["RASPBERRY PI HUB (in the building, bridge ESP32 on USB)"]
    direction TB
    H0(["Pi boots: start web page,<br/>event log, USB link to bridge"]) --> HL["Hub loop"]
    HL --> H1{"Message from<br/>gate (radio)?"}
    H1 -->|"status"| H2["Update live page"]
    H1 -->|"event"| H3["Save to event log<br/>with time"]
    H1 -->|"none"| H4
    H2 --> H4
    H3 --> H4
    H4{"Schedule changed<br/>on web page?"} -->|"yes"| H5["Check times,<br/>send schedule to gate"]
    H5 --> H6{"Gate saved it?"}
    H6 -->|"yes"| H7["Show 'saved on gate'"]
    H6 -->|"no"| H8["Show 'not delivered',<br/>retry"]
    H4 -->|"no"| H9
    H7 --> H9
    H8 --> H9
    H9{"Once a day:<br/>internet time?"} -->|"yes"| H10["Send correct time<br/>to gate clock"]
    H9 -->|"no"| H11
    H10 --> H11
    H11{"Gate silent<br/>for 30 s?"} -->|"yes"| H12["Show 'gate offline'"]
    H11 -->|"no"| HL
    H12 --> HL
  end

  ROOM -. "OPEN request<br/>(radio)" .-> GATE
  GATE -. "status, exit alarm,<br/>low battery, fault<br/>(radio)" .-> ROOM
  GATE -. "status and events<br/>(radio)" .-> HUB
  HUB -. "schedule, clock time<br/>(radio)" .-> GATE
  ROOM -. "silenced<br/>(radio)" .-> HUB

  classDef room fill:#dbeafe,stroke:#1d4ed8,color:#0b1b3a
  classDef gate fill:#eef1f3,stroke:#4a535c,color:#0d0f11
  classDef hub fill:#dcfce7,stroke:#15803d,color:#052e16
  classDef alarm fill:#e8251a,stroke:#9b1109,color:#ffffff
  classDef motor fill:#fff4c2,stroke:#a16207,color:#2b1d00
  classDef start fill:#0d0f11,stroke:#0d0f11,color:#ffffff
  class RL,R1,R2,R3,R4,R5,R6,R7,R9,R10,R11,R12,R13 room
  class G1,G2,G3,G4,D1,D2,D3,D4,D5,K,K1,K2,S1,S2,S3,S4,S5,S6,S7,P1,P2,P3 gate
  class HL,H1,H2,H3,H4,H5,H6,H7,H8,H9,H10,H11,H12 hub
  class D6,R8,M7 alarm
  class MOT,M1,M2,M3,M4,M5,M6 motor
  class R0,G0,H0,GL start
  linkStyle default stroke:#5b6670
  style ROOM fill:#f3f7ff,stroke:#1d4ed8,stroke-width:2px,color:#1d4ed8
  style GATE fill:#fafafa,stroke:#0d0f11,stroke-width:2px,color:#0d0f11
  style HUB fill:#f3fbf5,stroke:#15803d,stroke-width:2px,color:#15803d
```

**Colours:** blue = room modules, grey = gate controller, green = Raspberry Pi hub, yellow = motor control, red = alarm or fault.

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
