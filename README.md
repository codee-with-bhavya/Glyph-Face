<p align="center">
  <h1 align="center">✦ Glyph-Face</h1>
  <p align="center">
    <strong>Turn any photo into a living portrait made of text.</strong>
    <br />
    A creative experiment in typography, image processing, and browser-based animation.
  </p>
  <p align="center">
    <a href="https://glyph-face.bhavyagoyal.workers.dev/">Live Demo</a>
    ·
    <a href="https://github.com/codee-with-bhavya/Glyph-Face">GitHub Repository</a>
  </p>
</p>

---

## ✨ About

**Glyph-Face** transforms a photograph into a portrait composed of text characters, then brings that portrait to life with motion and interaction.

The result is more than a static ASCII image: the portrait can breathe, blink, and respond to cursor movement — all inside the browser using standard web technologies.

## 🌟 Highlights

- **Photo-to-glyph portrait** — recreates an image using text characters.
- **Living animation** — adds subtle movement to make the portrait feel animated.
- **Blinking and expression** — brings facial details to life.
- **Cursor interaction** — the portrait responds as you move your pointer.
- **Pure web technologies** — built with HTML, CSS, and vanilla JavaScript.

## 🖥️ Live Demo

Try Glyph-Face in your browser:

**[Open Glyph-Face](https://glyph-face.bhavyagoyal.workers.dev/)**

## 🛠️ Built With

| Technology | Role |
| --- | --- |
| HTML5 | Application structure |
| CSS3 | Layout, styling, and visual effects |
| JavaScript | Glyph rendering, animation, and interaction |
| Canvas / browser rendering APIs | Visual rendering |

No frontend framework is required.

## 📂 Project Structure

```text
Glyph-Face/
├── index.html          # Main application page
├── style.css           # Styling and visual presentation
├── portrait.js         # Portrait-related logic
└── animated-glyph.js   # Glyph animation and rendering logic
```

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/codee-with-bhavya/Glyph-Face.git
```

### 2. Open the project folder

```bash
cd Glyph-Face
```

### 3. Start the application

You can open `index.html` directly in a modern browser.

Alternatively, start a local server with Python:

```bash
python -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

## ⚙️ How It Works

At a high level, Glyph-Face combines image-to-character rendering with a JavaScript animation loop:

1. **Image input** — a photograph provides the visual source.
2. **Glyph representation** — image information is represented through text characters.
3. **Rendering** — the character-based portrait is drawn in the browser.
4. **Animation** — JavaScript updates visual elements over time to create movement.
5. **Interaction** — pointer movement adds a responsive layer to the experience.

## 🎯 Project Goals

Glyph-Face explores how familiar web technologies can be used for expressive, generative visuals. It brings together:

- Creative coding
- Typography and ASCII-style art
- Image processing concepts
- Real-time browser animation
- Interactive user experiences

## 👨‍💻 Author

**Bhavya Goyal**

- GitHub: [@codee-with-bhavya](https://github.com/codee-with-bhavya)

---

<p align="center">
  Made with curiosity and code.
  <br />
  <strong>✦ Glyph-Face</strong>
</p>
