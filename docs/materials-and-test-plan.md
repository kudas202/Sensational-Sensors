# Sensational Sensors — Parts and Test Equipment

## Project Purpose

Compare the HC-SR04, VL53L1X, and Sharp GP2Y0A21YK0F distance sensors across several materials and measurement conditions.

## Main Components

- Arduino Uno
- Breadboard and jumper wires
- Angle jig
- Adjustable sensor mount
- USB cable
- External power supply, if needed

## Sensors

| Sensor | Type | Approx. Price | Typical Applications |
|---|---|---:|---|
| HC-SR04 | Ultrasonic | $5 | Rigid surfaces and longer-range detection |
| VL53L1X | Time-of-flight/laser | $15 | Fast, precise, short-range measurements |
| Sharp GP2Y0A21YK0F | Infrared triangulation | $9 | Short-range analog distance measurements |

### HC-SR04 Ultrasonic Sensor

- Measures distance using reflected sound waves.
- Performance may vary with soft, angled, or sound-absorbing surfaces.
- Can be purchased for approximately $5 on SparkFun.

Product page: https://www.sparkfun.com/ultrasonic-distance-sensor-hc-sr04.html

### VL53L1X Time-of-Flight Sensor

- Uses a laser-ranging sensor and is generally less sensitive to surface color than infrared triangulation sensors.
- Requires compatible Arduino libraries and the appropriate I²C wiring.
- Can be purchased for approximately $15 on Adafruit.

Product page: https://www.adafruit.com/product/3967

### Sharp GP2Y0A21YK0F Infrared Sensor

- Uses infrared light and analog output.
- Accuracy may depend strongly on surface reflectivity, color, and angle.
- Can be purchased for approximately $9 on Amazon.

Product page: https://www.amazon.com/clp/B07X3GZHNT

## Test Surfaces

- Cardboard
- Acrylic
- Foam
- Cloth
- Bare aluminum
- Matte black paper

## Test Jig Requirements

The angle jig should allow the sensor to be:

- Positioned at a fixed height
- Mounted at several angles
- Rotated or moved at consistent intervals
- Positioned at known distances from the test surface

Use the same mounting position and lighting for each sensor whenever possible.

## Planned Measurements

Record the following for every sensor and surface combination:

- Sensor type
- Surface material
- Surface angle
- Actual distance
- Measured distance
- Repeated trial number
- Environmental temperature
- Lighting conditions
- Time of measurement
- Any setup notes or observed errors

Record at least three or five trials at each distance and calculate:

- Average measured distance
- Absolute error
- Percent error
- Standard deviation
- Minimum and maximum readings
- Percentage of failed or out-of-range readings

## Safety Notes

- Do not look directly into the VL53L1X emitter.
- Verify sensor voltage requirements before connecting them to the Arduino.
- Check wiring diagrams before supplying power.
- Keep the test area clear of loose wiring and moving jig components.

## Notes

- Prices and availability may change and should be confirmed before purchase.
- Measurements should be conducted under consistent conditions for a fair comparison.
