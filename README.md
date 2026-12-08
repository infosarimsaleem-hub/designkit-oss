# DesignKit OSS

**Less calculating. More creating.**

A free, privacy-first toolkit for graphic designers and print professionals. Plain HTML, CSS, and JavaScript. No build process, dependencies, accounts, paid APIs, or database.

**Version:** 1.0.0 · **License:** MIT

Intended deployment: https://saim-saleem.github.io/designkit-oss/ (available after the repository owner enables GitHub Pages).

## Four tools

- **Print calculator:** A3, A4, A5, US Letter, business-card and custom sizes; mm/cm/inches; resolution in PPI; bleed per edge; trim and full-size pixels. Pixel dimensions round upward. Changing units preserves the physical size.
- **Image resizer/converter:** PNG, JPEG and WebP input/output, proportional resizing or independent width/height, JPEG/WebP quality, transparent PNG/WebP and configurable JPEG background. Download the actual converted image. Files are processed entirely with browser Canvas.
- **Color converter:** HEX (3 or 6 digits), RGB, and approximate CMYK as inputs and outputs. Includes swatch and copyable results. CMYK uses a simple mathematical conversion without an ICC profile; use a professional color-managed workflow for press accuracy.
- **Aspect ratio:** Reduce dimensions to their simplest ratio and resize by width or height; common presets and rounded pixel output.

## Open it now

Extract the ZIP and double-click `index.html`. Keep its neighboring files together. All assets are local; the core tools do not require an internet connection. Browser clipboard access and preference persistence can vary for local files. On HTTPS GitHub Pages, clipboard and storage work subject to browser permissions.

For local development or browser integration tests, run from this folder:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 . No package install is needed.

## Publish on GitHub Pages

Follow [GITHUB-PAGES.md](GITHUB-PAGES.md) for the exact upload steps for **Saim-Saleem/designkit-oss**. Upload the extracted contents with `index.html` at the repository root. Do not upload the ZIP itself as the website.

## Files

```text
index.html          Accessible interface and content
style.css           Responsive dark and light themes
core.js             Pure calculations and validation
script.js           Interface behavior and local image processing
favicon.svg         Original vector mark
README.md           Project guide
GITHUB-PAGES.md      Upload and publishing instructions
LICENSE             MIT license
CONTRIBUTING.md     Contribution guidelines
TEST-REPORT.md      Verification and known limits
.nojekyll           Optional GitHub Pages static-site marker
 tests/
   core.test.cjs     Dependency-free Node tests
   browser.html      Browser integration test runner
   browser.js        Generated-image and UI tests
```

## Privacy and limits

No analytics, tracking scripts, remote fonts, cookies, fetch requests or image uploads in the application. Only the chosen theme is saved in local storage. Opening GitHub links takes you to GitHub, whose own policies apply. Hosting providers may keep ordinary access logs.

Images: maximum 25 MB input and 40 megapixels decoded; output dimensions 1–12,000 px per side and at most 40 megapixels. Browser/device memory limits may be lower. Inputs are decoded before the megapixel check, so very large compressed files can still consume memory. Animated WebP exports as a still image. Metadata, embedded print-resolution tags, and color profiles are not deliberately preserved. Set print resolution separately in your design software. Unsupported encoders are reported instead of silently downloading the wrong format.

Print: bleed is added twice to each trim dimension, once per edge. PPI refers to pixels per inch and is not the printer's hardware DPI. The diagram is illustrative. Aspect ratio diagrams are also illustrative; the numeric result is authoritative.

Dark/light mode follows the system until a theme is selected, then remembers the choice where browser storage is available. Keyboard users can navigate the tool tabs with Left/Right, Home/End, then Tab into fields.

## Tests

With Node.js installed:

```sh
node --test tests/core.test.cjs
```

With the local HTTP server running, open http://localhost:8000/tests/browser.html . This generates its own transparent test image and reports checks for all four tools, export types, pixel dimensions, alpha, invalid data, mobile overflow, keyboard tabs and theme switching. Tests are optional for deployment and need no third-party libraries.

See [TEST-REPORT.md](TEST-REPORT.md) for results and scope. This release was tested in the available in-app browser, not across every desktop/mobile browser.

## Contribute

Bug reports and improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md). This initial release does not claim existing users, adoption, or any external program eligibility.

Copyright (c) 2026 Saim-Saleem. Released under the [MIT License](LICENSE).
