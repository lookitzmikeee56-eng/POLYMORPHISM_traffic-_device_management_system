# Smart City Traffic Devices

A simple Python OOP exercise demonstrating **polymorphism** through a smart city traffic control system.

## Problem

A smart city uses intelligent traffic devices. Every device receives the command `activate()`, but each device performs a different task depending on its type.

## Requirements

- A parent class `TrafficDevice`
- Child classes: `TrafficLight`, `SpeedCamera`, `PedestrianSignal`
- Each child class overrides `activate()` with its own behavior
- One object of each class is created, stored in a list, and activated **without checking their types**
- A new `EmergencySiren` class can be added **without modifying the activation loop**

## Structure

```
TrafficDevice (parent)
├── TrafficLight
├── SpeedCamera
├── PedestrianSignal
└── EmergencySiren
```

## How it works

- `TrafficDevice` defines `activate()` as a placeholder method, guaranteeing every subclass has it.
- Each subclass **overrides** `activate()` with its own specific behavior.
- All device objects are stored together in a single list (`devices`), even though they are different classes.
- The `for` loop calls `device.activate()` on each object. It works purely because every object has an `activate()` method — the loop never needs to know or check which specific class an object belongs to. This is **polymorphism**: one interface, many implementations.
- `EmergencySiren` was added later, but since it also inherits from `TrafficDevice` and overrides `activate()`, it fits directly into the existing list and loop with zero changes required.

## Running the program

```bash
python traffic_devices.py
```

### Expected output

```
Traffic light activated: cycling through Red, Yellow, Green.
Speed camera activated: monitoring vehicle speed.
Pedestrian signal activated: displaying Walk/Don't Walk.
Emergency siren activated: sounding alarm and flashing lights.
```

## Files

- `traffic_devices.py` — main program with all classes and the activation loop
