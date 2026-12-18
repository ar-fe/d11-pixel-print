# D11 Pixel Print

Single-file web page for printing tube labels on a NIIMBOT D11-H (300 dpi) from a phone over Web Bluetooth,
with pixel-exact control over the 1-bit image.

- `site/index.html` — the whole page: UI, label layout, glyph rasterization, printer protocol. No external files;
  the FeDIN font (SIL OFL 1.1, github.com/ar-fe/fedin-clean) is embedded as base64.
- `.github/workflows/pages.yml` — every push to `main` publishes `site/` to GitHub Pages.

Web Bluetooth needs HTTPS: open the Pages address in Chrome on Android, or in Bluefy on iPhone.
