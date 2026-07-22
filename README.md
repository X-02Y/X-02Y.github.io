# X-02Y.github.io

A retro CRT terminal-style personal homepage. Zero build step, static deployment.

## Project Structure

```
index.html              ← Main page (styles, CRT effects, terminal logic)
blog/
  posts.json            ← Blog manifest (list of posts with metadata)
  2026-07-22-post.md    ← Blog posts as Markdown files
  images/               ← Blog images folder
```

## Features

- Full CRT monitor simulation: scanlines, noise, chromatic aberration, barrel distortion, phosphor glow, screen jitter
- Keyboard-driven navigation (↑↓ / Enter / Esc)
- Mouse/touch support
- English / 中文 toggle (press `R`)
- Boot sequence animation
- Hidden easter egg screen (press `Esc` on the main menu)
- Full Markdown blog with LaTeX math formula support (via marked.js + KaTeX)

## Keyboard Shortcuts

| Key       | Action                        |
|-----------|-------------------------------|
| `↑` `↓`  | Navigate menu items           |
| `Enter`  | Select / enter                |
| `Esc`    | Go back                       |
| `R`      | Toggle English / 中文         |

## Adding a Blog Post

1. Create a `.md` file in the `blog/` directory (e.g. `blog/2026-07-22-my-post.md`)
2. Add an entry to `blog/posts.json`:

```json
[
  {
    "file": "2026-07-22-my-post.md",
    "title": "My Post Title",
    "date": "2026-07-22"
  }
]
```

Posts are displayed in array order — put the newest one first.

## Markdown Support

Write standard Markdown in your `.md` files. Full support includes:

| Syntax                  | Result                    |
|-------------------------|---------------------------|
| `# Heading`            | H1 heading                |
| `## Heading`           | H2 heading                |
| `### Heading`          | H3 heading                |
| `**bold**`             | **Bold** text             |
| `*italic*`             | *Italic* text             |
| `` `code` ``           | Inline code               |
| ```` ``` ````          | Code block (fenced)       |
| `- item`               | Unordered list            |
| `1. item`              | Ordered list              |
| `> quote`              | Blockquote                |
| `[text](url)`          | Hyperlink                 |
| `![alt](path)`         | Image with caption        |
| `---`                  | Horizontal rule           |
| `$E=mc^2$`            | Inline math (LaTeX)       |
| `$$\sum_{i}x_i$$`     | Block math (LaTeX)        |

## Images

1. Place image files in `blog/images/`
2. Reference them in Markdown:

```markdown
![Screenshot](blog/images/screenshot.png)
```

Images are automatically styled with CRT effects (scanlines, desaturation, sepia tint).

## Math Formulas

Use LaTeX syntax with `$...$` for inline and `$$...$$` for display math:

```markdown
Inline: $E = mc^2$

Block:
$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

Rendered via KaTeX for fast, high-quality math typesetting.

## Deployment

Push to the `main` branch. GitHub Pages serves `index.html` automatically at `https://x-02y.github.io`.
