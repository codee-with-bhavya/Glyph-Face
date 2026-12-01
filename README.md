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
- **Blinking and eye-tracking** — the eyes blink naturally and follow your cursor.
- **Cursor interaction** — the portrait responds as you move your pointer.
- **Pure web technologies** — built with HTML, CSS, and vanilla JavaScript.
- **Private by design** — your photo is processed in your browser and never uploaded.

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
├── portrait.js         # Portrait settings (eye, face and wind positions)
├── animated-glyph.js   # Glyph animation and rendering logic
└── LICENSE.md          # MIT license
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

You can open `index.html` directly in a modern browser, then choose or drop a photo onto the page.

Alternatively, start a local server with Python:

```bash
python -m http.server 8000
```

Then open **http://localhost:8000** in your browser.

## 🎮 Controls

| Input | What it does |
| --- | --- |
| Move the mouse | Eyes follow the cursor, and a soft ripple spreads around it |
| Click | Sends a ripple across the portrait |
| `C` | Set-up mode: click the left eye, right eye, then the chin to switch on blinking and eye-tracking for your photo |
| `D` | Show or hide the debug overlay (face and eye shapes) |
| `T` | Switch between dark and paper themes |
| `S` | Save the current frame as a PNG |
| `R` | Replay the opening reveal |

## ⚙️ How It Works

At a high level, Glyph-Face combines image-to-character rendering with a JavaScript animation loop:

1. **Image input** — a photograph provides the visual source.
2. **Glyph representation** — each pixel's brightness picks a character (light to dense), and each character keeps the photo's colour.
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

## 📄 License

Released under the [MIT License](LICENSE.md).

This project is based on the MIT-licensed *Animated ASCII Portrait* project, and its original copyright notice is kept in the license file.

## 👨‍💻 Author

**Bhavya Goyal**

- GitHub: [@codee-with-bhavya](https://github.com/codee-with-bhavya)

---

<p align="center">
  Made with curiosity and code.
  <br />
  <strong>✦ Glyph-Face</strong>
</p>
