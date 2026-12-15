# SheenSnap — Version 1

Portable optical screening prototype for possible oil sheen on water in Al Dhafra.

## Working core today

SheenSnap places a water sample inside a small black cardboard optical chamber. An Arduino UNO reads reflected red, green and blue light from a TCS34725 RGB colour sensor. The prototype first records a clean-water baseline, then compares a test sample with that baseline. The Arduino Serial Monitor displays the colour readings and gives an immediate screening result: **NORMAL** or **POSSIBLE SHEEN**.

The current demonstration uses clean water and a controlled water sample with a small amount of cooking oil. It is an early-warning screen, not a laboratory oil-identification instrument. A positive result should be repeated and confirmed by an environmental or laboratory authority.

## Live demonstration

[Watch the SheenSnap working-core demonstration on YouTube](https://youtube.com/shorts/HeoOCbJPUJU?feature=share)

## Who tested it and what we learned

Two people tested the prototype in person and operated it themselves:

Tester feedback was collected using this [SheenSnap tester feedback form](https://docs.google.com/forms/d/e/1FAIpQLSfUWLC_2LjEy9Kp33SWC7t6cK1JMUKhUyldrffLK2MvpT20ZQ/viewform?usp=header).

| Tester | How they tested it | Result | Feedback and learning |
|---|---|---|---|
| Electrical Engineer | Operated the device without help and tested clean water and an oil sample | Clean water: **Normal**; oil sample: **Possible Sheen** | Operation and the immediate result were easy to understand. They recommended validation with real Al Dhafra water samples because this version is still a controlled simulation. |
| Chemical Engineer | Operated the device with some help and tested clean water and an oil sample | Clean water: **Normal**; oil sample: **Possible Sheen** | The purpose and result were understandable, but the optical mechanism needed clearer explanation. They recommended simplifying sample loading and positioning for faster field use. |

## What changed after testing

- Confirmed that two users could obtain the expected demonstration result.
- Identified sample placement as the main usability improvement.
- Learned that the optical explanation needs to be clearer for non-specialist users.
- Identified regional seawater calibration and field validation as the next technical steps.

## Hardware and operation

- Arduino UNO with USB cable
- TCS34725 RGB colour sensor module
- Solderless breadboard and jumper wires
- Black cardboard optical chamber
- Sample cup, clean water and a safe cooking-oil demonstration sample
- Laptop running Arduino IDE and Serial Monitor

Basic workflow:

1. Place clean water in the fixed sample position and record the baseline.
2. Replace it with the test sample without moving the sensor or chamber.
3. Run the test and compare the normalized RGB reading with the baseline.
4. Repeat a possible-sheen result and report it for confirmation.

## Current limitation and next version

The TCS34725 measures colour/brightness differences; it does not chemically identify oil. Results depend on oil type, film thickness, sample position and lighting. The next version will use a guided sample tray, repeat measurements automatically, calibrate with Al Dhafra seawater, store time/location, and be validated against reference samples.

## ARDUINO UNO CODE
#include <Wire.h>
#include "Adafruit_TCS34725.h"
#include <math.h>

// Sensor settings
Adafruit_TCS34725 tcs(
  TCS34725_INTEGRATIONTIME_154MS,
  TCS34725_GAIN_4X
);

// Clean-water reference values
float baselineRed = 0;
float baselineGreen = 0;
float baselineBlue = 0;

bool calibrated = false;

// Starting threshold for the demonstration
const float THRESHOLD = 0.010;

bool readNormalisedColour(float &red, float &green, float &blue) {
  uint16_t rawRed;
  uint16_t rawGreen;
  uint16_t rawBlue;
  uint16_t rawClear;

  tcs.getRawData(&rawRed, &rawGreen, &rawBlue, &rawClear);

  float total = (float)rawRed + rawGreen + rawBlue;

  if (total < 10) {
    Serial.println("ERROR: Too little light detected.");
    return false;
  }

  red = rawRed / total;
  green = rawGreen / total;
  blue = rawBlue / total;

  Serial.print("Raw Red: ");
  Serial.println(rawRed);

  Serial.print("Raw Green: ");
  Serial.println(rawGreen);

  Serial.print("Raw Blue: ");
  Serial.println(rawBlue);

  Serial.print("Clear brightness: ");
  Serial.println(rawClear);

  Serial.print("Normalised Red: ");
  Serial.println(red, 4);

  Serial.print("Normalised Green: ");
  Serial.println(green, 4);

  Serial.print("Normalised Blue: ");
  Serial.println(blue, 4);

  return true;
}

void calibrateCleanWater() {
  Serial.println();
  Serial.println("CLEAN-WATER CALIBRATION");
  Serial.println("Place clean water in the chamber.");
  Serial.println("Close the box.");
  Serial.println("Do not move the cup or sensor.");
  delay(3000);

  float totalRed = 0;
  float totalGreen = 0;
  float totalBlue = 0;

  int successfulReadings = 0;

  for (int i = 0; i < 10; i++) {
    float red;
    float green;
    float blue;

    if (readNormalisedColour(red, green, blue)) {
      totalRed += red;
      totalGreen += green;
      totalBlue += blue;
      successfulReadings++;
    }

    delay(500);
  }

  if (successfulReadings == 0) {
    Serial.println("Calibration failed.");
    return;
  }

  baselineRed = totalRed / successfulReadings;
  baselineGreen = totalGreen / successfulReadings;
  baselineBlue = totalBlue / successfulReadings;

  calibrated = true;

  Serial.println();
  Serial.println("CALIBRATION COMPLETE");

  Serial.print("Baseline Red: ");
  Serial.println(baselineRed, 4);

  Serial.print("Baseline Green: ");
  Serial.println(baselineGreen, 4);

  Serial.print("Baseline Blue: ");
  Serial.println(baselineBlue, 4);

  Serial.println();
  Serial.println("Replace the water with the test sample.");
  Serial.println("Type t to test it.");
}

void testSample() {
  if (!calibrated) {
    Serial.println("Please calibrate first by typing b.");
    return;
  }

  Serial.println();
  Serial.println("TESTING SAMPLE");
  Serial.println("Keep the box closed.");

  float red;
  float green;
  float blue;

  if (!readNormalisedColour(red, green, blue)) {
    return;
  }

  float difference = sqrt(
    (red - baselineRed) * (red - baselineRed) +
    (green - baselineGreen) * (green - baselineGreen) +
    (blue - baselineBlue) * (blue - baselineBlue)
  );

  Serial.print("Difference from clean water: ");
  Serial.println(difference, 4);

  Serial.println();

  if (difference > THRESHOLD) {
    Serial.println("RESULT: POSSIBLE SHEEN");
    Serial.println("Repeat test and report for confirmation.");
  } else {
    Serial.println("RESULT: NORMAL");
  }

  Serial.println("-----------------------------");
}

void setup() {
  Serial.begin(115200);

  delay(1000);

  if (!tcs.begin()) {
    Serial.println("TCS34725 sensor not found.");
    Serial.println("Check VIN, GND, SDA and SCL wiring.");
    while (true) {
      delay(100);
    }
  }

  Serial.println("SheenSnap Version 1");
  Serial.println("TCS34725 sensor connected.");
  Serial.println();
  Serial.println("Commands:");
  Serial.println("b = calibrate clean water");
  Serial.println("t = test sample");
  Serial.println("r = take one reading");
}

void loop() {
  if (Serial.available()) {
    char command = Serial.read();

    if (command == 'b' || command == 'B') {
      calibrateCleanWater();
    }

    if (command == 't' || command == 'T') {
      testSample();
    }

    if (command == 'r' || command == 'R') {
      float red;
      float green;
      float blue;

      readNormalisedColour(red, green, blue);
    }
  }
}

