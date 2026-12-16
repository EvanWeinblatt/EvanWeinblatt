# Fairway Fusion golf launch monitor

I lead Fairway Fusion, an in-progress University of Florida Computer Engineering capstone. The prototype captures short chip shots with two global-shutter cameras. Final speed, launch angle, and spin accuracy still require comparison against a reference system.

[Watch the hands-free chip demo and see the measured carry trial](https://github.com/EvanWeinblatt/fairway-fusion#prototype-demo).

## My contributions

- Built the dual-IMX296 camera preview and recording bench on Raspberry Pi 5. OpenCV detection and display run independently of frame capture.
- Implemented stationary ball acquisition, airborne tracking, and optical tee-departure triggering. Diagnosed missed detections and capture gaps using recorded sequences and per-camera timestamps.
- Developed Pico 2 W PIO timing for camera triggers and bounded strobe pulses. I'm soldering and wiring the pulsed IR LED driver board for synchronized lighting and integrating a sound sensor for impact-triggered capture.

## Code and hardware

- [Camera bench source](https://github.com/EvanWeinblatt/fairway-fusion/blob/fix/bench-ball-detection/scripts/camera_bench.py)
- [Pico trigger and strobe timing](https://github.com/EvanWeinblatt/fairway-fusion/blob/fix/bench-ball-detection/firmware/pico_usb/capture.pio)
- [Camera assembly and bench demo guide](https://github.com/EvanWeinblatt/fairway-fusion/blob/fix/bench-ball-detection/docs/camera_first_demo.md)
- [Full project repository](https://github.com/EvanWeinblatt/fairway-fusion)
