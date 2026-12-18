# EmergentX
A browser-based cellular automata laboratory. Explore deterministic emergence using Conway's Life and custom outer-totalistic rules. Fixed dead boundaries; random seeds are not reproducible unless the cell state is saved. Journal snapshots contain cells, rules and dimensions. Population history exports CSV. No backend or analytics. Offline caching requires a successful first visit over HTTPS or localhost. Browser installation support varies.

## Run
Use `python -m http.server 8000` and open localhost:8000. For GitHub Pages upload the extracted contents (including .github), then Settings → Pages → Deploy from branch → main / root.

## Tests
`npm test` runs engine tests. `npm install`, `npx playwright install chromium`, `npm run test:browser` run browser checks. CI and CodeQL are configured; their results must be verified after upload.

## Reference
Martin Gardner (1970), Mathematical Games: The fantastic combinations of John Conway's new solitaire game 'life', Scientific American 223(4), 120–123. Simulated results are not empirical physical measurements.
