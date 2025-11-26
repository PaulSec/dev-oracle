# Dev Oracle - Cyberpunk Magic 8 Ball 🔮

> "System.out.println('Random Advice');"

A "Magic 8 Ball" specifically designed for developers, featuring a high-contrast cyberpunk aesthetic, glitch animations, and sarcastic programming wisdom.

![Dev Oracle Preview](https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/html/html.png)
*(Note: You can replace this image link with a screenshot of your actual app once deployed)*

## ✨ Features

*   **Cyberpunk UI:** Neon cyan and pink color scheme, scrolling grid background, and CRT scanline effects.
*   **Interactive Animations:**
    *   **Glitch Title:** CSS-only text glitch effects.
    *   **Physics:** The ball shakes and the logo spins when "processing".
    *   **Retro Typing:** Answers appear with a terminal-style typing animation and blinking cursor.
*   **Responsive Design:** Looks great on 4k monitors and mobile screens alike.
*   **Zero Dependencies:** Built with pure HTML, CSS, and Vanilla JavaScript. No build steps required.

## 🚀 How to Run

### Locally
Simply open the `index.html` file in any modern web browser.

```bash
# If you have python installed, you can run a simple server
python3 -m http.server
# Then open http://localhost:8000
```

### Deployment
This project is configured to deploy automatically to **GitHub Pages**.

1.  Push this repository to GitHub.
2.  Go to **Settings** > **Pages**.
3.  Under **Build and deployment**, ensure **Source** is set to **GitHub Actions**.
4.  The included workflow will handle the rest!

## 🛠️ Customization

Want to add your own team's inside jokes?

1.  Open `index.html`.
2.  Scroll down to the `<script>` section.
3.  Add your strings to the `messages` array:

```javascript
const messages = [
    "Ship it",
    "Refactor later",
    // Add your own here:
    "Have you tried turning it off and on again?",
    ...
];
```

## 📄 License

MIT
