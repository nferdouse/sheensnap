#include <Wire.h>
#include "Adafruit_TCS34725.h"

// -----------------------------
// LED pins
// -----------------------------
const int GREEN_LED_PIN = 6;  // NORMAL
const int RED_LED_PIN   = 7;  // POSSIBLE SHEEN

// -----------------------------
// Detection threshold
// -----------------------------
const float SHEEN_THRESHOLD = 0.018;

// -----------------------------
// TCS34725 sensor
// -----------------------------
Adafruit_TCS34725 tcs(
  TCS34725_INTEGRATIONTIME_50MS,
  TCS34725_GAIN_4X
);

// -----------------------------
// Clean-water baseline
// -----------------------------
float baselineRed = 0.0;
float baselineGreen = 0.0;
float baselineBlue = 0.0;
bool calibrated = false;

// -----------------------------
// Current sensor readings
// -----------------------------
uint16_t rawRed = 0;
uint16_t rawGreen = 0;
uint16_t rawBlue = 0;
uint16_t clearBrightness = 0;

float normalisedRed = 0.0;
float normalisedGreen = 0.0;
float normalisedBlue = 0.0;

// -----------------------------
// Turn both LEDs off
// -----------------------------
void ledsOff() {
  digitalWrite(GREEN_LED_PIN, LOW);
  digitalWrite(RED_LED_PIN, LOW);
}

// -----------------------------
// Read the sensor once
// -----------------------------
void readSensorOnce() {
  tcs.getRawData(
    &rawRed,
    &rawGreen,
    &rawBlue,
    &clearBrightness
  );

  uint32_t total =
    (uint32_t)rawRed +
    (uint32_t)rawGreen +
    (uint32_t)rawBlue;

  if (total > 0) {
    normalisedRed = (float)rawRed / total;
    normalisedGreen = (float)rawGreen / total;
    normalisedBlue = (float)rawBlue / total;
  } else {
    normalisedRed = 0.0;
    normalisedGreen = 0.0;
    normalisedBlue = 0.0;
  }
}

// -----------------------------
// Average multiple readings
// -----------------------------
void averageReadings(int numberOfReadings) {
  uint32_t sumRawRed = 0;
  uint32_t sumRawGreen = 0;
  uint32_t sumRawBlue = 0;
  uint32_t sumClear = 0;

  float sumNormalisedRed = 0.0;
  float sumNormalisedGreen = 0.0;
  float sumNormalisedBlue = 0.0;

  for (int i = 0; i < numberOfReadings; i++) {
    readSensorOnce();

    sumRawRed += rawRed;
    sumRawGreen += rawGreen;
    sumRawBlue += rawBlue;
    sumClear += clearBrightness;

    sumNormalisedRed += normalisedRed;
    sumNormalisedGreen += normalisedGreen;
    sumNormalisedBlue += normalisedBlue;

    delay(100);
  }

  rawRed = sumRawRed / numberOfReadings;
  rawGreen = sumRawGreen / numberOfReadings;
  rawBlue = sumRawBlue / numberOfReadings;
  clearBrightness = sumClear / numberOfReadings;

  normalisedRed = sumNormalisedRed / numberOfReadings;
  normalisedGreen = sumNormalisedGreen / numberOfReadings;
  normalisedBlue = sumNormalisedBlue / numberOfReadings;
}

// -----------------------------
// Print readings
// -----------------------------
void printReadings() {
  Serial.print("Raw Red: ");
  Serial.println(rawRed);

  Serial.print("Raw Green: ");
  Serial.println(rawGreen);

  Serial.print("Raw Blue: ");
  Serial.println(rawBlue);

  Serial.print("Clear brightness: ");
  Serial.println(clearBrightness);

  Serial.print("Normalised Red: ");
  Serial.println(normalisedRed, 4);

  Serial.print("Normalised Green: ");
  Serial.println(normalisedGreen, 4);

  Serial.print("Normalised Blue: ");
  Serial.println(normalisedBlue, 4);
}

