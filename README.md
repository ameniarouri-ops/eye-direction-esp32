# ESP32 Eye-Direction Classifier — Simulation Prototype

[![Circuit consistency](https://github.com/ameniarouri-ops/eye-direction-esp32/actions/workflows/circuit-check.yml/badge.svg)](https://github.com/ameniarouri-ops/eye-direction-esp32/actions/workflows/circuit-check.yml)

A small ESP32 prototype that classifies a relative left, centre or right direction from two analog inputs. The current Wokwi circuit uses two potentiometers as **simulated sensor signals**; it does not measure a person's eyes.

> **Status:** simulation-stage learning project. No real infrared eye sensors, real participant data, clinical use or validated eye-tracking accuracy are claimed.

## How it works

1. Read the two analog channels and average 10 samples per channel.
2. Calibrate three reference positions at startup: LEFT, CENTER and RIGHT.
3. Calculate the difference between the left and right readings.
4. Compare that difference with the calibrated thresholds.
5. Display the selected direction on one of three LEDs and emit a CSV-formatted serial record.

The thresholds are calculated from the recorded calibration averages. Hold each simulated position steady when prompted in the serial monitor.

## Hardware and pin mapping

| Function | ESP32 GPIO |
|---|---:|
| Left analog input | 34 |
| Right analog input | 35 |
| LEFT indicator LED | 25 |
| CENTER indicator LED | 26 |
| RIGHT indicator LED | 27 |

The Wokwi diagram uses two potentiometers, three LEDs and 220 Ω resistors. See [diagram.json](diagram.json). GitHub Actions checks the diagram JSON and verifies that the firmware GPIO definitions appear in the wiring.

## Run in Wokwi

1. Open the repository in the Wokwi VS Code extension or recreate the circuit from [diagram.json](diagram.json).
2. Build and start the ESP32 simulation.
3. Open the serial monitor at **115200 baud**.
4. Follow the calibration prompts for LEFT, CENTER and RIGHT.
5. Adjust the two potentiometers to produce different relative readings.
6. Observe the LEDs and serial output.

The serial stream has the columns:

`time_ms,left,right,diff,label,source`

The `source` field is currently hard-coded to `simulated`.

## Code

- [`sketch.ino`](sketch.ino) — calibration, analog sampling, threshold classification, LED output and serial logging.
- [`diagram.json`](diagram.json) — Wokwi ESP32 circuit.
- [`data.csv`](data.csv) and [`data_simulated.csv`](data_simulated.csv) — small example data files; they are not a validated real-world eye dataset.

## Current limitations and next steps

- Potentiometers are proxies for sensor signals, not eye sensors.
- Threshold classification is a simple rule-based baseline, not a trained ML model.
- No real eye-sensor calibration, participant study or accuracy evaluation is included.
- The firmware does not currently implement a data-driven ML classifier.

A future hardware phase could integrate suitable IR sensors, document the sensor geometry and calibration procedure, collect consented labelled data, and evaluate a model on subject-independent splits.

## Learning outcomes

- ESP32 analog input acquisition.
- Averaging to reduce short-term reading variation.
- Calibration from reference measurements.
- Threshold-based classification and GPIO output.
- CSV-style serial telemetry for later analysis.
