# News Graph

An interactive map of world news from December 1–30, 2026, drawn like a note-taking app's graph view.

- **Dots** are news stories; bigger dots are key terms (people, places, companies, events).
- **Lines** show how stories connect, each with a reason.
- Filter by topic or week, search, zoom to unfold older stories, and follow ready-made threads.
- Light and dark modes.
- Real photos of key people, loaded live from Wikipedia (only when the page is hosted outside Claude, e.g. on GitHub Pages).

Open `index.html` in a browser. It needs no build step; it loads [d3](https://d3js.org/) from cdnjs.

The "Explain it like I'm new to this" and "What does this mean?" features use Claude and only work when the page is opened as a Claude artifact. Elsewhere those buttons are hidden.
