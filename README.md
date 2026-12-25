# PLC-Counters-Comparators-and-Sequential-Control

**Date:** 25 December 2026  
**Software:** OpenPLC Editor  
**Programming Language:** Ladder Logic (LD)

Practical PLC programming exercises covering CTU, CTD, CTUD counters, comparison functions, pulse generation, automatic counter resetting, alarm systems and sequential traffic light control using OpenPLC and Ladder Logic.





---

## Objective

To understand PLC counter function blocks, comparison functions, continuous pulse generation, automatic counter resetting and sequential control by implementing practical ladder logic programs.

This session focused on combining previously learned timer functions and logical operations with counters and numerical comparison functions.

## Skills Learned

- Count Up Counter (CTU)
- Count Down Counter (CTD)
- Count Up/Down Counter (CTUD)
- Counter preset and current values
- Counter reset and load operations
- Numerical comparison functions
- Continuous pulse generation
- Threshold-based alarm control
- Automatic counter resetting
- Sequential output activation
- Counter-based traffic light control
- Output interlocking
- Positive-edge reset operation

## Tools Used

- OpenPLC Editor
- OpenPLC Simulation and Debugger
- Ladder Logic (LD)
- Standard PLC Function Blocks

---

## Steps

### 1. Understanding PLC Counter Function Blocks

Studied and practically implemented the three standard PLC counter function blocks.

#### CTU – Count Up Counter

Increments the current counter value whenever a rising edge is detected at the CU input.

| Parameter | Description |
|---|---|
| CU | Count-up input |
| R | Reset input |
| PV | Preset value |
| CV | Current counter value |
| Q | TRUE when CV >= PV |

A preset value of 5 was used to understand incrementing, output activation and feedback-based resetting.

#### CTD – Count Down Counter

Decrements the current counter value whenever a rising edge is detected at the CD input.

| Parameter | Description |
|---|---|
| CD | Count-down input |
| LD | Loads the preset value |
| PV | Preset value |
| CV | Current counter value |
| Q | TRUE when CV <= 0 |

A preset value of 6 was used to understand decrementing and preset value loading.

#### CTUD – Count Up/Down Counter

Combines both incrementing and decrementing operations within a single function block.

| Parameter | Description |
|---|---|
| CU | Count-up input |
| CD | Count-down input |
| R | Resets the current value to zero |
| LD | Loads the preset value |
| PV | Preset value |
| CV | Current counter value |
| QU | TRUE when CV >= PV |
| QD | TRUE when CV <= 0 |

Practiced bidirectional counting, resetting and loading preset values.

**Ref 1 – CTU, CTD and CTUD implementation**

![PLC Counters](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20154304.png)

---

### 2. Understanding PLC Comparison Functions

Studied the operating principles of all six standard numerical comparison functions used in PLC programming.

| Function | Description | Condition |
|---|---|---|
| EQ | Equal To | A = B |
| NE | Not Equal To | A != B |
| GT | Greater Than | A > B |
| GE | Greater Than or Equal To | A >= B |
| LT | Less Than | A < B |
| LE | Less Than or Equal To | A <= B |

Developed an understanding of how numerical values can be compared to generate Boolean results and control automation processes.

#### Learning Status

- EQ – Conceptual understanding
- NE – Conceptual understanding
- GT – Practical implementation
- GE – Conceptual understanding
- LT – Conceptual understanding
- LE – Practical implementation

All six comparison functions were studied conceptually. GT and LE were implemented practically during today's experiments.

---

### 3. Continuous Pulse Generation and Counter-Based Alarm System

#### Objective

To develop a continuous pulse generation system that counts pulses, detects when the counter exceeds a specified limit, activates a buzzer and automatically resets the counter.

#### Function Blocks Used

- TP – Pulse Timer
- CTU – Count Up Counter
- GT – Greater Than
- NO and NC contacts
- Output coils

#### Configured Parameters

