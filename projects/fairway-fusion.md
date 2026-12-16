# Fairway Fusion golf launch monitor

I lead Fairway Fusion, my in-progress University of Florida Computer Engineering senior design project. The system is designed to estimate ball speed, launch angle, and spin using calibrated camera views and controlled optical timing.

## My contributions

- Built the dual-IMX296 camera preview and recording bench on Raspberry Pi 5. I kept acquisition independent of the OpenCV tracker so detection and display could run without blocking frame capture.
- Implemented stationary ball acquisition, moving and airborne tracking, and optical tee-departure triggering. I used saved image sequences and per-camera sensor timestamps to diagnose missed detections and capture gaps.
- Developed Pico 2 W timing and capture-reporting features, including PIO-controlled camera triggers and bounded strobe pulses.

The bench currently demonstrates real-image capture and ball tracking, including practice chips. Final speed, launch angle, and spin accuracy remain to be validated against a reference system.

[Source repository](https://github.com/EvanWeinblatt/fairway-fusion) · [Camera bench branch](https://github.com/EvanWeinblatt/fairway-fusion/tree/fix/bench-ball-detection)
