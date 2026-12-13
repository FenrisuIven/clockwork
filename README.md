# Clockwork: Matrix Clock

**A digital clock drawn on a dot-matrix grid, written in vanilla JavaScript. A seconds indicator runs around the grid. The timing runs in a Web Worker, and the clock can pop out into an always-on-top floating window using the Document Picture-in-Picture API.**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Web Workers](https://img.shields.io/badge/Web_Workers-555?logo=javascript&logoColor=white)

---

## Highlights

- **Web Worker timing:** the tick loop runs off the main thread, so it doesn't slow down rendering, and the worker sends messages to update the grid.
- **Synced to the real second:** the worker starts exactly at the next full second (`1000 - currentMs`), so the display changes in step with the system clock.
- **Floating window:** uses the **Document Picture-in-Picture API** to move the live clock into an always-on-top window that keeps the page's styles. The button is hidden in browsers that don't support the API.
- **Custom digit drawing:** each digit is defined as a 5×3 bitmap, and the matrix cells are lit with CSS classes. There is no canvas or image.
- **Small and modular:** split into `clock`, `matrix`, `floatingWindowHandler` and helper modules, with no runtime dependencies.

## Tech Stack

Vanilla JavaScript (ES modules) · Web Workers · Document Picture-in-Picture API · CSS · Vite

## Getting Started

```bash
npm install
npm run dev
```

> The floating-window feature needs a Chromium-based browser (Chrome or Edge 116+).

## Author

**[Alona Mostova](https://github.com/FenrisuIven)**, Full-Stack Web Developer

[linkedin.com/in/alona-mostova](https://www.linkedin.com/in/alona-mostova/)
