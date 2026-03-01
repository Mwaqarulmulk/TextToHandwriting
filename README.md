# ✍️ AI Handwritten Text Converter

Turn any text into beautiful, realistic handwriting — right in your browser.

Paste your text (or upload a `.txt`, `.docx`, or `.pdf`), pick a handwriting style, choose your paper, tweak the settings, and download the result as a PNG, JPG, or PDF. That's it.

---

## Features

- **20+ handwriting fonts** — from casual Kalam to elegant Dancing Script to scratchy Rock Salt
- **12 paper types** — blank white/cream, ruled notebook, graph paper, legal pad, assignment sheets with margins, exam paper, vintage, and wrinkled paper
- **Pen & ink controls** — ballpoint, gel, marker, and more; pick any ink color
- **Layout controls** — font size, line height, letter/word spacing, margins, and text alignment
- **Realism effects** — subtle scan noise and ink pressure/bleed simulation
- **Custom paper** — upload your own paper image as the background
- **File import** — extract text from `.txt`, `.docx`, and `.pdf` files
- **Export** — download as PNG, JPG, or paginated PDF

---

## Tech Stack

- [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/) for fast development and builds
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [html2canvas](https://html2canvas.hertzen.com/) + [jsPDF](https://github.com/parallax/jsPDF) for export
- [Mammoth.js](https://github.com/mwilliamson/mammoth.js) for DOCX parsing
- [PDF.js](https://mozilla.github.io/pdf.js/) for PDF text extraction
- [Google Fonts](https://fonts.google.com/) for handwriting styles

---

## Run Locally

**Prerequisites:** Node.js

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

```bash
# Build for production
npm run build

# Preview the production build
npm run preview
```

---

## How It Works

1. **Type or paste** your text in the left panel, or click **Upload Document** to import a file.
2. Use the **Customize Output** sidebar to choose a handwriting style, paper type, pen color, and layout settings.
3. Watch the **live preview** update instantly on the right.
4. Hit **Export PNG**, **Export JPG**, or **Export PDF** to download your handwritten page.

---

## License

MIT
