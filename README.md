# Electrolyzer Cell Polarity Switching

This project contains an Arduino sketch for controlling the polarity-switching
system of an electrolyzer cell. The system combines a controller, a Cytron
MD20A driver, a relay/H-bridge circuit, and an electrolyzer power supply.

This document describes the electrical connections and the C++ software used
to configure the switching interval. It is divided into two sections: the
hardware connections and the controller software.

## Section 1: Hardware

The polarity-switching system consists of four main components:

1. **5 VDC power supply** — powers the MD20A driver and Arduino Uno/controller.
2. **Cytron MD20A driver** — amplifies the controller signals used to operate
   the H-bridge relay coils.
3. **Arduino Uno** — generates the control signals and sets the switching
   interval.
4. **Electrolyzer power supply** — provides the electrical energy required for
   electrolysis.

### Figure 1. Electrical connection diagram

The connection diagram is stored at:

`C:\Users\searango\Downloads\DiagramConexionSwtichinPolaroty.drawio (1).png`

![Figure 1. Electrical connection diagram](<C:/Users/searango/Downloads/DiagramConexionSwtichinPolaroty.drawio (1).png>)

### Table 1. Components and specifications

| Number | Name in diagram | Description |
|---:|---|---|
| 1 | 5VDC source, 2A Plug in | Provides power to the MD20A driver and Arduino Uno controller. |
| 2 | Cytron MD20A | Amplifies the controller signal. |
| 3 | Arduino Uno | Microcontroller that defines the switching interval. |
| 4 | Electrolyzer power source | Provides energy to the electrolyzer cell. |

The sketch configures the driver in `PWM_DIR` mode, using Arduino pin **D3**
for PWM and **D4** for direction. Connect the Arduino ground to the driver
ground, as required by the driver control interface.

## Section 2: Controller software

The controller program is [`ControllerCode.ino`](./ControllerCode.ino). It
uses the Cytron Motor Driver library and repeatedly issues a driver command,
waits, then commands the opposite direction and waits again. The two opposite
drive commands are used to alternate the polarity-switching control.

### Adjusting the interval

Change `swtichTime` on **line 34** of `ControllerCode.ino` to set the interval
in **seconds**:

```cpp
int swtichTime = 3;
```

For example, `int swtichTime = 10;` sets each delay to 10 seconds. The next
line converts this value to milliseconds because Arduino's `delay()` function
expects milliseconds:

```cpp
int timeValue = swtichTime * 1000;
```

Upload the sketch to the Arduino Uno after changing the value.

### Motor speed commands

The sketch uses `motor.setSpeed(255)` and `motor.setSpeed(-255)`. With the
Cytron motor driver library's signed speed range of `-255` to `255`, these
values command maximum drive in opposite directions; they are not a run/stop
pair. A value of `0` stops the driver. The actual polarity reversal at the
electrolyzer depends on the MD20A and relay/H-bridge wiring, so verify the
connections and operation before energizing the cell.

Before energizing the system, contact **searango@ttu.edu**.
