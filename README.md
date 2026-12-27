# AI Face Recognition Door Unlocking & Monitoring System

🏆 **Patent Published**

- **Title:** DocOnWire: AI-Based Face Recognition Door Unlocking and Monitoring System
- **Application No.:** 202641013137 A (India)
- **Filed:** 06 Feb 2026 · **Published:** 20 Feb 2026
- **Applicant:** QIS College of Engineering & Technology, Ongole, Andhra Pradesh
- **Inventors:** Meruva Rama, Goli Revanth, Gumma Vyshanavi, **Kuruba Sanjay**, Ponnam Rishi Manjula
- 📄 [View the published patent application](docs/Patent-Application-202641013137-DocOnWire.jpg)

Real-time, AI-powered door access control that replaces vulnerable lock-and-key systems with secure, hands-free facial authentication.

## Problem
Conventional lock-and-key mechanisms, smart doorbells, and video surveillance are costly, complex, and susceptible to breaches. Lost or duplicated keys create ongoing security risks, and existing systems offer little convenience.

## Solution
An AI-powered face-recognition system performs real-time image capture and processing on the **Kendryte K210** edge-AI module. When a face match is found, an **Arduino-controlled solenoid lock** triggers the door's unlocking mechanism — seamless, secure, hands-free access.

## How It Works
1. The K210 module captures images of the person at the door in real time.
2. Facial recognition authenticates the person against enrolled faces.
3. On a successful match, Arduino drives the solenoid lock to unlock the door.
4. Unauthorised faces are denied access.

## Key Features
- Real-time facial authentication on edge hardware (Kendryte K210)
- Arduino-controlled solenoid locking mechanism
- Hands-free access — no keys to lose, copy, or forget
- Designed to prevent unauthorised access while addressing privacy and vulnerability concerns in traditional locks

## Tech Stack
- Kendryte K210 (edge AI / image processing)
- Arduino
- Solenoid lock mechanism
- Facial recognition

## Outcome
The system significantly improves security and convenience over conventional locking — particularly for users who may misplace keys or need hands-free access. This work has resulted in a **published patent**.
