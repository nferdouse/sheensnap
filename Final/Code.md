#include <Wire.h>
#include "Adafruit_TCS34725.h"

// -----------------------------
// Pin connections
// -----------------------------
const int GREEN_LED_PIN = 6;  // NORMAL
const int RED_LED_PIN   = 7;  // POSSIBLE SHEEN

// -----------------------------
// Detection setting
// -----------------------------
const float SHEEN_THRESHOLD = 0.010;

// TCS34725 sensor
Adafruit_TCS34725 tcs(
  TCS34725_INTEGRATIONTIME_50MS,
  TCS34725_GAIN_4X
);

// Clean-water baseline
float baselineRed = 0.0;
float baselineGreen = 0.0;
float baselineBlue = 0.0;
bool calibrated = false;

// -----------------------------
// Turn both LEDs off
// -----------------------------
void ledsOff() {
  digitalWrite(GREEN_LED_PIN, LOW);
  digitalWrite(RED_LED_PIN, LOW);
}

// -----------------------------
// Structure for one colour reading
// -----------------------------
struct ColourReading {
  uint16_t rawRed;
  uint16_t rawGreen;
  uint16_t rawBlue;
  uint16_t clear;
  float red;
  float green;
  float blue;
};

// -----------------------------
// Take one sensor reading
// -----------------------------
ColourReading readSensor() {
  ColourReading reading;

  uint32_t red;
  uint32_t green;
  uint32_t blue;
  uint32_t clear;

  tcs.getRawData(&red, &green, &blue, &clear);

  reading.rawRed = red;
  reading.rawGreen = green;
  reading.rawBlue = blue;
  reading.clear = clear;

  float total = (float)red + (float)green + (float)blue;

  if (total > 0) {
    reading.red = red / total;
    reading.green = green / total;
    reading.blue = blue / total;
  } else {
    reading.red = 0;
    reading.green = 0;
    reading.blue = 0;
  }

  return reading;
}

// -----------------------------
// Print one reading
// -----------------------------
void printReading(ColourReading reading) {
  Serial.print("Raw Red: ");
  Serial.println(reading.rawRed);

  Serial.print("Raw Green: ");
  Serial.println(reading.rawGreen);

  Serial.print("Raw Blue: ");
  Serial.println(reading.rawBlue);

  Serial.print("Clear brightness: ");
  Serial.println(reading.clear);

  Serial.print("Normalised Red: ");
  Serial.println(reading.red, 4);

  Serial.print("Normalised Green: ");
  Serial.println(reading.green, 4);

  Serial.print("Normalised Blue: ");
  Serial.println(reading.blue, 4);
}

// -----------------------------
// Take the average of several readings
// -----------------------------
ColourReading averageReading(int numberOfReadings) {
  ColourReading average;

  uint32_t totalRawRed = 0;
  uint32_t totalRawGreen = 0;
  uint32_t totalRawBlue = 0;
  uint32_t totalClear = 0;

  float totalRed = 0;
  float totalGreen = 0;
  float totalBlue = 0;

  for (int i = 0; i < numberOfReadings; i++) {
    ColourReading current = readSensor();

    totalRawRed += current.rawRed;
    totalRawGreen += current.rawGreen;
    totalRawBlue += current.rawBlue;
    totalClear += current.clear;

    totalRed += current.red;
    totalGreen += current.green;
    totalBlue += current.blue;

    delay(100);
  }

  average.rawRed = totalRawRed / numberOfReadings;
  average.rawGreen = totalRawGreen / numberOfReadings;
  average.rawBlue = totalRawBlue / numberOfReadings;
  average.clear = totalClear / numberOfReadings;

  average.red = totalRed / numberOfReadings;
  average.green = totalGreen / numberOfReadings;
  average.blue = totalBlue / numberOfReadings;

  return average;
}

// -----------------------------
// Calibrate clean water
// -----------------------------
void calibrateCleanWater() {
  ledsOff();

  Serial.println();
  Serial.println("CLEAN-WATER CALIBRATION");
  Serial.println("Place clean water in the chamber.");
  Serial.println("Close the box.");
  Serial.println("Keep the cup and sensor still.");
  Serial.println("Taking readings...");

  delay(1500);

  ColourReading cleanReading = averageReading(10);

  baselineRed = cleanReading.red;
  baselineGreen = cleanReading.green;
  baselineBlue = cleanReading.blue;

  Serial.println();
  Serial.println("CALIBRATION COMPLETE");
  Serial.print("Baseline Red: ");
  Serial.println(baselineRed, 4);

  Serial.print("Baseline Green: ");
  Serial.println(baselineGreen, 4);

  Serial.print("Baseline Blue: ");
  Serial.println(baselineBlue, 4);

  calibrated = true;

  ledsOff();
}

// -----------------------------
// Test a sample
// -----------------------------
void testSample() {
  ledsOff();

  if (!calibrated) {
    Serial.println();
    Serial.println("Please calibrate clean water first.");
    Serial.println("Send the letter b.");
    return;
  }

  Serial.println();
  Serial.println("SAMPLE TEST");
  Serial.println("Place the test sample in the same position.");
  Serial.println("Close the box.");
  Serial.println("Keep the cup and sensor still.");
  Serial.println("Taking readings...");

  delay(1500);

  ColourReading sample = averageReading(5);

  printReading(sample);

  float difference = sqrt(
    pow(sample.red - baselineRed, 2) +
    pow(sample.green - baselineGreen, 2) +
    pow(sample.blue - baselineBlue, 2)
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
}

// -----------------------------
// Take a reading without detection
// -----------------------------
void takeOneReading() {
  ledsOff();

  Serial.println();
  Serial.println("ONE READING");

  ColourReading reading = averageReading(1);
  printReading(reading);

  Serial.println("-----------------------------");
  ledsOff();
}

// -----------------------------
// Arduino setup
// -----------------------------
void setup() {
  pinMode(GREEN_LED_PIN, OUTPUT);
  pinMode(RED_LED_PIN, OUTPUT);

  ledsOff();

  Serial.begin(115200);
  delay(1000);

  Serial.println("SheenSnap Version 1");
  Serial.println("TCS34725 sensor starting...");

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
// Main program
// -----------------------------
void loop() {
  ledsOff();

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
