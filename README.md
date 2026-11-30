# Liliia Teodorovych — Profile Website

A responsive personal profile website inspired by the simple two-column GitHub-style profile page in `yurkovskiy/yurkovskiy.github.io`.

## Files

- `index.html` — page content and structure
- `style.css` — layout, colors, typography, and responsive styles
- Profile image — loaded from your public GitHub avatar URL

## Run locally

No build tools or dependencies are required.

1. Download and extract the project.
2. Open `index.html` in your browser.

For a local development server, run this from the project directory:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. Create a public repository named `lteod.github.io` (or use another repository and enable Pages from its settings).
2. Upload the contents of this project so `index.html` is in the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Before publishing

- Check the LinkedIn link in `index.html` and replace it with your exact profile URL.
- Review the experience, education, language, and project descriptions for accuracy.
- The profile image currently loads from your public GitHub avatar. Replace the image URL in `index.html` if you prefer another photo.
