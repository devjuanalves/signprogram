# LED Sign Vision Inspector

Industrial computer vision system for automatic LED/pixel fault detection in electronic traffic signs.

---

# 📌 Overview

This project was created to automate the inspection process of LED traffic signs using computer vision.

The system analyzes the sign through a camera in real time and identifies:

- Dead pixels
- Weak pixels
- Unstable LEDs
- Missing activations
- Pattern inconsistencies

The goal is to reduce human visual fatigue and improve inspection reliability during manufacturing and maintenance processes.

---

# 🚦 Problem

Manual inspection of LED signs is extremely repetitive and visually exhausting.

Human operators may experience:

- Eye fatigue
- False positives
- Missed dead pixels
- Brightness adaptation
- Inconsistent inspections

This project aims to solve these issues through automated visual analysis.

---

# 🧠 System Architecture

The system works in two main stages.

---

## 1. Structural Calibration

Using an image of the sign turned OFF, the system detects:

- All LED positions
- Hole coordinates
- Grid structure
- Pixel map

Result:

```text
LED 0 → (x, y)
LED 1 → (x, y)
LED 2 → (x, y)