| Parameter | Value |
|---|---|
| Pulse Timer 1 | 1 second |
| Pulse Timer 2 | 1 second |
| Counter preset value | 100 |
| Maximum allowed value | 10 |
| Reset pulse duration | 5 seconds |

#### Working Principle

1. When the input is switched ON, two interconnected TP timers generate alternating pulses.
2. Each pulse timer operates for one second.
3. The first pulse signal is connected to the CTU counter.
4. The counter increments on each rising edge.
5. The GT comparison function compares the current counter value with the maximum allowed value.
6. When the counter value exceeds 10, the buzzer is activated.
7. The buzzer triggers a five-second pulse timer.
8. The pulse timer resets the counter and maintains the reset condition for five seconds.
9. Counting resumes after the reset period while the input remains active.

#### Output Conditions

| Counter Value | Buzzer |
|---|---|
| CV < 10 | OFF |
| CV = 10 | OFF |
| CV > 10 | ON |
| After reset | OFF |

#### Industrial Applications

- Production counting systems
- Batch counting
- Machine cycle monitoring
- Threshold-based alarms
- Automatic counter resetting

**Ref 2 – Continuous pulse generation and counter-based alarm logic**

![Counter Based Alarm](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20171553.png)

---

### 4. Experiment 12 – Sequential Output Activation Using Pulse Timers

#### Objective

To activate two outputs sequentially for five seconds each using a single input.

#### Required Operation

- When the input is switched ON, Output 1 activates for five seconds.
- After Output 1 switches OFF, Output 2 activates for five seconds.
- After completing the sequence, both outputs remain OFF until a new activation cycle is initiated.

**Ref 3 – Experiment 12 problem statement**

![Experiment 12 Requirement](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20175031.png)

#### Function Blocks Used

- TP – Pulse Timer
- Normally Open contacts
- Normally Closed contacts
- Output coils

#### Working Principle

1. The input signal triggers the first TP timer.
2. Output 1 remains ON for five seconds.
3. A normally closed contact of Output 1 prevents the second timer from activating during the first stage.
4. After Output 1 switches OFF, the second TP timer is triggered, provided the input remains ON.
5. Output 2 remains ON for five seconds.
6. Both outputs remain OFF after completing the sequence.

#### Output Sequence

| Time | Output 1 | Output 2 |
|---|---|---|
| 0–5 seconds | ON | OFF |
| 5–10 seconds | OFF | ON |
| After 10 seconds | OFF | OFF |

Total sequence duration: 10 seconds.

**Ref 4 – Sequential output activation implementation**

![Experiment 12 Implementation](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20175116.png)

#### Industrial Applications

- Sequential machine operations
- Timed actuator control
- Conveyor sequencing
- Automated process stages

---

### 5. Experiment 13 – One-Way Traffic Light Control Using Counters and Comparison Functions

#### Objective

To develop a traffic light control system using pulse generation, counters and comparison functions as an alternative to the previously implemented timer-based traffic light system.

#### Required Operation

| Stage | Light | Duration |
|---|---|---|
| 1 | RED | 5 seconds |
| 2 | YELLOW | 2 seconds |
| 3 | GREEN | 5 seconds |

Target sequence duration: 12 seconds.

**Ref 5 – Experiment 13 problem statement**

![Experiment 13 Requirement](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20201611.png)

#### Function Blocks Used

- TP – Pulse Timer
- CTU – Count Up Counter
- TON – On-Delay Timer
- LE – Less Than or Equal To
- GT – Greater Than
- NO and NC contacts
- Positive-edge output coil

#### Configured Parameters

| Parameter | Value |
|---|---|
| Pulse Timer 1 | 500 milliseconds |
| Pulse Timer 2 | 500 milliseconds |
| Counter preset value | 13 |
| Red threshold | 5 |
| Yellow threshold | 7 |
| Green timer | 5 seconds |

#### Working Principle

**Stage 1 – Pulse Generation**

Two interconnected TP timers generate alternating pulses of 500 milliseconds each, providing an approximately one-second counting interval.

**Stage 2 – Counter Operation**

