---
inclusion: always
---

# Mobile Image Generator

Generates Play Store screenshots: wraps app screenshots in a phone mockup (Puppeteer rendering `mockup.html`) with background color and caption, then converts to WebP.

## Commands

```bash
npm run generate                    # images/original/** -> images/generated-with-mobile-format/**
npm run generate -- --color "#hex"  # override background color (default #4a8c4e)
npm run convert:original            # images/original/ -> images/converted-to-webp/original/
npm run convert:generated           # generated-with-mobile-format/ -> images/converted-to-webp/generated/
npm run all                         # generate + convert:generated
```

`convert:*` accept `-w <px>` (default 600), `-q <0-100>` (default 85) and `--no-resize`. There are no test or lint commands.

## Notes

- `captions.json` maps `"relative/path.png": "caption"`, paths relative to `images/original/`. A missing entry means no caption.
- `generate` finds PNG/JPG recursively and keeps the folder structure.
- `mockup.html` also works standalone in a browser.
- `.gitignore` ignores `images/original/**` and every output directory, except the `example/` demo folders.

## Adding screenshots

1. Drop PNG/JPG anywhere under `images/original/`.
2. Add a caption to `captions.json` if needed.
3. Run `npm run all`.
