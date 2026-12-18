# Traffic Light Controller + Mod-N Counter

Digital Electronics Capstone Project

## Aim
To design a traffic light controller using a Finite State Machine (FSM)
and a Mod-N counter to control the timing of each light.

## Traffic Light Controller

States:
- S0: RED ON for 5 counts
- S1: GREEN ON for 5 counts
- S2: YELLOW ON for 2 counts

State Diagram:
RED -> GREEN -> YELLOW -> RED (repeats)

| Present State | Light | Next State | Duration |
|---|---|---|---|
| S0 | Red | S1 | 5 |
| S1 | Green | S2 | 5 |
| S2 | Yellow | S0 | 2 |

It is a Moore FSM because output depends only on present state.

## Mod-N Counter
A Mod-N counter counts from 0 to N-1 and then resets to 0.
Example Mod-6 counter: 0,1,2,3,4,5,0,1...
Number of flip-flops needed = ceil(log2 N). For Mod-6, 3 flip-flops.

| Clock | Count (Q2 Q1 Q0) |
|---|---|
| 0 | 000 |
| 1 | 001 |
| 2 | 010 |
| 3 | 011 |
| 4 | 100 |
| 5 | 101 |
| 6 | 000 (reset) |

This counter is used as timer. When count reaches limit,
FSM moves to next state and counter resets.

## Conclusion
FSM + counter together gives a safe, automatic traffic light
with fixed timing for Red, Green and Yellow.
