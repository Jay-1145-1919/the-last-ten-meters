# The Last Ten Meters

A keyboard-controlled 2D orbital docking and cargo-recovery game. Open
`index.html` directly in a browser to play offline.

## Deploy to GitHub Pages

1. Upload this folder's contents, including `.github/workflows/pages.yml`,
   to the root of a GitHub repository using the `main` branch.
2. In **Settings → Pages → Build and deployment**, set **Source** to
   **GitHub Actions**.
3. Under **Actions → Deploy The Last Ten Meters**, select **Run workflow**
   if the initial push did not deploy. Open the URL from the completed
   deployment. Submit that URL in Gradescope.

## Controls and progress

- **A / D** or **Left / Right** turns the shuttle.
- **W / S** or **Up / Down** applies forward or reverse thrust.
- **Shift** reduces thrust and turn speed for fine adjustments.
- **Space** toggles the cargo tether in Mission 4.
- **Esc** pauses or resumes flight. **R** restarts the current attempt.
- **T** opens the replay after a failed attempt.

Use the numerical distance, speed, and alignment readouts to approach the
docking point from the open side. Each successful mission unlocks its award
and the next mission. Progress and awards are saved in the current browser
at the current game address. An attempt in progress starts over on reload.
