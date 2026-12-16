# Fairway Fusion golf launch monitor

University of Florida Computer Engineering senior design team project, in progress. The system is designed to estimate ball speed, launch angle, and spin from calibrated views and controlled optical timing.

## My contributions

- Built the dual-IMX296 camera preview and evidence-capture bench on Raspberry Pi 5. I kept the acquisition path independent of the OpenCV tracker so detection and display could run without blocking frame capture.
- Implemented stationary ball acquisition, moving and airborne candidate tracking, and optical tee-departure triggering. I used saved image sequences and per-camera sensor timestamps to diagnose missed detections and capture gaps.
- Developed Pico 2 W timing and capture-reporting features, including PIO-controlled camera trigger edges and bounded strobe pulses.

The bench currently demonstrates real-image capture and ball tracking, including practice chips. Final speed, launch angle, and spin accuracy remain to be validated against a reference system.

[Team repository](https://github.com/giancarlov0729/fairway-fusion) · [Camera bench source](https://github.com/giancarlov0729/fairway-fusion/tree/fix/bench-ball-detection) · [Optical tee-departure implementation](https://github.com/giancarlov0729/fairway-fusion/commit/379aca4)
