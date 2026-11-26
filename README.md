# ✨ FingerMagic

**FingerMagic** is a fun, browser-based hand gesture project that lets users create a magical frame using both hands. It uses real-time hand tracking to detect hand positions and apply visual effects inside the frame.

**Created by Peehu**

## 🌟 Features

- Real-time hand tracking using MediaPipe.
- Detects both hands through the webcam.
- Creates a frame using index fingers and thumbs.
- Applies visual effects inside the hand-created frame.
- Simple and interactive user interface.
- Runs directly in a web browser.

## 🎨 Available Effects

FingerMagic includes 8 visual effects:

1. **Pixelate** – Creates a pixelated effect.
2. **Blur** – Blurs the selected frame area.
3. **Invert** – Inverts the colors.
4. **Noir** – Applies a black-and-white effect.
5. **Glitch** – Adds a glitch-style visual effect.
6. **Toon** – Gives the image a cartoon-like appearance.
7. **Van Gogh Style** – Adds a painterly-inspired effect.
8. **Cartoon** – Creates a bold, cartoon-style look.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- MediaPipe Hand Landmarker
- Canvas API
- Web Camera API

## 🚀 How to Run

1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Make sure `index.html` is available.
4. Start a local server using:

   ```bash
   python -m http.server 8123
   ```

5. Open your browser and visit:

   ```text
   http://localhost:8123
   ```

6. Click **Start Camera** and allow camera permission.
7. Show both hands and create a frame using your fingers.
8. Select an effect from the dropdown menu.

## 📷 Requirements

- A webcam.
- An updated web browser.
- Internet connection to load the MediaPipe library and hand-tracking model.
- Camera permission enabled.

## 💡 How It Works

FingerMagic uses MediaPipe Hand Landmarker to detect hand landmarks in real time. It tracks the index fingertips and thumb tips of both hands to create a frame. The Canvas API then applies the selected visual effect inside that frame.

## 👩‍💻 Creator

**Peehu**
## 🔴 Live Demo

Try FingerMagic here: 
Project: FingerMagic:  https://peehumahajan.github.io/FingerMagic/

---

*Inspired by creative hand-gesture visual effects projects.*
