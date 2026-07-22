# X-02Y.github.io

A retro CRT terminal-style personal homepage. Zero dependencies, pure HTML + JS.

## Project Structure

```
index.html          ← Main page (all styles, CRT effects, and logic)
blog/
  posts.js          ← Blog post data (add/edit posts here)
  images/           ← Blog images folder (create as needed)
```

## Features

- Full CRT monitor simulation: scanlines, noise, chromatic aberration, barrel distortion, phosphor glow, screen jitter
- Keyboard-driven navigation (↑↓ / Enter / Esc)
- Mouse/touch support
- English / 中文 toggle (press `R`)
- Boot sequence animation
- Hidden easter egg screen (press `Esc` on the main menu)
- Blog with optional image support

## Keyboard Shortcuts

| Key       | Action                        |
|-----------|-------------------------------|
| `↑` `↓`  | Navigate menu items           |
| `Enter`  | Select / enter                |
| `Esc`    | Go back                       |
| `R`      | Toggle English / 中文         |

## Adding a Blog Post

Edit `blog/posts.js` and insert a new object **at the beginning** of the `POSTS` array:

```js
const POSTS = [
  {
    title: "Your Post Title",
    date:  "2026-07-22",
    body:  `Your post content here.

Multi-line text is supported.
Use blank lines to separate paragraphs.`
  },
  // ... existing posts
];
```

Posts are displayed in array order — put the newest one first.

## Adding Images to a Post

1. Place your image files in `blog/images/` (create the folder if it doesn't exist).
2. Add an `images` array to the post object:

```js
{
  title: "Post with Images",
  date:  "2026-07-22",
  body:  `Some text content...`,
  images: [
    { src: "blog/images/screenshot.png", alt: "Screenshot description" },
    { src: "blog/images/demo.jpg",       alt: "Demo result" }
  ]
}
```

- `src` — path to the image (relative to `index.html`)
- `alt` — caption text displayed below the image (also used as alt text)
- `images` is optional; omit it for text-only posts
- Images are automatically styled to match the CRT aesthetic (scanline overlay, desaturation, sepia tint)

## Deployment

Push to the `main` branch. GitHub Pages serves `index.html` automatically at `https://x-02y.github.io`.
