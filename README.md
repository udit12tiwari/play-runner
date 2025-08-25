# Velocity Run — Single-file HTML5 Endless Runner

This repository contains a single-file HTML5 game, `index.html`.

This project is configured to deploy to GitHub Pages via a GitHub Actions workflow. The site will serve the repository root, allowing `index.html` to be served as the homepage.

How to use

- Push changes to the `main` branch. The GitHub Actions workflow `.github/workflows/deploy.yml` will run and publish the repository to GitHub Pages.

Notes

- No build step is required; the repository root is published as-is.
- If you prefer to host from the `docs/` folder, move `index.html` there and adjust the workflow to upload `docs/` instead.

Controls & Help

- Primary controls: tap or click the game canvas to jump. Holding down (long-press / hold click) makes the runner slide.
- Quick tap = jump. Hold = slide. Use these to avoid spikes (jump) and to pass under drones (slide).
- UI buttons: `Start` begins a run, `Restart` retries after a game over, and `Home` returns to the start screen.
- Sound: toggle audio with the sound button (text updates between "Sound: On" and "Sound: Off").
- Scoring: collect floating orbs to gain points. Score increases over time and the difficulty (speed) ramps up automatically.

Desktop keyboard controls

- Space / Arrow Up / W — Jump (quick press)
- Arrow Down / S — Slide (hold)
- Enter — Start a run from the start screen

Mobile / Touch controls

- Tap — Jump (quick tap under ~180ms)
- Hold — Slide (press and hold on the canvas)

Tips

- Short quick taps work best for precise jumps. If you're on mobile, a single tap on the canvas performs the jump.
- Holding the pointer down will put the player into a sliding posture (useful for low obstacles).
- The HUD shows your current score, high score, and a speed multiplier so you can see difficulty ramping.

Reset high score

The game saves the best score in the browser's Local Storage under the key `vrun:high`.
To reset the high score from the browser console run:

	localStorage.removeItem('vrun:high')

If you prefer to clear all saved data for the site you can run:

	localStorage.clear()

Support

If you find any issues or want improvements (mobile tweaks, keyboard controls, packaging into a `docs/` folder for Pages, etc.), open an issue or a pull request.
