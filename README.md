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
    body:  `Your post content in **Markdown** format.

## Subheading

- List item 1
- List item 2

![image caption](blog/images/photo.png)`
  },
  // ... existing posts
];
```

Posts are displayed in array order — put the newest one first.

## Markdown Syntax

The `body` field supports the following Markdown:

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

## Adding Images

1. Place image files in `blog/images/` (create the folder if needed).
2. Use standard Markdown image syntax in your post body:

```markdown
![Screenshot of the terminal](blog/images/screenshot.png)
```

- The path is relative to `index.html`
- The alt text in `[...]` becomes the caption displayed below the image
- Images are automatically styled with CRT effects (scanlines, desaturation, sepia tint)

## Deployment

Push to the `main` branch. GitHub Pages serves `index.html` automatically at `https://x-02y.github.io`.
