# Flux-Weaver
[![Ask DeepWiki](https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/aayushbassi004/Flux-Weaver)

Flux-Weaver is an interactive, gesture-controlled 3D particle engine built with Three.js and MediaPipe. It allows you to manipulate thousands of particles in real-time using your hand, morphing them between complex shapes and applying physics-based forces through intuitive gestures.

## Features

*   **Real-Time Hand Tracking:** Utilizes your webcam to track hand movements and gestures via MediaPipe.
*   **Gesture-Based Interaction:** Control the particle system with natural hand motions.
*   **Dynamic Shape Morphing:** Seamlessly transition the particle cloud between pre-defined 3D shapes.
*   **Interactive Physics:** Attract particles with an open hand or repel them with a closed fist.
*   **Web-Based:** Runs entirely in the browser with no server-side dependencies.

## How to Run

As this project is a single HTML file with all dependencies loaded from a CDN, you can run it locally with no setup.

1.  Clone or download this repository.
2.  Open the `particles.html` file in a modern web browser (like Chrome or Firefox).
3.  Allow the browser to access your webcam when prompted.
4.  Enjoy the experience!

## Controls & Gestures

The application tracks one hand. A video feed in the bottom-left corner helps you position your hand.

*   🖐️ **Open Hand:** Attracts particles towards the center of your hand.
*   ✊ **Fist:** Violently repels all nearby particles, creating an explosion effect and temporarily changing their color.
*   👌 **Pinch (Thumb tip to Index tip):** Cycles to the next available shape.

## Available Shapes

You can morph the particle system into any of the following shapes using the pinch gesture:

*   Sphere
*   Heart
*   Saturn
*   Flower
*   Torus

## Technologies Used

*   **[Three.js](https://threejs.org/):** For 3D rendering and particle system management.
*   **[Google MediaPipe](https://mediapipe.dev/):** For high-fidelity hand and finger tracking.