The CTU counter increments on each rising edge of the first pulse signal.

The current counter value is used as a reference for controlling the traffic light outputs.

**Stage 3 – Red Light Control**

The LE comparison function compares the current counter value with 5.

The red light remains ON while the counter value is less than or equal to 5.

**Stage 4 – Yellow Light Control**

Another LE comparison function compares the current counter value with 7.

A normally closed contact of the red output prevents the yellow light from activating while the red light is ON.

**Stage 5 – Green Light Control**

The GT comparison function activates the green light when the counter value exceeds 7.

Normally closed contacts of the red and yellow outputs provide logical output interlocking.

**Stage 6 – Automatic Counter Reset**

When the green light is activated, a five-second TON timer begins timing.

After the timer completes, a positive-edge output coil generates a reset signal for the CTU counter.

The counter returns to zero, allowing the sequence to restart.

#### Counter-Based Output Conditions

| Counter Value | RED | YELLOW | GREEN |
|---|---|---|---|
| 0–5 | ON | OFF | OFF |
| 6–7 | OFF | ON | OFF |
| Greater than 7 | OFF | OFF | ON |

The green light duration is controlled by the five-second TON timer.

**Ref 6 – Pulse generation, counter operation and comparison logic**

![Traffic Light Counter Logic](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20202243.png)

**Ref 7 – Output interlocking and automatic counter reset**

![Traffic Light Comparison Logic](https://github.com/afnan-v-m/PLC-Counters-Comparators-and-Sequential-Control/blob/main/Screenshot%202026-12-25%20202303.png)

#### Design Features

- Counter-based sequence control
- Continuous pulse generation
- Numerical threshold comparison
- Logical output interlocking
- Positive-edge reset operation
- Automatic sequence restarting
- Alternative programming approach

#### Industrial Applications

- Sequential process control
- Automated machine sequencing
- Counter-based control systems
- Industrial signal indication
- Repetitive automation processes

---

## Technical Skills Developed

| Skill | Learning Status |
|---|---|
| CTU | Practical implementation |
| CTD | Practical implementation |
| CTUD | Practical implementation |
| Counter reset and load | Practical implementation |
| EQ | Conceptual understanding |
| NE | Conceptual understanding |
| GT | Practical implementation |
| GE | Conceptual understanding |
| LT | Conceptual understanding |
| LE | Practical implementation |
| Continuous pulse generation | Practical implementation |
| Threshold-based alarm | Practical implementation |
| Sequential output control | Practical implementation |
| Automatic counter resetting | Practical implementation |
| Output interlocking | Practical implementation |
| Counter-based traffic light control | Practical implementation |

---

## Key Learning Outcomes

- Understood the operating differences between CTU, CTD and CTUD counters.
- Developed a conceptual understanding of all six standard comparison functions.
- Practiced numerical comparison using GT and LE function blocks.
- Learned how to generate continuous pulses using interconnected TP timers.
- Implemented threshold-based alarm and automatic counter reset logic.
- Practiced sequential output activation using pulse timers.
- Developed an alternative traffic light control method using counters and comparison functions.
- Improved understanding of edge detection, logical interlocking and cyclic sequence control.
- Strengthened problem-solving skills by combining multiple PLC function blocks.

---

## Outcome

This practical session expanded my PLC programming knowledge beyond basic Boolean logic and timer-based control by introducing counters, numerical comparison functions and counter-based decision-making.

The experiments improved my understanding of how timers, counters, comparison functions and logical contacts can be combined to develop automation applications.

Implementing a counter-based traffic light control system also helped me explore alternative programming approaches for previously studied automation problems.

All six standard comparison functions were studied conceptually, while GT and LE were applied in practical ladder logic programs.

These exercises provide a foundation for advanced industrial automation applications involving production monitoring, batch processing, machine sequencing and automatic process control.

---

**Author:** Afnan VM

**Learning Focus:** Industrial Automation | PLC Programming | Ladder Logic | Counters | Comparison Functions | Sequential Control
