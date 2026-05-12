[README.md](https://github.com/user-attachments/files/27618820/README.md)
# Campstone-react# Pearlhaus — React Version

The Pearlhaus website rebuilt as a React app using Vite. Each section of the page is its own component.

---

##  Project Structure

```
pearlhaus-react/
├── index.html          ← App entry point
├── vite.config.js      ← Vite config
├── package.json        ← Dependencies & scripts
├── README.md
└── src/
    ├── main.jsx        ← Mounts the React app
    ├── App.jsx         ← All page components (Nav, Hero, Services, etc.)
    └── styles.css      ← All styling
```

---

##  Running the App in VS Code

**Step 1** — Make sure [Node.js](https://nodejs.org) is installed. Check with:

```bash
node -v
```

**Step 2** — Open the `pearlhaus-react` folder in VS Code

**Step 3** — Open the terminal (`Ctrl + `` ` `` ` on Windows / `Cmd + `` ` `` ` on Mac) and install dependencies:

```bash
npm install
```

**Step 4** — Start the development server:

```bash
npm run dev
```

**Step 5** — Open your browser to the URL shown in the terminal (usually `http://localhost:5173`)

> The app hot-reloads automatically — any file you save updates the browser instantly.

---

##  Components in App.jsx

| Component | Description |
|---|---|
| `<Cursor />` | Custom gold dot cursor that follows the mouse |
| `<Nav />` | Fixed top navigation bar |
| `<Hero />` | Full-screen headline, CTA buttons, and pearl animation |
| `<Marquee />` | Scrolling text banner |
| `<Services />` | Three treatment cards with pricing |
| `<About />` | Split layout with brand quote and studio stats |
| `<Process />` | Four-step how-it-works section |
| `<Testimonials />` | Three client review cards |
| `<Booking />` | Email capture with booking CTA |
| `<Footer />` | Logo, copyright, links |

The `useFadeIn()` hook is a custom hook that triggers the scroll-reveal animation on any section.

---

##  Customization

**Change colors** — open `src/styles.css` and edit the `:root` variables:

```css
:root {
  --gold: #b89a6a;       /* Main accent color */
  --charcoal: #1a1714;   /* Dark backgrounds */
  --cream: #f9f4ee;      /* Page background */
}
```

**Change services, steps, or testimonials** — open `src/App.jsx` and edit the data arrays at the top of the file:

```js
const services = [ ... ]
const steps = [ ... ]
const testimonials = [ ... ]
```

**Add a new section** — create a new component function in `App.jsx` and add it to the `<App />` return block.

---

##  Build for Production

To generate a production-ready build:

```bash
npm run build
```

Output goes to the `dist/` folder. You can then deploy that folder to any static host (Netlify, Vercel, GitHub Pages).

---

##  Troubleshooting

| Problem | Fix |
|---|---|
| `npm: command not found` | Install Node.js from [nodejs.org](https://nodejs.org) |
| `npm install` fails | Delete `node_modules` and try again |
| Port already in use | Vite will automatically pick the next available port |
| Styles not applying | Make sure `import './styles.css'` is in `src/main.jsx` |
