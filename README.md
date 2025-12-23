# 🏌️‍♂️ MiniGolf

A stunning web-based **3D MiniGolf game** built with [Three.js](https://threejs.org/) and [Vite](https://vitejs.dev/).  
Experience a classic minigolf adventure right in your browser with interactive physics, realistic lighting, and smooth gameplay.

> **Deployed on Vercel** → [🎮 Play Now](https://mini-golf-eta.vercel.app/)

---

## ✨ Features

### Core Gameplay
- **3D Rendering**: Interactive courses with dynamic lighting and shadows.
- **Realistic Physics**: Gravity, friction, bounce, and collision detection using a custom physics engine.
- **Multiple Levels**: diverse holes including challenging loops and obstacles.
- **Win/Loss Conditions**: Complete the hole to advance; avoid falling out of bounds!

### Interactive Controls
- **Drag-to-Aim**: Intuitive control scheme—click, drag, and release to shoot.
- **Power Meter**: visual indicator displaying shot strength and direction (Green → Yellow → Red).
- **Camera System**: 
  - Smooth ball-following camera.
  - Full OrbitControls (Rotate, Zoom, Pan).

### User Interface & Experience
- **Heads-Up Display (HUD)**: Real-time stroke counter and level indicator.
- **Control Panel**:
  - 🔄 **Reset Ball**: Quickly restart your shot.
  - 📹 **Reset Camera**: Re-center your view.
  - 🎯 **Level Select**: Jump to any unlocked level.
  - ⛶ **Fullscreen**: Immersive mode.
  - ❓ **Help**: Quick reference for controls.
- **Audio System**: Background music with mute/unmute toggle.

---

## 🕹️ Controls

| Action | Control |
| :--- | :--- |
| **Aim & Shoot** | **Left Click + Drag** near the ball. Pull back to power up, release to shoot. |
| **Rotate Camera** | **Right Click + Drag** |
| **Pan Camera** | **Shift + Left Click + Drag** |
| **Zoom** | **Mouse Scroll Wheel** |

---

## 🛠 Tech Stack

- **Three.js** – Advanced 3D graphics and rendering.
- **Vite** – Lightning-fast build tool and development server.
- **JavaScript (ES6+)** – Core game logic and physics simulation.

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/ayushranjan28/Mini-Golf.git
   cd Mini-Golf
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   Open the URL shown (usually `http://localhost:5173/`).

4. **Build for production**
   ```bash
   npm run build
   ```

---

## 📂 Project Structure

```bash
MiniGolf/
├── public/
│   └── assets/       # 3D models (GLB) and textures
├── src/
│   ├── main.js       # Core game loop and logic
│   └── style.css     # Global styles and UI theming
├── index.html        # Application entry point
├── package.json      # Dependencies and scripts
└── vite.config.js    # Vite configuration
```

---

## 📌 Future Roadmap

- [ ] Mobile & Touchscreen support
- [ ] Global Leaderboard & Scoring system
- [ ] Sound Effects (SFX) for collisions and wins

---

## 👨‍💻 Author

**Ayush Ranjan**  
[GitHub](https://github.com/ayushranjan28)

---
*Built for CloneFest 2025*