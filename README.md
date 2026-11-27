# Generation of Robots
Gesture-Controlled Otto Humanoid
​
Team: Generation of Robots
Status: Project Proposal
​
Project Overview                                                                                                                
​
    A compact Otto-style bipedal humanoid robot (smaller than half a human arm) featuring two articulated legs, movable arms, and a movable head.
​Recognizes predefined hand gestures using computer vision and responds with expressive walking motions, dances, and physical gestures in real time.                                                                                                      
​
How It Works                              

​Gesture Detection: Captures live hand frames via camera and classifies the target gesture.
​Command Transmission: Sends the recognized gesture command to the microcontroller.
​Physical Reaction: Coordinates multi-servo movements across the legs, feet, arms, and head to walk, turn, or perform expressive reactions.
​Preliminary Tools & Stack
​Software & Vision: Python, OpenCV, MediaPipe, NumPy.
​Embedded & Control: Arduino Nano / Uno or ESP32 (C/C++) with an I/O expansion shield.
​Hardware: Micro servo motors (SG90/MG90S — typically 6 servos for legs, feet, and arms), 3D-printed Otto Humanoid chassis, and a rechargeable battery pack.

​Execution Plan

​Phase 1: Define target hand gestures and their mapped humanoid reactions (walking, waving, nodding, etc.).
​Phase 2: Build and test the computer vision gesture recognition pipeline.
​Phase 3: 3D-print/assemble the Otto Humanoid frame, calibrate servo angles, and program basic gait motions.
​Phase 4: Integrate vision commands with the microcontroller and perform end-to-end testing.

​Team Members

​Member 1 — Computer Vision
​Member 2 — Embedded Control & Servo Calibration
​Member 3 — Mechanical Assembly & Wiring
​Member 4 — Integration & Documentation