// -----------------------------
// Calibrate clean water
// -----------------------------
void calibrateCleanWater() {
  ledsOff();

  Serial.println();
  Serial.println("CLEAN-WATER CALIBRATION");
  Serial.println("Place clean water in the chamber.");
  Serial.println("Close the sliding door.");
  Serial.println("Keep the cup and sensor still.");
  Serial.println("Taking readings...");

  delay(1500);

  averageReadings(10);

  baselineRed = normalisedRed;
  baselineGreen = normalisedGreen;
  baselineBlue = normalisedBlue;

  Serial.println();
  Serial.println("CALIBRATION COMPLETE");

  Serial.print("Baseline Red: ");
  Serial.println(baselineRed, 4);

  Serial.print("Baseline Green: ");
  Serial.println(baselineGreen, 4);

  Serial.print("Baseline Blue: ");
  Serial.println(baselineBlue, 4);

  calibrated = true;

  // Both LEDs remain off after calibration
  ledsOff();

  Serial.println();
  Serial.println("Now replace the water sample and type t.");
}

// -----------------------------
// Test sample
// -----------------------------
void testSample() {
  ledsOff();

  if (!calibrated) {
    Serial.println();
    Serial.println("Please calibrate clean water first.");
    Serial.println("Type b and press Send.");
    return;
  }

  Serial.println();
  Serial.println("SAMPLE TEST");
  Serial.println("Place the test sample in the same position.");
  Serial.println("Close the sliding door.");
  Serial.println("Keep the cup and sensor still.");
  Serial.println("Taking readings...");

  delay(1500);

  averageReadings(5);

  printReadings();

  float redDifference = normalisedRed - baselineRed;
  float greenDifference = normalisedGreen - baselineGreen;
  float blueDifference = normalisedBlue - baselineBlue;

  float difference = sqrt(
    redDifference * redDifference +
    greenDifference * greenDifference +
    blueDifference * blueDifference
  );

  Serial.print("Difference from clean water: ");
  Serial.println(difference, 4);

  if (difference >= SHEEN_THRESHOLD) {
    Serial.println();
    Serial.println("RESULT: POSSIBLE SHEEN");
    Serial.println("Repeat the test and report for confirmation.");

    digitalWrite(GREEN_LED_PIN, LOW);
    digitalWrite(RED_LED_PIN, HIGH);
  } else {
    Serial.println();
    Serial.println("RESULT: NORMAL");

    digitalWrite(RED_LED_PIN, LOW);
    digitalWrite(GREEN_LED_PIN, HIGH);
  }

  Serial.println("-----------------------------");
  Serial.println("The result LED will stay on until the next command.");
}

// -----------------------------
// Take one reading only
// -----------------------------
void takeOneReading() {
  ledsOff();

  Serial.println();
  Serial.println("ONE READING");

  averageReadings(1);
  printReadings();

  Serial.println("-----------------------------");

  ledsOff();
}

// -----------------------------
// Setup
// -----------------------------
void setup() {
  pinMode(GREEN_LED_PIN, OUTPUT);
  pinMode(RED_LED_PIN, OUTPUT);

  ledsOff();

  Serial.begin(115200);
  delay(1000);

  Serial.println("SheenSnap Version 1");
  Serial.println("Starting TCS34725 sensor...");

  if (!tcs.begin()) {
    Serial.println("TCS34725 sensor not found.");
    Serial.println("Check VIN, GND, SDA and SCL wiring.");

    ledsOff();

    while (true) {
      delay(100);
    }
  }

  Serial.println("TCS34725 sensor connected.");
  Serial.println();
  Serial.println("Commands:");
  Serial.println("b = calibrate clean water");
  Serial.println("t = test sample");
  Serial.println("r = take one reading");
  Serial.println();

  ledsOff();
}

// -----------------------------
// Main loop
// -----------------------------
void loop() {
  // Do not turn LEDs off here.
  // This allows the final result LED to remain on.

  if (Serial.available() > 0) {
    char command = Serial.read();

    if (command == 'b' || command == 'B') {
      calibrateCleanWater();
    }

    else if (command == 't' || command == 'T') {
      testSample();
    }

    else if (command == 'r' || command == 'R') {
      takeOneReading();
    }
  }
}
