# 📦 3D Rotating Square Box

A smooth **3D CSS cube animation** — a six-sided rotating box built purely with HTML and CSS transforms, featuring a Tanjiro Kamado background.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## ✨ Features

- 📦 **Full 3D cube** with all six faces — front, back, left, right, top, bottom
- 🔄 **Continuous rotation animation** using CSS `transform` and `@keyframes`
- 🖼️ **Anime-themed background** — Tanjiro Kamado wallpaper
- 🎨 Semi-transparent faces with CSS color fills
- ⚡ Zero JavaScript — pure CSS 3D transforms
- 🖥️ Centered full-screen layout

## 🎬 How the Cube Works

Each face is a `<div>` positioned using `translateZ`, `rotateX`, and `rotateY` transforms:

| Face | Transform |
|------|-----------|
| `.front` | `translateZ(100px)` |
| `.back` | `rotateY(180deg) translateZ(100px)` |
| `.left` | `rotateY(-90deg) translateZ(100px)` |
| `.right` | `rotateY(90deg) translateZ(100px)` |
| `.top` | `rotateX(90deg) translateZ(100px)` |
| `.bottom` | `rotateX(-90deg) translateZ(100px)` |

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Cube face structure |
| CSS3 | 3D perspective, transforms, keyframe rotation |

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/Niru-rethi/square-box.git

# Open in browser
cd square-box
open index.html
```

## 📁 Project Structure

```
square-box/
├── index.html                         # Cube HTML structure
├── style.css                          # 3D cube styles & rotation animation
└── tanjiro-kamado-3840x2160-16947.jpg # Background wallpaper
```

## 🙌 Author

**Niru** — [@Niru-rethi](https://github.com/Niru-rethi)

---

> CSS 3D is not magic — it's just math and perspective. 📐
