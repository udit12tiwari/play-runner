# Velocity Run — Single-file HTML5 Endless Runner

This repository contains a single-file HTML5 game, `index.html`.

This project is configured to deploy to GitHub Pages via a GitHub Actions workflow. The site will serve the repository root, allowing `index.html` to be served as the homepage.

How to use

- Push changes to the `main` branch. The GitHub Actions workflow `.github/workflows/deploy.yml` will run and publish the repository to GitHub Pages.

Notes

- No build step is required; the repository root is published as-is.
- If you prefer to host from the `docs/` folder, move `index.html` there and adjust the workflow to upload `docs/` instead.
