# Roshan Joshi | Portfolio

A simple, semantic HTML portfolio website.

## 📁 Folder Structure

```
portfolio/
├── index.html          # Main website file
├── css/
│   └── style.css         # All styling (dark, code-editor themed)
├── images/
│   └── profile.jpg      # Profile photo
├── music/
│   └── song.mp3          # Favorite music (sample track)
└── README.md
```

## 🎨 Design

Dark, code-editor inspired theme — matches the GitHub dark palette, monospace
headings (JetBrains Mono) for a developer feel, body text in Inter for
readability. The header looks like a terminal window and the nav looks like
open editor tabs (`about.html`, `skills.js`...). Everything is defined in
`css/style.css` using CSS custom properties (`:root` variables) at the top —
change `--accent`, `--bg`, etc. there to retheme the whole site at once.

## ✏️ Before you push — fill in your real details in `index.html`

Search for these placeholders and replace them:

| Placeholder in `index.html`        | Replace with                     |
|-------------------------------------|-----------------------------------|
| `Your College Name`                 | Your BSc CSIT college             |
| `Your College` / `Your School`      | Your +2 college / school          |
| `yourmail@example.com` (x2)         | Your real email                   |
| `https://github.com/`               | Your GitHub profile URL           |
| `https://linkedin.com/`             | Your LinkedIn profile URL         |

## 🚀 How to run

Just open `index.html` in a browser, or use the VS Code "Live Server" extension.

## 📤 Push to GitHub

```bash
cd portfolio
git init
git add .
git commit -m "Initial commit: portfolio website"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
