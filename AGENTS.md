# Project Guide

## Architecture

This is a dependency-free static portfolio deployed on Netlify. All page markup, styling, and client-side behavior live in `index.html`. Netlify deployment and response headers are configured in `netlify.toml`.

## Key Files

- `index.html`: Portfolio content, responsive styles, and interactive JavaScript.
- `netlify.toml`: Publish directory and security/cache headers.
- `README.md`: Project overview and local usage instructions.
- `.netlify/results.md`: Build-mode completion summary for the current task.

## Conventions

- Preserve the single-page, section-based structure and existing visual language.
- Use semantic HTML and accessible labels for interactive controls.
- Keep CSS custom properties in `:root` as the source of truth for colors and typography.
- Use vanilla JavaScript and avoid dependencies unless a requested feature clearly requires one.
- Animate only `transform` and `opacity` where practical, and respect `prefers-reduced-motion`.
- Keep contact details and the name “Harsh Gupta” consistent across metadata, navigation, hero content, and footer content.

## Deployment

The Netlify publish directory is the repository root. No build command is required.
