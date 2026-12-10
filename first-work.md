# First piece of work: SheenSnap prototype design

## What it demonstrates

SheenSnap uses UV illumination and colour/reflectance measurements inside a dark chamber to flag a possible oil sheen in a seawater sample. It gives an immediate screening result so a suspected spill can be photographed, repeated and reported quickly.

## Prototype blocks

1. Sample cup: clean seawater or a controlled water sample with a tiny amount of cooking oil.
2. Dark chamber: a cardboard/foam-board or plastic box lined with black paper to block sunlight.
3. UV LED: illuminates the water surface.
4. TCS34725 sensor: measures reflected spectral channels.
5. Arduino-compatible UNO: reads the sensor and applies the threshold.
6. Laptop: Arduino Serial Monitor displays the result and readings.

## Evidence to collect

- Five or more readings of clean-water control.
- Five or more readings of the prepared sheen sample.
- Mean, range, and a chosen threshold.
- Photos/video of the device and test procedure.
- Notes on lighting, distance, sample volume and limitations.

## Safety and interpretation

Use only a tiny amount of cooking oil for demonstration, keep it away from drains, and dispose of samples. SheenSnap is an early-warning screen; a positive result must be repeated and confirmed by the relevant authority.
