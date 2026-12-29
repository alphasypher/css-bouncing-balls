# css-bouncing-balls

A minimal HTML and CSS demo featuring pure-CSS bouncing ball animations with zero JavaScript. Includes a standalone stage demo and a full-viewport animated background suitable for login pages, landing screens, and cards.

## Demos Included

1. **Stage Demo (`index.html` + `styles.css`)** — Five staggered bouncing balls with squash-and-stretch keyframe animations on a horizontal stage.
2. **Full-Screen Background Demo (`background.html` + `background.css`)** — Eight translucent bouncing balls spanning the entire viewport, layered cleanly behind a glassmorphic login card example.

## Features

* **Pure HTML & CSS** — Zero JavaScript and zero external dependencies.
* **Squash-and-Stretch Motion** — Uses CSS `@keyframes` and `transform: scaleX() / scaleY()` for a subtle elastic bounce.
* **Smooth Timing** — Powered by `cubic-bezier` easing curves and staggered `animation-delay` offsets.
* **Non-Blocking Background Layer** — `.bouncing-bg` uses `position: fixed; inset: 0; pointer-events: none;` so clicks and form inputs stay fully interactive.
* **Accessibility Support** — Includes `aria-hidden="true"` on the decorative background and a `@media (prefers-reduced-motion: reduce)` fallback in `background.css`.

## Project Structure

```text
css-bouncing-balls/
├── index.html
├── styles.css
├── background.html
├── background.css
└── README.md
```

## Getting Started

1. Clone or download this repository.

   ```bash
   git clone https://github.com/<your-username>/css-bouncing-balls.git
   ```
2. Open the project folder.
3. Open `index.html` for the stage demo or `background.html` for the full-screen login background demo.

## Using the Background on Your Own Page

To drop the animated background into an existing login or landing page:

1. Link `background.css` in your `<head>`.
2. Paste the `<div class="bouncing-bg" aria-hidden="true">...</div>` container inside your `<body>`.
3. Keep your main page content (such as a form or hero section) positioned with `z-index: 1` or higher so it stays layered above the balls.

## Customization

* **Stage Demo (`styles.css`):**
  * **Speed:** Change `0.9s` in the `.ball` animation property.
  * **Bounce Height:** Adjust `translateY(-190px)` inside `@keyframes bounce`.
  * **Colors & Spacing:** Update the `background-color` values on `.ball-1` through `.ball-5`, or change `gap` inside `.stage`.
* **Background Demo (`background.css`):**
  * **Opacity & Softness:** Adjust `opacity` and `filter: blur(...)` on `.bg-ball`.
  * **Ball Sizes, Positions & Timing:** Modify `.b1` through `.b8` (`width`, `height`, `left`, `background`, `animation`, and `animation-delay`).

## License

This project is open source and available for personal or educational use.