# AI Safety Index (ASI)

ASI presents a snapshot of AI agent safety and task capability. The site includes model rankings, a benchmark atlas, an interactive results explorer, and a seven-dimension taxonomy.

In Results Explorer, select a benchmark row, a dimension header, or a mapped cell to change the ranking scope. The matrix shows label weights, not model scores. The scenario filter narrows the matrix; a dimension header still ranks models using their global dimension score.

The site is static and has no build step. Open `index.html` or run `python3 -m http.server 8000` from this directory to preview it. English is the default; the header language switch remembers the reader's choice in the browser.
