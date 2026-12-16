# Contributing to DesignKit OSS

Thanks for helping make everyday design work easier.

## Report a problem

Open an issue at https://github.com/infosarimsaleem-hub/designkit-oss/issues . Include:

- Tool name, browser and operating system.
- Exact steps and sample input values.
- Expected result and actual result.
- A screenshot if useful. Use a non-sensitive sample image for image bugs.

## Make a change

1. Fork the repository and create a descriptive branch.
2. Serve the folder with `python3 -m http.server 8000` and open `http://localhost:8000` .
3. Keep the change focused. Preserve the buildless HTML/CSS/JavaScript approach and local-only image processing.
4. Keep calculations in `core.js` and interface behavior in `script.js`. Use descriptive names and comments for non-obvious math or browser constraints.
5. Add meaningful regression tests for behavior changes. Run `node --test tests/core.test.cjs` and open `/tests/browser.html` on the local server.
6. Check desktop and narrow layouts, dark/light themes, keyboard navigation, invalid inputs and applicable output downloads.
7. Open a pull request explaining the problem, resulting behavior, and checks performed. Include before/after screenshots for visible changes.

Do not introduce telemetry, external font services, server uploads, or paid dependencies without first discussing the change in an issue. Treat selected files and filenames as untrusted data; use textContent rather than injecting them as HTML. Keep file-size and canvas limits in place.

Be respectful, constructive, and specific in discussions. Contributions are made under this project's MIT license. Do not submit assets or code you do not have the right to license.
