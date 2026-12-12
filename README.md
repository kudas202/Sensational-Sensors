# Sensational Sensors

A personal investigation into how well low-cost robot sensors measure distance, when those measurements go wrong, and whether calibration can make them more useful.

## The problem

Many low-cost robots rely on distance sensors, but a sensor's reading is not always the true distance. Errors can be systematic and measurable, rather than random noise alone. Ultrasonic sensors may struggle with soft or angled surfaces; infrared sensors can be affected by target reflectivity, color, and ambient light; and time-of-flight sensors can also be affected by factors such as strong sunlight, target properties, and operating range.

These are factors to test, not assumptions that every sensor will behave the same way. The results can depend on the specific sensor, target, environment, and setup.

## Investigation question

**How accurately can a low-cost robot measure distance, what conditions cause errors, and can a correction model improve the measurements enough to change the robot's behavior?**

## Planned investigation

- Compare sensor readings with a known reference distance.
- Test repeatable distances under different conditions, such as target angle, surface material and color, and ambient lighting.
- Record the sensor, setup, conditions, reference distance, and measured distance for each trial.
- Repeat trials to distinguish consistent bias from measurement variation.
- Use the collected data to evaluate whether calibration or a correction model improves accuracy on measurements it was not fitted to.
- If practical, compare the robot's behavior before and after applying the correction.

The sensor models, test conditions, and results will be added as the project develops. No results are claimed yet.

## Project updates

This README will document the experiment, methods, data, and findings. The project is currently in the planning and investigation stage.