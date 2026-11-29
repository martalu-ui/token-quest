# Token Quest

A small browser game for learning how to name **primitive** and **semantic** design tokens, styled like a thermal-printer receipt and hosted by Printy, a pixel-art printer mascot.

## How to play

Open `index.html` in any browser. No build step, no dependencies (fonts load from Google Fonts).

- **Learn the theory**: five short pages with color swatches, the spacing scale, radii, a semantic formula breakdown and common mistakes.
- **Play**: 12 rounds drawn from 25 challenges, 3 lives, combos and a final boss.
  - *Classify*: is this token primitive or semantic?
  - *Build*: assemble a token name from pieces (some are decoys).
  - *Spot the error*: find the badly named token.
  - *Match the alias*: which primitive does a semantic token point to?
- Keys `1`–`4` answer, `Enter` continues.

## The convention

| Layer | Pattern | Example |
| --- | --- | --- |
| Primitive: what it is | `category.family.scale` | `color.blue.500`, `space.4`, `radius.lg` |
| Semantic: what it is for | `category.concept.variant.property.state` | `color.action.primary.bg.hover` |

The values are generic examples and the convention is a proposal, not an official standard. It draws on common industry practice:

- [Naming Tokens in Design Systems](https://medium.com/eightshapes-llc/naming-tokens-in-design-systems-9e86c7444676), by Nathan Curtis
- [Material 3 design tokens](https://m3.material.io/foundations/design-tokens/overview)
- [Adobe Spectrum design tokens](https://spectrum.adobe.com/page/design-tokens/)
- [Design Tokens Community Group (W3C)](https://www.designtokens.org/)

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root.
