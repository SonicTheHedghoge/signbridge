# SignBridge — Real-Time Speech-to-ASL Translation

SignBridge is a lightweight, client-side web application that translates spoken language into American Sign Language (ASL) in real time. It uses the browser's native SpeechRecognition API to transcribe voice inputs and renders corresponding ASL gestures on a dynamically rigged 3D avatar built entirely using Three.js and GSAP (GreenSock).

The project is designed to run completely in the browser with zero external backend dependencies, ensuring high-speed rendering, low latency, and private, client-side audio processing.

---

## Key Features

- **Real-Time Speech-to-Sign**: Direct translation of voice streams into discrete hand gestures, matching predefined ASL parameters.
- **Procedural 3D Rigging**: Uses a custom-rigged 3D avatar built using procedurally generated Three.js geometries (spheres, cylinders, toruses), eliminating heavy GLTF/OBJ asset download overhead.
- **Smooth Interpolation**: GSAP-driven transition animations between gestures to mimic natural fluid human hand movements.
- **Multilingual Support**: Supports vocal inputs in English, Spanish, French, German, Arabic, Japanese, Chinese, Hindi, and Portuguese.
- **Interactive Controls**:
  - Toggle fingerspelling for untranslated words.
  - Adjust playback speed (0.4x - 2.2x).
  - Modify hand scale coordinates dynamically.
  - Enable/disable head rendering and facial expression mirroring.
- **Responsive Dark HUD**: A high-fidelity, responsive dark interface with real-time audio waveform feedback and a transcript history log.

---

## Architecture & Tech Stack

- **Graphics & Rendering**: [Three.js](https://threejs.org/) (WebGL) for procedural avatar geometry, joint manipulation, and custom lighting.
- **Animation Engine**: [GSAP (GreenSock)](https://greensock.com/gsap/) for frame interpolation and cubic easing.
- **Speech Engine**: Web Speech API (HTML5 SpeechRecognition) for low-latency translation and speech-to-text processing.
- **Styling & Layout**: Modern CSS (Glassmorphism, custom CSS custom properties, flex/grid layouts) tailored for responsive layouts.

---

## Project Structure

```bash
.
├── index.html       # Combined markup, glassmorphic HUD styling, and animation engine
├── LICENSE          # MIT License
└── README.md        # Technical project documentation
```

---

## Installation & Usage

Since SignBridge runs entirely on the client side, no complex setup or dev server is required.

1. **Clone the repository**:
   ```bash
   git clone https://github.com/SonicTheHedghoge/signbridge.git
   cd signbridge
   ```

2. **Run locally**:
   Simply open `index.html` in any modern web browser:
   ```bash
   # On macOS
   open index.html

   # On Windows
   start index.html
   ```

3. **Provide Microphone Permissions**:
   Click the microphone button on the left panel and click "Allow" in your browser's prompt. Speak clearly, and watch the avatar translate your speech to sign language.

---

## Pre-set Vocabulary

The system currently maps speech to corresponding skeletal coordinates for basic signs. If a word is not found in the custom vocabulary dictionary, the system automatically falls back to **fingerspelling** the word letter-by-letter (if enabled in the HUD).

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
