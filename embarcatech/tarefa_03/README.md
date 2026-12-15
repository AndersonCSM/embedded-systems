# Audible Pedestrian Crossing Signal System

## Context

This project was created by a student in the Technology in Analysis and Systems Development program at IFRN Campus Central, as an assignment of the EmbarcaTech program. The goal is to build a low-cost system that assists visually impaired pedestrians crossing intersections using audible and visual signals.

## Project Goals

- develop a traffic signal control system for intersections;
- emit audible and visual cues to ensure safe pedestrian crossings;
- add a push button to trigger the crossing sequence.

## Technologies and Tools

- **Hardware:** Raspberry Pi Pico W, LEDs, buzzer, push button, resistors, breadboard, and wiring;
- **Simulator:** Wokwi, for circuit tests and validation;
- **Programming language:** C.

## System Operation

1. **Idle:** LEDs cycle automatically between green, yellow, and red;
2. **On button press**:
   - yellow stays active for 5 seconds;
   - red stays active for 15 seconds to allow crossing;
   - the pedestrian green LED turns on and the buzzer beeps intermittently.
3. **After crossing:** the system returns to normal operation.

## Files

- `codigo.c`, `codigo2.c`, and `codigo3.c`: successive versions of the control code;
- `algoritmo.docx`: algorithm description;
- `proposta_tarefa_3.pdf`: assignment statement;
- `project.zip` and `sistema_sinalizacao_embarcatech.zip`: packaged project snapshots;
- `captura_de_tela_2024_12_18.png`: circuit capture.

## How to Run the Project

Clone the repository and open this folder in the Pico SDK environment:

```bash
git clone https://github.com/AndersonCSM/embedded-systems.git
cd embedded-systems/embarcatech/tarefa_03
```
