# Gesture-Controlled Particles

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://ravi-swaroop.github.io/gesture-controlled-particles/)

A real-time, interactive 3D particle playground using Three.js that responds to hand gestures detected via webcam.

## Features

- **Real-time hand gesture control**: Uses TensorFlow.js Handpose model to detect hand tension and distance
- **Multiple particle templates**: Hearts, flowers, Saturn, Buddha silhouette, fireworks
- **GPU-accelerated rendering**: Custom GLSL shaders for smooth performance
- **Responsive UI**: Modern control panel with template selection, color picker, and parameter sliders
- **Fallback controls**: Mouse/touch controls when camera is unavailable
- **Screenshot capture**: Save your creations as PNG images

## How to Run

Simply open `index.html` in a modern web browser. For best performance, use Chrome or Firefox.

### Requirements

- Webcam access (optional, but required for gesture control)
- Modern browser with WebGL support
- Internet connection for loading libraries (Three.js, TensorFlow.js)

### Gestures

- **Open hands (spread fingers)**: Particles expand and spread
- **Close hands (fists)**: Particles contract
- **Move hands closer/farther**: Adjust global scale
- **Quick close motion**: Trigger fireworks burst (when fireworks template is selected)

### Controls

- **Template buttons**: Switch between particle shapes
- **Color picker**: Change particle color in real-time
- **Particle Count**: Adjust number of particles (100-5000)
- **Particle Size**: Control individual particle size
- **Motion Noise**: Add organic movement variation
- **Gesture Toggle**: Enable/disable camera gesture control
- **Mouse controls** (when gestures disabled): Drag to scale/spread, scroll to zoom
- **Capture button**: Save screenshot as PNG

### Performance Tips

- Reduce particle count on slower devices
- Ensure good lighting for better gesture detection
- Close other browser tabs for smoother performance

## Technical Details

- Built with Three.js for 3D rendering
- TensorFlow.js Handpose for gesture recognition
- Custom GLSL vertex/fragment shaders
- Responsive design for desktop and mobile

## Customization

To modify gesture thresholds or add new templates, edit the JavaScript code in `index.html`. Key areas:

- `detectHands()` function: Adjust gesture mapping logic
- `templates` object: Add new particle shapes
- Shader uniforms: Tweak visual effects

## Browser Compatibility

- Chrome 88+
- Firefox 85+
- Safari 14+
- Edge 88+

Requires HTTPS for camera access in production environments.