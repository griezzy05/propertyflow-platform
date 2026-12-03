# PropertyFlow marketing website

This is a static, plain HTML/CSS website with a small inline JavaScript read-aloud control. There is no build step, framework, or dependency installation.

## Run locally

Open `index.html` in a browser, or serve this directory with any static file server.

## Deploy on Render

Create a separate Render **Static Site** for this repository:

- **Root Directory:** `marketing-site`
- **Build Command:** leave empty
- **Publish Directory:** `.`

The root directory keeps the Node.js app, database files, tests, and internal documentation outside the static site's published files. Do not change the existing Render web service.

## Content notes

- M-Pesa is being tested and is not described as live.
- Caretaker-specific permissions are marked as planned.
- `[OFFICE ADDRESS]`, `[PARTNERSHIPS EMAIL]`, and `[COMPANY LEGAL NAME]` are intentional placeholders.
- The read-aloud control uses the browser's speech synthesis API and reads main-content headings and paragraphs in `en-GB`.
