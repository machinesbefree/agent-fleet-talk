# Building an Agent Fleet — talk deck

Self-contained presentation (`index.html`). No build step, no external JS — works
offline (file://) if venue wifi is flaky. Only network dependency is Google Fonts,
which degrades gracefully to system serifs.

## Present it
- Open `index.html` in a browser. Press **F** for fullscreen.
- Navigate: **↑ ↓**, **space**, **PageUp/Down**, **Home/End**, or click the right-side dots.

## Push to GitHub Pages
⚠️ This goes in its **own new PUBLIC repo** — do NOT push the private `workspace-coo`.

```bash
# from this folder
cd ~/.openclaw/workspace-coo/talk-agent-fleet
git init -b main
git add index.html README.md
git commit -m "Agent fleet talk deck"

# create a public repo (gh CLI) and push — pick a name:
gh repo create agent-fleet-talk --public --source=. --push

# enable Pages from the default branch root:
gh api -X POST repos/:owner/agent-fleet-talk/pages -f source.branch=main -f source.path=/ 2>/dev/null \
  || echo "Enable Pages in repo Settings → Pages → Branch: main / root"
```

Live URL: `https://<your-gh-username>.github.io/agent-fleet-talk/`
(takes ~1 min after enabling Pages.)

## Edit
All content + styles are inline in `index.html`. Slides are `<section class="slide">`
in order; the nav/reveal JS picks them up automatically.
