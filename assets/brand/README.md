<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./zisul-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./zisul-header-light.svg" />
    <img alt="Zisul" src="./zisul-header-light.svg" height="48" />
  </picture>
</p>

# Zisul Brand Assets / 品牌视觉资产

Official flat, anti-aliased vector and supersampled raster brand assets for **Zisul**.

All SVG files use **solid flat colors only** (zero gradients, zero filters, zero nested transforms), tucked `#38BDF8` accent bevels to prevent 45° edge color-conflation fringing, and `shape-rendering="geometricPrecision"`.

## Color Palette / 品牌色板

| Role | Name | HEX | Usage |
| :--- | :--- | :--- | :--- |
| Primary Dark | 深炭黑 | `#0F1115` | Dark surfaces, app icon/avatar background, light-theme logo fill |
| Surface Slate | 暗板岩 | `#1C212B` | Elevated panels, borders, dividers |
| Primary Light | 纯净白 | `#F4F6F8` | Dark-theme logo fill and high-contrast foreground |
| Accent | 冰青蓝 | `#38BDF8` | Solid flat diagonal bevel accent, focus states, primary CTAs |

## Vector Assets (SVG)

| File | Native Size | Usage |
| :--- | :--- | :--- |
| [`zisul-logo-dark.svg`](./zisul-logo-dark.svg) | `420×120` | Primary horizontal lockup for dark backgrounds |
| [`zisul-logo-light.svg`](./zisul-logo-light.svg) | `420×120` | Primary horizontal lockup for light backgrounds |
| [`zisul-header-dark.svg`](./zisul-header-dark.svg) | `264×48` | Compact 1:1 left-aligned header for dark GitHub READMEs / navbars |
| [`zisul-header-light.svg`](./zisul-header-light.svg) | `264×48` | Compact 1:1 left-aligned header for light GitHub READMEs / navbars |
| [`zisul-logo-stacked-dark.svg`](./zisul-logo-stacked-dark.svg) | `240×240` | Centered stacked lockup for dark surfaces |
| [`zisul-logo-stacked-light.svg`](./zisul-logo-stacked-light.svg) | `240×240` | Centered stacked lockup for light surfaces |
| [`zisul-icon-dark.svg`](./zisul-icon-dark.svg) | `120×120` | Flat rounded app icon with crisp 1px half-pixel-aligned border |
| [`zisul-icon-light.svg`](./zisul-icon-light.svg) | `100×100` | Transparent standalone icon for light backgrounds |
| [`zisul-icon-mono.svg`](./zisul-icon-mono.svg) | `100×100` | Single-color icon (`fill="currentColor"`) |
| [`zisul-favicon.svg`](./zisul-favicon.svg) | `64×64` | Pixel-grid-snapped favicon (exact integer center seam at 16/32/64px) |

## Raster Assets (PNG / ICO)

Generated via 4× supersampling and gamma-correct linear-light Lanczos downsampling. Transparent lockups use two-background matte difference recovery (zero black/white halos).

| File | Size | Usage |
| :--- | :--- | :--- |
| [`zisul-avatar-1024.png`](./zisul-avatar-1024.png) | `1024×1024` | Full-bleed square master avatar |
| [`zisul-avatar-512.png`](./zisul-avatar-512.png) | `512×512` | GitHub organization & social avatar |
| [`zisul-avatar-256.png`](./zisul-avatar-256.png) | `256×256` | Small avatar / profile fallback |
| [`zisul-icon-192.png`](./zisul-icon-192.png) | `192×192` | Android / PWA home-screen icon |
| [`zisul-apple-touch-icon-180.png`](./zisul-apple-touch-icon-180.png) | `180×180` | iOS / Safari touch icon |
| [`favicon.ico`](./favicon.ico) | `16/32/48` | Multi-frame browser favicon |
| [`zisul-favicon-64.png`](./zisul-favicon-64.png) | `64×64` | Raster favicon (`64px`) |
| [`zisul-favicon-32.png`](./zisul-favicon-32.png) | `32×32` | Raster favicon (`32px`) |
| [`zisul-favicon-16.png`](./zisul-favicon-16.png) | `16×16` | Raster favicon (`16px`) |
| [`zisul-logo-dark-2x.png`](./zisul-logo-dark-2x.png) | `840×240` RGBA | Transparent 2× dark-background lockup (PPT / Word / Email) |
| [`zisul-logo-light-2x.png`](./zisul-logo-light-2x.png) | `840×240` RGBA | Transparent 2× light-background lockup (PPT / Word / Email) |

## Brand Board Reference

> Concept direction reference (`brandkit-3x3.jpg`); production logo geometry and flat colors follow the SVG/PNG assets listed above.

![Zisul Brand Kit Overview](./brandkit-3x3.jpg)
