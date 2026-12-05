# Pixelized Art Creator (Yoto 16×16 Icon Maker)

A lightweight, 100% client-side web app for creating **16×16 pixel art icons** for Yoto Player and Yoto Mini Make Your Own (MYO) cards—hosted on GitHub Pages with no backend or API keys required.

Adapted from [YoPix](https://github.com/trywait/yopix-public) (MIT License).

## Live Site

Once GitHub Pages is enabled in repository Settings → Pages (Source: **GitHub Actions**), the app automatically deploys to:

https://alisonrosenzweig.github.io/pixelizedartcreator/

## Features

- **Photo to 16×16 Pixel Art**: Upload a photo, crop to square, choose an auto color count (`2`–`256`) or snap directly to a premade palette, then edit individual pixels.
- **Emoji to 16×16 Pixel Art**: Search categorized emojis or type/paste any emoji from your OS/iPhone keyboard, preview at 16×16, convert, and edit manually.
- **Blank 16×16 Canvas**: Start drawing from scratch with a Yoto-friendly starter palette.
- **Premade Color Palettes**: Switch palettes during conversion or editing—including **Yoto LED Brights** (no pure black, tuned for RGB LED matrices), **PICO-8 (16)**, **Sweetie 16**, **DawnBringer 16**, **Endesga 32**, and **Bedtime / Night**.
- **Desktop & iPhone/Touch Pixel Editor**: Brush, flood-fill bucket, eraser, eyedropper, RGBA color picker, undo/redo, and smooth pointer/touch drag-painting (`touch-action: none`).
- **True 16×16 PNG Export**: Downloads ready-to-upload `16×16` PNG icons for Yoto MYO cards.

## Local Development

```bash
npm install
npm run dev
```

## Static Build (GitHub Pages)

```bash
npm run build
```

Outputs a static site to `./out/`, deployed automatically on push to `main` via `.github/workflows/deploy.yml`.
