<div align="center">

# Mobile Image Generator

**App store screenshots, done in seconds.** Wrap your app screenshots in a realistic phone frame and batch-convert images to WebP — ready for store listings and marketing pages.

🌐 [Try the interactive UI](https://alazaroc.github.io/mobile-image-generator/mockup.html)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/alazaroc/mobile-image-generator/actions/workflows/ci.yml/badge.svg?event=pull_request)](https://github.com/alazaroc/mobile-image-generator/actions/workflows/ci.yml)
![Node](https://img.shields.io/badge/node-%E2%89%A526-brightgreen)
![Platform](https://img.shields.io/badge/platform-CLI%20%2B%20HTML-lightgrey)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

Two tools in one:

1. **Wrap your app screenshots in a phone frame** — adds a realistic phone mockup, a background color, and a caption text, ready for app store listings or marketing pages.
2. **Convert images to WebP** — batch-converts PNG/JPG to WebP with optional resizing, to reduce file size for the web.

---

## Preview

### Interactive UI (`mockup.html`)

Open the HTML file directly in a browser. Upload a screenshot, pick a color, type a caption, and download the result.
You can test it [here](https://alazaroc.github.io/mobile-image-generator/mockup.html)

![UI preview](images/ui-preview.png)

### CLI: before and after

| Your screenshot                                             | With phone frame + caption                                                       |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------- |
| ![Original](images/original/example/screenshot-example.png) | ![Generated](images/generated-with-mobile-format/example/screenshot-example.png) |

---

## Requirements

- Node.js ≥ 26
- Tool 2 (WebP conversion) only: `cwebp` (`brew install webp`) and `sips` (built into macOS, so this tool runs on macOS only)

## Setup

```bash
npm install
```

---

## Tool 1 — Generate phone mockups

Scans `images/original/` recursively, wraps every PNG/JPG in a phone frame, and saves the result to `images/generated-with-mobile-format/` preserving the same folder structure.

```bash
npm run generate
npm run generate -- --color "#1b3a1d"   # custom background color
```

**Configure captions:** edit [captions.json](captions.json). Key = relative path from `images/original/`, value = caption text. Images without an entry are processed with no caption.

```json
{
  "en/home.png": "Your summary at a glance",
  "es/home.png": "Tu resumen de un vistazo"
}
```

---

## Tool 2 — Convert to WebP

Converts images from a source folder to WebP format (with optional resizing) and saves them to `images/converted-to-webp/`.

```bash
npm run convert:original    # converts images/original/   → images/converted-to-webp/original/
npm run convert:generated   # converts images/generated-with-mobile-format/ → images/converted-to-webp/generated/
```

Options (append after `--`):

```bash
npm run convert:generated -- -w 800      # resize to 800px wide (default: 600)
npm run convert:generated -- -q 90       # WebP quality 0-100 (default: 85)
npm run convert:generated -- --no-resize # convert format only, no resize
```

---

## Full pipeline

Run both tools in sequence — generate mockups, then convert them to WebP:

```bash
npm run all
```

---

## Folder structure

```text
images/
├── original/                        # ← Place your screenshots here (any subfolder depth)
│   └── example/                     # Example included in repo
├── generated-with-mobile-format/    # ← Output of npm run generate
└── converted-to-webp/
    ├── original/                    # ← Output of npm run convert:original
    └── generated/                   # ← Output of npm run convert:generated
```

---

## Maintainer

**Alejandro Lazaro Chueca** — [@alazaroc](https://github.com/alazaroc) on GitHub.

Open an [issue](https://github.com/alazaroc/mobile-image-generator/issues) or a [pull request](https://github.com/alazaroc/mobile-image-generator/pulls) for questions, bugs, or contributions.

## License

[MIT](LICENSE)
