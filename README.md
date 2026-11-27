# Warhammer 40K Beginner's Lore Guide (HW5)

## Web Component
`<vox-transmission>` is on the home page (`index.html`), below the Major Faction List.
Code: `vox-transmission.js`. Styles: the vox section of `styles.css`.

## SSG Exercise
Folder: `ssg-exercise/` (Eleventy).
Pages to preview: Home (`index.html`) and Contact without JavaScript (`form-no-js.html`).
Both share the footer in `ssg-exercise/src/_includes/footer.html`.
Install, build, and preview commands are in `ssg-exercise/README.md`.

## Design Note
**What the visitor wants:** to read a random "intercepted vox transmission" (a fact from the Useless Facts API) without leaving the page.

**Tracing one action:** The visitor presses "Intercept transmission".
1. The click listener calls `loadTransmission()`.
2. It sends a GET request with `fetch()` to `https://uselessfacts.jsph.pl/api/v2/facts/random?language=en`.
3. It checks `response.ok`, parses the JSON, and checks that `text` and `source` are strings.
4. It puts `text` into the message paragraph and `source` into the "Origin" line using `textContent`, and updates the status.

**While waiting:** the status says "Receiving transmission..." and the button is marked `aria-disabled` so it can't be pressed twice.
**On success:** the new fact and origin appear and the status says "Transmission N received."
**On failure:** the previous fact stays, and the status turns red: "Transmission lost. Check your connection and press the button to try again." Pressing the button again retries without reloading.

The status paragraph has `role="status"` so screen readers announce each change.
The "Hide/Show transmission details" button outside the component toggles the `compact` attribute, and that choice is saved in `localStorage` under `hw5-vox-mode`.