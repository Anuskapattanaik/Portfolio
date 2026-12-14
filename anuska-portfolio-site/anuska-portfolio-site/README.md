# Anuska Pattanaik — Portfolio

A single-page portfolio site. No Django, no npm, nothing to install.

## Files
- `index.html` — the whole website
- `Anuska_Pattanaik_Resume.pdf` — linked from the "Download resume" buttons (keep it in the same folder as `index.html`)

## Run it in VS Code
1. File → Open Folder → choose this folder.
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel.
3. Right-click `index.html` → **Open with Live Server**. The site opens in your browser and refreshes when you save.

## Run it in Antigravity (or VS Code without the extension)
1. Open this folder, then open the integrated terminal (Terminal → New Terminal).
2. Run: `python -m http.server 8000`
3. Open http://localhost:8000 in your browser. Save + refresh after edits; `Ctrl + C` stops the server.

Quickest check: just double-click `index.html`.

## Put it online free (GitHub Pages)
1. On GitHub, create a new public repository named `Anuskapattanaik.github.io`
2. Upload `index.html` and `Anuska_Pattanaik_Resume.pdf` to it (Add file → Upload files), then commit.
3. In the repo: Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
4. After a minute or two your site is live at https://anuskapattanaik.github.io — put that link on your resume and LinkedIn.

Note: the resume PDF contains your phone number, so once the site is public, anyone can download it. If you'd rather not, delete the two "Download resume" buttons in `index.html` before publishing.
