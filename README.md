# 60 GHz Radar Presence Detection and Object Classification

This project uses 60 GHz frequency-modulated continuous-wave (FMCW) radar to detect people and vehicles in a defined zone without capturing images.

The detector reports **presence** separately from **object class**, **radial motion**, and **count**. For example, a controller can respond as soon as someone enters the zone, even when the radar cannot distinguish a cyclist from a pedestrian.

This repository contains design notes, a signal processing diagram, and a synthetic example. Firmware and recorded sensor data are outside its scope.

## How detection works

![Illustrative radar pipeline showing frequency sweeps, a return inside the selected distance interval, and an occupancy change over time](pipeline-architecture.svg)

1. **Acquire radar frames.** The sensor transmits short frequency sweeps called chirps. It mixes the echoes with the transmitted signal, and the microcontroller reads the resulting samples in frames.
2. **Estimate range.** A fast Fourier transform (FFT) separates the signal into frequency bins that correspond to distance intervals. The detector evaluates only the bins within the selected range.
3. **Confirm presence.** Comparing returns over several frames helps distinguish a sustained change from a brief noise spike. Waiting for more evidence can reduce false alerts, but it also delays the response.
4. **Describe the target.** Phase changes across chirps reveal motion toward or away from the sensor. Motion and echo strength can also suggest a broad object class when the evidence is clear.

## Example event

In this synthetic example, the sensor detects one approaching target. The application can use the occupancy flag while the object's class remains unknown.

```json
{
  "occupied": true,
  "estimated_count": 1,
  "radial_motion": "approaching",
  "object_class": "unknown"
}
```

## What to test

| Scenario | What to check |
| --- | --- |
| Motion outside an empty zone | Record false alerts per hour. |
| A person enters, pauses, then leaves | Measure entry and exit delays. Check whether the detector reports the zone as occupied throughout the pause. |
| A target moves across the sensor's view | Check for incorrect direction reports when the distance to the sensor barely changes. |
| A pedestrian and a slow cyclist pass separately | Record how often the detector confuses the two classes. Their speed and echo strength can overlap. |
| Two people walk side by side | Check the count independently of presence. Targets at similar ranges and speeds can appear as a single return. |

## Embedded design considerations

A microcontroller can read radar frames over SPI and process them in C or C++ using a digital signal processing library. Two constraints guide the choice of frame size.

- **Memory.** Allow space for the input samples, FFT workspace, and state retained between frames.
- **Timing.** Measure acquisition and processing time under load. If frames arrive faster than the controller can process them, even a large buffer will eventually fill.
