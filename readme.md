# css-bouncing-balls

A minimal HTML and CSS demo featuring five staggered bouncing balls with squash-and-stretch keyframe animations and zero JavaScript.

## Features

* **Pure HTML & CSS** — Built with just `index.html` and `styles.css`.
* **Squash-and-Stretch Motion** — Uses CSS `@keyframes` and `transform: scaleX() / scaleY()` for a subtle elastic bounce.
* **Smooth Timing** — Powered by `cubic-bezier` easing curves.
* **Staggered Offsets** — Individual `animation-delay` values create a wave effect across the five balls.

## Project Structure

```text
css-bouncing-balls/
├── index.html
├── styles.css
└── README.md
```

## Getting Started

1. Clone or download this repository.

   ```bash
   git clone https://github.com/<your-username>/css-bouncing-balls.git
   ```
2. Open the project folder.
3. Double-click `index.html` (or open it with your preferred browser) to view the animation.

## Customization

You can easily tweak the animation in `styles.css`:

* **Speed:** Change `0.9s` in the `.ball` animation property.
* **Bounce Height:** Adjust `translateY(-190px)` inside `@keyframes bounce`.
* **Colors & Spacing:** Update the `background-color` values on `.ball-1` through `.ball-5`, or change `gap` inside `.stage`.
* **Ball Count:** Add or remove `<div class="ball ball-n"></div>` elements in `index.html` and add matching color/delay rules in `styles.css`.

## License

This project is open source and available for personal or educational use.