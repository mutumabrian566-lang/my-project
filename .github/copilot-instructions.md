# Copilot Instructions for This Codebase

## Overview
This project is a static website primarily using HTML and CSS. The structure is flat, with many HTML files and CSS stylesheets. There are no build tools, frameworks, or JavaScript logic present in the main files. The site appears to be a portfolio, product, or informational site, possibly for a brand (e.g., Nike-themed based on image assets).

## Key Directories and Files
- Main HTML files are in the root directory (e.g., `index.html`, `index30.html`, etc.).
- CSS files are also in the root (e.g., `css.css`, `style.css`, etc.).
- Images are stored in `img/` and `Images/` directories, with some nested folders for organization.
- The `.github/` directory is for project configuration and instructions (this file).

## Patterns and Conventions
- **HTML Structure:** Each HTML file is standalone, with its own `<head>` and `<body>`. Navigation bars and logos are repeated across files.
- **CSS Usage:** Stylesheets are linked via `<link rel="stylesheet" href="...">` in each HTML file. There is no CSS pre-processing or modularization.
- **Assets:** Images are referenced with relative paths (e.g., `img/nike-logo-0.png`).
- **No JavaScript:** There is no client-side scripting in the main files.

## Developer Workflows
- **Editing:** Open and edit HTML/CSS files directly. No build or test steps are required.
- **Previewing:** Use a local web server or VS Code Live Preview to view changes. No special commands are needed.
- **Adding Pages:** Duplicate an existing HTML file and update content as needed. Link new pages in navigation bars.
- **Styling:** Add or update CSS in the relevant stylesheet. Multiple stylesheets may exist; check which one is linked in each HTML file.

## Project-Specific Notes
- **Image Organization:** Some images are duplicated across `img/` and `Images/`. Use consistent paths when referencing assets.
- **Navigation:** Navigation links are hardcoded. Update all relevant HTML files when adding or removing navigation items.
- **Responsiveness:** Check and update meta viewport tags and CSS for mobile compatibility.

## Example: Adding a New Page
1. Copy an existing HTML file (e.g., `index.html` → `index31.html`).
2. Update the `<title>`, content, and navigation links.
3. Add or update CSS as needed in the linked stylesheet.
4. Reference images from `img/` or `Images/` using relative paths.

## Key Files
- `index.html`, `index30.html`, etc.: Main site pages
- `css.css`, `style.css`, etc.: Stylesheets
- `img/`, `Images/`: Image assets

---

For questions or improvements, update this file in `.github/copilot-instructions.md`.
