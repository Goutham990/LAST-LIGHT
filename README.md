# LAST-LIGHT

A browser-based project published through GitHub Pages.

**Live site:** https://goutham990.github.io/LAST-LIGHT/  
**Repository:** https://github.com/Goutham990/LAST-LIGHT

---

## Overview

LAST-LIGHT is served from a root-level `index.html` entry point. The repository is currently structured as a lightweight static-site project, with no separate package manifest or build configuration visible at the repository root.

This README documents the verified project structure and the steps needed to run and publish the site. The application's specific purpose, feature set, and implementation libraries are not described here because the source file could not be inspected in the available repository view.

## Project Structure

```text
LAST-LIGHT/
├── index.html    # Website entry point
└── README.md     # Project documentation
```

## Run Locally

You can serve the project locally with Python's built-in HTTP server.

1. Clone the repository:

   ```bash
   git clone https://github.com/Goutham990/LAST-LIGHT.git
   ```

2. Open the project directory:

   ```bash
   cd LAST-LIGHT
   ```

3. Start a local server:

   ```bash
   python -m http.server 8000
   ```

4. Open the following address in your browser:

   ```text
   http://localhost:8000
   ```

A local server is a reliable way to preview a static website while preserving normal browser URL and asset-loading behavior.

## Deployment

The repository has a GitHub Pages site:

**https://goutham990.github.io/LAST-LIGHT/**

To configure or review its publishing source:

1. Open the repository's **Settings**.
2. Select **Pages**.
3. Review the configured **Build and deployment** source.
4. For a branch-based deployment, select the branch and folder containing `index.html` (the repository root for the current layout).

Because the entry point is already at the repository root, a separate build output directory is not indicated by the current file structure.

## Contributing

1. Fork the repository.
2. Create a branch for your change:

   ```bash
   git checkout -b feature/your-change
   ```

3. Make and test your changes locally.
4. Commit and push your branch.
5. Open a pull request with a description of the change.

## License

No license information was visible in the repository overview. Unless a license is added to the repository, reuse and redistribution permissions should not be assumed.

---

<p align="center">
  Created by <a href="https://github.com/Goutham990">Goutham Karamtoth</a>
</p>
