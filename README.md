# Generation of Robots
​
Team: Generation of Robots
Status: Project Proposal
​
Project Overview                                                                                                                
​
​
Instinct, [12/2/2026 7:47 PM]
# WALL-E Gesture-Controlled Robot

A small, standalone WALL-E style robot that you control with hand gestures and voice commands. All vision and voice processing runs on the robot itself. No PC, phone, or cloud service is needed while it runs.

Course project: Computer Vision and Robotics.

## Idea

Most hobby robots are driven by a remote or a phone app. We wanted a robot that reacts to you the way a character would: you wave, point, or speak, and it understands and responds with movement. WALL-E is a good fit because his expressive head and arms make gestures easy to see and fun to show off.

The robot looks at you through its camera, recognizes a gesture or a spoken command, and turns that into motion: driving on tracks, turning its head, and moving its arms.

## Features

- Gesture recognition from the onboard camera, running on the ESP32-S3 itself
- Offline voice commands using an I2S microphone
- Tracked drive (two geared motors) for forward, backward, and turning
- Three servos: head and two arms, for expressive movement
- Battery powered and rechargeable over USB-C
- Small 3D-printed body, about 13 cm tall
- Optional: speaker for WALL-E style sound replies, and a microSD card for logs or sound files

## Hardware

| Part | Role |
|---|---|
| ESP32-S3-CAM N16R8 (with camera) | Main controller and camera. Runs vision and voice processing |
| 3x MG90S micro servo | Head and two arms |
| PCA9685 16-channel PWM driver (I2C) | Drives the servos and sets motor speed, saves GPIO pins |
| 2x N20 gear motor, 6 V, about 100 RPM | Left and right tracks |
| TB6612FNG motor driver | Direction control for the two motors |
| INMP441 I2S microphone | Voice commands |
| Flat LiPo battery, 3.7 V, about 1000 mAh, with protection circuit | Power |
| TP4056 charger module (USB-C) | Charges the battery |
| XL6009 boost converter | Raises the battery voltage to a stable 5 V for the board and servos |
| 1000 uF capacitor | Smooths the 5 V rail when servos and motors start |
| MAX98357A I2S amplifier + small speaker (optional) | Sound replies |
| microSD card (optional) | Storage for logs or audio |

Body: "WALL-E ARDUINO ROBOT" 3D model from Cults, printed at about 13 cm. Inside space is roughly 74 x 70 x 50 mm, so parts are chosen to be small. Check fit before printing at 100% or scaled up to 110%.

## How it works

```
Camera ──► ESP32-S3 ──► gesture recognition ──┐
                                               ├─► command ──► motion
Mic ─────► ESP32-S3 ──► voice command ────────┘

command ──► PCA9685 ──► 3x servos (head, arms) + motor speed
command ──► TB6612FNG ──► 2x N20 motors (tracks)
```

1. **Capture.** The camera streams frames to the ESP32-S3. The microphone streams audio over I2S.
2. **Recognize.** A small neural network on the ESP32-S3 classifies the gesture in each frame. In parallel, a keyword-spotting model listens for a short set of voice commands. Both run on-device. The ESP32-S3 has vector instructions and 8 MB of PSRAM, which makes this possible.
3. **Decide.** A simple state machine maps each recognized gesture or word to an action, for example open hand = stop, point left = turn left, wave = wave back.
4. **Act.** The ESP32-S3 sends I2C commands to the PCA9685, which drives the servos and sets the motor speed. Direction pins on the TB6612FNG choose forward or reverse for each track.
5. **Respond (optional).** The robot can play a sound through the amplifier and speaker.

### Power

A single LiPo cell feeds the XL6009 boost converter, which makes 5 V for the board, servos, and motor driver. The TP4056 charges the cell over USB-C. A capacitor on the 5 V rail reduces voltage dips when servos and motors start, which could otherwise reset the board. Set the boost converter to 5 V with a multimeter before connecting anything. A 1000 mAh cell should run the robot for under an hour (rough estimate, not measured).

## Pin plan (design intent, not yet verified)

The camera uses most of the ESP32-S3-CAM's GPIO pins, so only a few remain. This is our plan. Check it against the pinout of the exact board you have before wiring.

| Function | Pins needed | Notes |
|---|---|---|
| PCA9685 (I2C) | 2 (SDA, SCL) | Controls all servos and motor PWM |
| TB6612FNG direction | 4 | PWM comes from the PCA9685 |
| INMP441 (I2S) | 3 (SCK, WS, SD) | |
| MAX98357A (I2S, optional) | 1 to 3 | Can share the clock pins with the microphone if the code allows |
| microSD (optional) | uses the board's SD pins | Dropping it frees some GPIOs |

Free GPIOs reported for similar boards (unverified for ours): 1, 14, 21, 41, 42, 47. If pins run short, drop the speaker first.

## Setup

1. **Print the body** from the Cults "WALL-E ARDUINO ROBOT" model. Test-fit the electronics before final assembly.
2. **Wire** the parts using the pin plan above. Share a common ground between all modules.
3. **Power check.** Adjust the XL6009 to 5 V with a multimeter, then connect the board.
4. **Install the toolchain.** Arduino IDE or PlatformIO with the ESP32 board package (Arduino-ESP32). Select an ESP32-S3 board with PSRAM enabled.
5. **Install libraries.** Adafruit PWM Servo Driver (PCA9685), ESP32 camera driver (esp32-camera), and the ESP-IDF I2S driver. Add the TinyML or Edge Impulse library used for the models.
6. **Flash** the firmware from `firmware/` (see the folder layout below).
7. **Calibrate** servo end positions and the camera view, then test each gesture.

Suggested repo layout:

```
firmware/     ESP32-S3 code
models/       gesture and voice models, training notebooks
hardware/     wiring diagram, 3D print notes
docs/         report, images, demo video
```

## Status

- [ ] Parts ordered
- [ ] Body printed
- [ ] Wiring and power tested
- [ ] Servos and motors working
- [ ] Gesture recognition working
- [ ] Voice commands working
- [ ] Final demo

## Team

| Name | Role |
|---|---|
| (name) | (role) |
| (name) | (role) |
| (name) | (role) |

## Credits and license

- 3D body: "WALL-E ARDUINO ROBOT" on Cults. Follow the model's license terms.
- WALL-E is a character owned by Disney/Pixar. This is a non-commercial educational project.
- License: (choose one, for example MIT)
