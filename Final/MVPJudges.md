# SheenSnap MVP - Judges' Evidence

This file is the quickest way to review the working MVP.

## 1. What the MVP does

SheenSnap is a portable optical screening prototype for a possible oil sheen on water. It compares the reflected RGB colour reading of a test sample with a clean-water baseline and reports either **NORMAL** or **POSSIBLE SHEEN**.

The MVP is an early-warning screen. It does not chemically identify oil and does not replace laboratory confirmation.

## 2. Hardware proof

The working system consists of:

- Arduino UNO with USB connection
- TCS34725 RGB colour sensor
- Black optical chamber with a vertical sliding sample door
- Sample cup (Normal water and Oil water)
- Green indicator LED: **NORMAL**
- Red indicator LED: **POSSIBLE SHEEN**
- 220–330 Ω resistor for each LED
- Laptop running Arduino IDE and Serial Monitor

### Final MVP Demonstration
[Watch the SheenSnap in action](https://youtu.be/fJDJZJ25q9Y)

### Live working core demonstration- Milestone 3

[Watch the SheenSnap working-core video](https://youtube.com/shorts/HeoOCbJPUJU?feature=share)

The video shows the prototype being operated and the Serial Monitor displaying the screening result.

### Tester feedback

[Open the tester feedback](https://docs.google.com/spreadsheets/d/1_2RzHJpMn9zemEakBnnpZiYBdjOJjc4aKRbQQztVVN8/edit?usp=sharing)

### Tester 1 results
[Open video of Tester1- Electrical and Electronic Engineer testing the Prototype](https://youtube.com/shorts/4N667mI1ldM)

### Tester 2 results
[Open video of Tester2- Chemical Engineer testing the Prototype](https://youtube.com/shorts/2WeTMXVHRl8?feature=share)


Two people tested the prototype in person: an Electrical Engineer and a Chemical Engineer. Both tested clean water and an oil demonstration sample. Clean water produced **Normal** and the oil sample produced **Possible Sheen**.

## 3. How the data flows

```mermaid
flowchart LR
    A[Water sample] --> B[TCS34725 RGB sensor]
    B --> C[Arduino UNO]
    C --> D[Normalize RGB values]
    D --> E[Compare with clean-water baseline]
    E --> F{Difference >= threshold?}
    F -->|No| G[Serial Monitor: NORMAL<br/>Green LED ON]
    F -->|Yes| H[Serial Monitor: POSSIBLE SHEEN<br/>Red LED ON]
```

The sensor produces raw red, green, blue and clear-brightness readings. The Arduino normalizes the RGB values, calculates the difference from the clean-water baseline and applies the provisional threshold.

## 4. Wiring

| Arduino UNO | Component |
|---|---|
| 5V | TCS34725 VIN |
| GND | TCS34725 GND |
| A4/SDA | TCS34725 SDA |
| A5/SCL | TCS34725 SCL |
| D6 through 220–330 Ω resistor | Green LED long leg |
| D7 through 220–330 Ω resistor | Red LED long leg |
| GND | Both LED short legs |

Before a detection is completed, both LEDs are off. After the result is calculated, the green or red LED turns on.

## 5. How to run it

1. Connect the Arduino UNO to the laptop by USB.
2. Open the SheenSnap `.ino` sketch in Arduino IDE.
3. Install/select the Adafruit TCS34725 library if required.
4. Select **Arduino UNO** and the correct USB port.
5. Upload the sketch.
6. Open **Serial Monitor** at **115200 baud**.
7. Place clean water in the fixed position and type `b` to calibrate.
8. Replace it with the test sample and type `t` to test.
9. The Serial Monitor and LEDs show the result.

Available commands:

```text
b = calibrate clean water
t = test sample
r = take one reading without detection
```

The current provisional threshold is `0.018` difference from the clean-water baseline. This value must be recalibrated with real regional samples before field deployment.

## 6. Technical notes

The TCS34725 measures reflected RGB light. The Arduino averages readings, converts RGB values into normalized proportions and compares the test reading with the clean-water baseline. A result at or above the threshold is labelled **POSSIBLE SHEEN**; a result below it is labelled **NORMAL**.

The chamber, fixed cup position and controlled lighting reduce changes caused by sunlight and sample placement. A positive result is intended to trigger a repeat test and professional confirmation.

## 7. What is new?

The MVP's novel contribution is the combination of a low-cost RGB optical screen, a fixed dark chamber, immediate green/red field feedback and a clean-water baseline workflow in a portable format designed keeping in mind Al Dhafra coastal screening.

- The physical chamber and sliding sample door shown in the demonstration video
- The live RGB readings and decision output in the Serial Monitor
- The baseline-comparison workflow in the Arduino code
- The green/red result indicators on the prototype

This is a prototype-level contribution; it is not claimed to be a laboratory oil-identification method or a proven region-wide monitoring system.

## 8. What is real and what is simulated

### Live and working

- Arduino UNO sensor reading
- TCS34725 RGB measurements
- Clean-water calibration
- Baseline comparison and threshold decision
- Serial Monitor output
- Green and red LED result indicators
- Physical black chamber made out of cardboard for the prototype and sliding door
- In-person testing by two engineers

### Demonstration or still required

- Cooking oil is used as a safe demonstration substitute for an environmental oil sheen.
- The current threshold is provisional and based on controlled bench readings.
- Real Al Dhafra seawater and field conditions have not yet been used for validation.
- A possible-sheen result still requires repeat testing and laboratory or authority confirmation.

## 9. Next validation step

Collect repeated clean-seawater and reference-oil readings from Al Dhafra conditions, calculate a validated threshold, test multiple oil types and compare SheenSnap results with an accepted laboratory or environmental method.
