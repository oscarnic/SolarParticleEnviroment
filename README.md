# 🪐 Solar Particle Environment

An interactive, 3D WebGL space simulation that maps real-time planetary positions using live astronomical data, hand-tracking controls, and physics-based particle rendering.

## Core Features

* **Live Planetary Mapping:** Uses the Astronomy Engine to compute exact coordinates for the planets based on the current calendar date.
* **Hand Tracking Interface:** Built-in support for MediaPipe Hands. You can rotate the viewport with an open palm or cycle through focused bodies by making a fist.
* **Dynamic Coordinate System:** Instantly toggle between metric and imperial telemetry readouts on the live telemetry data cards.
* **Interactive Targeting:** Selection system with a custom vector projection connector line that tethers focused bodies directly to your sidebar workspace.
* **Performance Control Engine:** Switch between dense, high-count point clouds and low-overhead solid geometry models with a single click.

## Tech Stack

* Three.js (r128) for WebGL scene building
* MediaPipe (Hands & Camera Utils) for real-time tracking
* Astronomy Engine (v2.1.19) for orbital calculations

## Interface Breakdown

### Navigation Stack
The left-hand sidebar serves as your primary control center. It contains the project header, active links, viewport focus targets, and the contextual planetary data card.

### Technical Metrics Card
When a planet is focused, its associated structural details are displayed at the bottom of the stack. This module shows historical naming data, live distance from Earth, distance from the Sun, and a specific mission summary briefing. Use the unit switch at the bottom of the panel to change readouts between kilometers and miles.

### Global Control Cluster
The top-right button grid handles global application state changes, allowing you to toggle visual orbits, info card visibility, the Petrova line anomaly layer, or fullscreen window mode.

## Local Setup

1. Clone or download the repository to your machine.
2. Because MediaPipe requires local camera access, serve the project files from a local server environment (like VS Code Live Server, Python's simple HTTP server, or Nginx).
3. Open your browser and navigate to the local host address. Ensure you grant camera permissions if you intend to use the gesture tracking features.

## Interface Controls

* **Mouse Drag:** Orbit the camera view.
* **Scroll Wheel:** Adjust focal depth zoom.
* **Open Palm:** Mirror movement to rotate the celestial plane.
* **Fist:** Close hand into a fist to jump focus to the next orbital body.
