# DesignKit OSS v1.0.0 — Test report

Tested on 8 December 2026 (Asia/Karachi).

## Calculation tests

**11 tests passed, 0 failed**, using Node.js 24 and the built-in test runner.

Covered A4 with bleed, inches/cm, zero bleed, invalid print values, short/long HEX, RGB, white/red/black CMYK including the division-by-zero edge case, CMYK input, invalid colors, ratio reduction, both resize directions, rounding, and image dimension/pixel limits.

Run: `node --test tests/core.test.cjs`.

## Browser integration

**27 checks passed, 0 failed**, in the available Codex in-app browser, served over local HTTP. Open `tests/browser.html` through a local server to reproduce.

- Initial print result and physical-size preservation when changing units.
- HEX black, invalid HEX feedback, RGB red.
- Height-based aspect ratio calculation.
- Generated 160 × 100 transparent PNG decoded successfully; locked resize produced 80 × 50.
- PNG, JPEG and WebP exports decoded to the requested 80 × 50 dimensions with correct MIME types and download filenames.
- Pixel inspection confirmed preserved alpha in PNG/WebP and white fill in JPEG.
- Changing dimensions invalidated stale downloads.
- Oversized output, unsupported input and corrupt PNG were rejected.
- All four panels fit a 390px iframe without horizontal overflow.
- Theme toggle and keyboard tab navigation worked.

## Manual browser review

Reviewed desktop appearance in dark and light themes. Verified the selected light theme persisted across reload. Exercised HEX and CMYK form conversion and aspect-ratio input using browser controls. The copy button displayed its success notification; independent clipboard contents were not readable through the test environment, so end-to-end clipboard contents are not asserted.

The native file chooser test was interrupted by the preview environment. Image processing was instead exercised through the browser integration runner's generated File input, including the resulting downloadable blobs. The operating system Save dialog and drag-and-drop gesture were not independently verified.

One MutationObserver diagnostic without a source URL was reported by the browser environment; it did not interrupt the integration suite. Its origin was not established.

## Scope and limits

No claim of testing every browser or device. Test current Safari, Firefox, Chrome and real mobile browsers as release coverage grows. The 390px check verifies layout overflow, not a full accessibility audit. This is an initial version; ICC color management, animated exports, batch processing and metadata retention are outside v1 scope.

The GitHub repository was not modified and the production site was not deployed or checked by this delivery. Follow GITHUB-PAGES.md, then verify the live URL.
