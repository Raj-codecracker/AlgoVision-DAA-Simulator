# AlgoVision — DAA Simulator

An interactive, browser-based Design and Analysis of Algorithms learning project. Explore algorithms with animated traces, editable inputs, operation counts, complexity notes, and performance comparisons.

## Run locally

No build step, package manager, or backend is required. Open `index.html` in a browser, or serve the folder with Python:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Modules

- **Sorting:** Bubble, Selection, Insertion, Merge, Quick, and Heap sort. Edit or randomize input, step through operations, adjust speed, and inspect comparisons and moves.
- **Searching:** Linear and Binary search with target input and live comparison counts.
- **Graph paths:** Dijkstra shortest paths on a weighted graph, with step and run controls.
- **Dynamic programming:** 0/1 Knapsack table, selected items, and optimum value.
- **Greedy:** Fractional Knapsack, ranked by value-to-weight ratio.
- **Performance lab:** Compare selected sorting algorithms on the same random array using operation counts and measured browser runtime.
- **Algorithm library:** Search a compact reference of 19 algorithms and their core complexity assumptions.

The interface is responsive and includes a light theme toggle. It uses vanilla HTML, CSS, and JavaScript, so GitHub Pages can serve it directly.

## Deploy with GitHub Pages

1. Push the project to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. Wait for the Pages build. The public URL will appear in the Pages settings.

This repository includes a GitHub Actions workflow that deploys the root directory to Pages when changes are pushed to `main`. Enable Pages with **GitHub Actions** as the build source if you prefer that workflow.

## Project structure

```text
AlgoVision-DAA-Simulator/
├── index.html
├── styles.css
├── app.js
├── README.md
├── LICENSE
└── .github/workflows/pages.yml
```

## Notes

Runtime measurements are illustrative and browser/device dependent; operation counts and asymptotic complexities are shown separately. Dijkstra's algorithm assumes non-negative edge weights. Binary search requires sorted input (the simulator sorts it automatically).

## License

MIT — see [LICENSE](LICENSE).
