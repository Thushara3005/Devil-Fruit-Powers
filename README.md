# 🍈 Gum Gum Cam — Devil Fruit Powers

Experience the world of One Piece through your webcam!

Gum Gum Cam is an interactive browser-based experiment that lets you stretch your face, arms, and fingers like a Devil Fruit user using real-time computer vision.

## ✨ Features

- **Face Stretching:** Pinch and pull parts of your face to create a rubber-like effect.
- **Arm Stretching:** Extend your arm using hand gestures.
- **Finger Stretching:** Stretch individual fingers using pinch gestures.
- **Real-Time Tracking:** Track facial landmarks, hands, and body pose.
- **Interactive Controls:** Switch between Face, Arm, and Fingers modes.
- **Visual Effects:** Animated Devil Fruits and interactive graphics.
- **Browser-Based:** No installation required.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and animations |
| JavaScript | Application logic |
| WebGL | Real-time graphics rendering |
| MediaPipe | Face, hand, pose and segmentation tracking |
| Canvas API | Rendering and visual effects |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Thushara3005/Devil-Fruit-Powers.git
```

### 2. Open the project folder

```bash
cd Devil-Fruit-Powers
```

### 3. Start a local server

Using Python:

```bash
python -m http.server 8000
```

### 4. Open in your browser

Visit:

```text
http://localhost:8000
```

Allow camera access when prompted.

**Note:** Webcam access requires HTTPS or localhost. MediaPipe dependencies are loaded through external CDNs, so an internet connection is required.

## 🎮 How to Play

1. Open the application.
2. Allow access to your webcam.
3. Select Face, Arm, or Fingers mode.
4. Use pinch gestures to grab and stretch.
5. Experiment with different movements.
6. Use the Tracking button to inspect tracking landmarks.

## 📁 Project Structure

```text
Devil-Fruit-Powers/
│
├── images/
│   ├── chest.png
│   ├── fruit.png
│   ├── gold-chest.png
│   ├── hat.png
│   └── sparkle.png
│
├── models/
│   ├── face.task
│   ├── hand.task
│   └── pose.task
│
├── index.html
├── instructions.html
├── main.js
├── fruits.js
├── style.css
└── README.md
```

## 🌐 Live Demo

🚀 **Try the project here:**

[🍈 Gum Gum Cam — Live Demo](https://thushara3005.github.io/Devil-Fruit-Powers/)


## 📚 Credits & Attribution

This repository is based on the original project by [gurjevanbhatti](https://github.com/gurjevanbhatti/Devil-Fruit-Powers---One-Piece).

The two-hand finger-stretch concept and tracking shortcut also acknowledge [gazellecheetah/gum-gum-hand-stretch](https://github.com/gazellecheetah/gum-gum-hand-stretch), as credited in the original project.

Please refer to the original repository and its applicable license for attribution and usage terms.

## 👨‍💻 Maintainer

**Thushara**

GitHub: [@Thushara3005](https://github.com/Thushara3005)

---

Built as an interactive browser-based computer vision experiment inspired by One Piece.
