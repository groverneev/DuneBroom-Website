---
title: "Technical architecture"
description: "The hardware and software behind DuneBroom: a tracked rover with a downward-facing camera on a forward boom, a Raspberry Pi 5 that captures and analyzes each survey, and an Arduino for motor control and safety, all for under $350."
---

DuneBroom is built to be cheap and simple to copy. The rover, camera, computer and electronics are budgeted at **under $350** in total, and a survey needs no internet connection.

## Chassis and camera mount

### Tracked chassis

An off-the-shelf tracked chassis with two geared 12 V DC motors (45:1, 150 RPM). Tracks spread the rover's weight on soft sand. The chassis is the only part carried over from the earlier version of DuneBroom.

### Mast and boom

A PVC mast rises from the front of the chassis, and a boom reaches forward from it. A Logitech C920 webcam hangs from the end of the boom, facing straight down. This puts the camera's view ahead of the tracks, so debris is photographed before the rover can drive over it or move it. The camera is glued in place 27 cm above the ground, where each photo covers 37 × 21 cm.

## Onboard computing

### Raspberry Pi 5

The Raspberry Pi 5 is the rover's main computer. During a survey it plans the lanes, sends drive commands to the Arduino over USB serial, and saves locked-exposure photos with odometry. Afterwards it runs ground-shift measurement, debris detection, duplicate removal and the density calculation on the saved survey. An active cooler keeps it from throttling under full load. If detection proves too slow on the Pi, the same code can run that step on a laptop.

### Arduino

An Arduino Uno runs the motor-control firmware. It drives the left and right tracks through an I2C motor driver board and counts wheel-encoder pulses so the rover can drive set distances. The Arduino also owns safety: it stops the motors if a track stalls or if it stops hearing from the Pi for 600 ms.

### Sensors and power

An LSM9DS1 gyro, mounted on the chassis and read by the Pi, keeps turns at lane ends accurate. Skid turns judged by the encoders alone vary by about ±10%; with the gyro, turns on a hard floor land within 1.5°. The motors run on an 11.1 V battery pack. The Pi has its own battery on a UPS HAT, which lasts about two hours. The survey stops and saves before either battery runs low.

## Debris detection model

### Why a trained detector

Simple rule-based image processing can't reliably tell varied litter apart from shells, rocks and seaweed. An object detection model can.

### Zero-shot models came first

DuneBroom first tried zero-shot, open-vocabulary detectors. These models find objects from a text prompt such as "bottle cap" or "plastic wrapper" without any extra training. Several were compared, including OWLv2, YOLO-World, Grounding DINO, SAM 3 and YOLOE. YOLOE gave the cleanest results, but it needed 4 to 15 seconds per photo on the Pi and struggled with thin plastic.

### A small trained model

DuneBroom now uses its own small YOLO11 models, trained off the rover on public photo sets: [TACO](https://arxiv.org/abs/2003.06975) (close-up litter) and [BePLi v2](https://doi.org/10.17882/96963) (plastic on beaches, from JAMSTEC). On 150 TACO photos kept out of training, the best of them scores an F1 of 0.56, against 0.42 for YOLOE. The model currently on the Pi takes about a quarter of a second per photo.

On simulated surveys, the trained models find about 90% of the litter. Most of their mistakes are natural objects counted as trash. In a test with shells pasted onto beach photos, they took 39–51% of the shells for trash. A training set that includes shells as "not trash" has been built to bring that down.

None of these numbers come from a real beach survey yet. Labeled photos from the rover's own camera on sand will decide which model is used and will be added to its training.

### Keeping evaluation honest

Photos are grouped by capture session. Every image used to test the design criteria comes from separate sessions with new debris layouts and is never used for training or tuning.

## Software stack

- **Rover:** Python, OpenCV, NumPy and pySerial
- **Detection:** PyTorch and Ultralytics (YOLO11), plus Hugging Face Transformers for the zero-shot comparisons
- **Firmware:** Arduino C++, built and flashed from the Pi with arduino-cli
