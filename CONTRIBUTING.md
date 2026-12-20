# Contributing to GitExplore-Hub

Thanks for your interest in contributing to GitExplore-Hub! This guide explains how to run the project locally, where everything lives, and how to submit changes.

## Running Locally

GitExplore-Hub is a static web application built with HTML, CSS, and vanilla JavaScript—no build step or package installation is required.

1. **Fork and clone the repository**
   ```bash
   git clone https://github.com/<your-username>/GitExplore-Hub.git
   cd GitExplore-Hub
   ```

2. **Start a local static server**
   Opening HTML files directly via `file://` can interfere with navigation or browser storage, so serve the folder over HTTP using either option below:
   - **VS Code Live Server:** Open the folder in VS Code, right-click `index.html`, and choose **Open with Live Server**.
   - **Python HTTP Server:**
     ```bash
     python -m http.server 8000
     ```
     Then open `http://localhost:8000` in your browser.

   *(Note: Searches query the public GitHub REST API at `https://api.github.com`, which enforces unauthenticated rate limits per IP.)*

## Codebase Overview

- `index.html` — Main search interface containing the theme toggle, creation-date filter, search mode selector (`Standard Username Search`, `Find Teammates`, `Open Source Issues`), sidebar for recent searches and favorites, results grid, and pagination controls.
- `profile.html` — Standalone profile detail view that reads the `?username=<login>` query parameter, fetches user metadata from `https://api.github.com/users/<username>`, and displays stats alongside a link to GitHub.
- `script.js` — Application logic for theme toggling, `localStorage` persistence (saved theme, recent searches, and favorites), mode-based GitHub API queries, user and issue card rendering, event listeners, and pagination.
- `style.css` — Styling for light and dark themes (`[data-theme="dark"]`), header banner, filters, sidebar cards, profile/issue cards, and responsive layout rules.
- `images/` — Static image assets referenced by `style.css`.

## How to Contribute

### 1. Claiming an Issue
- Browse the [open issues](https://github.com/parnikachoudhary/GitExplore-Hub/issues) (look for `good first issue` if you are new to the repo).
- Check that the issue has no assignee or linked PR, then leave a brief comment letting maintainers know you are working on it.

### 2. Branching
- Keep your fork's `main` branch up to date with `upstream/main`.
- Create a focused branch for each issue instead of committing directly to `main`:
  ```bash
  git checkout -b fix/short-description
  ```

### 3. Testing Your Changes
Because there is no automated test suite yet, test your changes manually in the browser before opening a PR:
- Check light and dark theme toggling and reload to confirm `localStorage` state persists.
- Test all three search modes (`Standard Username Search`, `Find Teammates`, and `Open Source Issues`), pagination (`Previous` / `Next`), favorites, and recent searches.
- Verify clicking **Explore Profile** opens `profile.html?username=<login>` cleanly and check the browser DevTools console for errors.

### 4. Submitting a Pull Request
- Keep diffs small and scoped strictly to the issue you are solving.
- Commit with a clear, concise message (for example, `docs: add CONTRIBUTING.md (#3)` or `fix: ...`).
- Push your branch to your fork and open a pull request against `main`:
  - Reference the issue in the description (e.g., `Closes #3`).
  - Briefly explain what changed and how you verified it in the browser.
