# 🦭 CodeSeal — Interactive Seal Coding Puzzle

**CodeSeal** is a browser-based, grid-puzzle coding game inspired by CodeMonkey. Learners write real code in **Python**, **JavaScript**, **C++**, **C**, **Java**, or **C#** to guide **Sammy the Seal** through open Arctic ocean channels, collect swimming fish, avoid floating ice floes, and dock at the glowing Harbor Buoy.

---

## ✨ Key Features

- **Multi-Language Support (6 Languages):** Solve every puzzle in **Python**, **JavaScript**, **C++**, **C**, **Java**, or **C#** with instant switching (`solution.py`, `solution.js`, `solution.cpp`, `solution.c`, `Solution.java`, `Program.cs`), idiomatic starter templates, and syntax-aware hints.
- **20 Progressive Levels Across 4 Stages:**
  1. **Levels 1–5 (Sequences & Navigation):** `move(steps)`, turns, and `collect()` basics.
  2. **Levels 6–11 (`for` Loops & Range Patterns):** Repeating paths, staircases, square perimeters, and ascending/descending step counts.
  3. **Levels 12–15 (`if` & `while` Conditionals):** Obstacle detection with `is_blocked()` / `isBlocked()` and variable-length corridors.
  4. **Levels 16–20 (Functions & Mastery):** Reusable helper functions (`def`, `function`, `void`) combined with loops and sensors.
- **Step-by-Step Execution & Visual Feedback:**
  - **Run Code** and **Step** playback modes with adjustable speed (`0.5x` to `2.5x`).
  - Synchronized line numbers and real-time active-line highlighting during execution.
  - Safe sandboxed runner with infinite-loop protection and friendly, line-numbered error messages.
- **Bilingual Interface (English & Turkish):** One-click **🌐 Türkçe / English** toggle translating all UI labels, objectives, concept tips, starter comments, and feedback messages.
- **Progression & Star Rating System:** Earn up to **3 stars per level** (`60 ★` total) by solving puzzles within the target line count. Levels unlock sequentially and save automatically via `localStorage` (with a **Reset Progress** option).

---

## 🧭 Command Reference

| Action | Python | JavaScript / C++ / C / Java | C# |
| :--- | :--- | :--- | :--- |
| Swim forward `n` tiles | `move(n)` | `move(n);` | `Move(n);` |
| Turn 90° left | `turn_left()` | `turnLeft();` | `TurnLeft();` |
| Turn 90° right | `turn_right()` | `turnRight();` | `TurnRight();` |
| Collect fish on current tile | `collect()` | `collect();` | `Collect();` |
| Check if ice blocks ahead | `is_blocked()` | `isBlocked()` | `IsBlocked()` |

---

## 🚀 Getting Started

CodeSeal is built as a **zero-dependency, single-file web application** (`index.html`) using HTML5 `<canvas>`, vanilla JavaScript, and Tailwind CSS via CDN.

### Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/codeseal.git
   cd codeseal
   ```
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari) — no build tools or server setup required!

### Deploy with GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (root `/`), and click **Save**.
4. Your live CodeSeal app will be available at `https://<your-username>.github.io/codeseal/`.

---

## 🛠️ Project Structure

```text
codeseal/
├── index.html   # Complete game engine, 2D canvas renderer, multi-language transpilers & 20 levels
└── README.md    # Project overview, curriculum guide, command reference & deployment instructions
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
