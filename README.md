# Name That Token

A small browser game for learning how to name **primitive**, **semantic** and **component** design tokens, styled like a thermal-printer receipt and hosted by Printy, a pixel-art printer mascot.

## How to play

Open `index.html` in any browser. No build step, no dependencies (fonts load from Google Fonts).

- **Learn the theory**: ten short pages in four chapters (The basics, Going further, In the wild, Wrap-up), each with a key idea up top: the two base layers, component tokens, a vocabulary glossary (element, prominence, status, state, depth, motion), one word per idea (synonyms from Marta Conde's glossary), the semantic formula, how real systems name things, Samantha Gordashko's front-loaded naming, and common mistakes.
- **Play**: 15 rounds drawn from 85 challenges, 3 lives, combos and a final boss.
  - *Classify*: is this token primitive or semantic?
  - *Pick the tier*: primitive, semantic or component?
  - *Glossary sort*: is this word a state, a status, a prominence or an element?
  - *Glossary*: synonyms, density, easing, inset vs outset.
  - *Naming ideas*: truncation, namespace prefixes, token type and token bloat.
  - *Build*: assemble a token name from pieces (some are decoys).
  - *Spot the error*: find the badly named token.
  - *Match the alias*: which token does a semantic or component token point to?
  - *Real world*: read real token names from GitLab, Adobe Spectrum, GitHub Primer, Nordhealth and Samantha Gordashko's examples.
- Keys `1`–`4` answer, `Enter` continues.
- **Sources & credits**: every reference used for the game, from the main menu, the bottom bar or the final receipt.

## The convention

| Layer | Pattern | Example |
| --- | --- | --- |
| Primitive: what it is | `category.family.scale` | `color.blue.500`, `space.4`, `radius.lg` |
| Semantic: what it is for | `category.concept.variant.property.state` | `color.action.primary.bg.hover`, `elevation.overlay` |
| Component: where it is used | `component.variant.property.state` | `button.primary.bg.hover` → `color.action.primary.bg.hover` |

The values are generic examples and the convention is a proposal, not an official standard. It draws on common industry practice:

- [Naming Tokens in Design Systems](https://medium.com/eightshapes-llc/naming-tokens-in-design-systems-9e86c7444676), by Nathan Curtis
- [Tokens glossary](https://continuous-daughter-04a.notion.site/Tokens-glossary-1173d7f00812809c89a7f32797ba4e0e) and [Naming Tokens in Design Systems (Figma kit)](https://www.figma.com/community/file/1096728307713953219/naming-tokens-in-design-systems), by Marta Conde
- [Design Tokens Naming Guide](https://www.namedesigntokens.guide/) and [Naming Playbook](https://www.figma.com/community/file/1372570473193150221/design-tokens-naming-playbook), by Romina Kavcic
- [A New Approach To Naming Design Tokens](https://samiamdesigns.substack.com/p/a-new-approach-to-naming-design-tokens), by Samantha Gordashko
- [Flexible Design Token Taxonomy at Intuit](https://medium.com/@NateBaldwin/creating-a-flexible-design-token-taxonomy-for-intuits-design-system-81c8ff55c59b), by Nate Baldwin
- [Practical Guide to Naming Design Tokens](https://uxdesign.cc/naming-design-tokens-9454818ed7cb), by Lukas Oppermann
- [Design Tokens Generator](https://www.design-tokens.dev/), by Evgeny Khoroshilov
- [Design Tokens Course](https://designtokenscourse.com/), by Brad Frost and Ian Frost
- [Design Tokens Community Group (W3C)](https://www.designtokens.org/)

Real-world token names in the game come from [GitLab Pajamas](https://design.gitlab.com/product-foundations/design-tokens/), [Adobe Spectrum](https://spectrum.adobe.com/page/design-tokens/), [GitHub Primer](https://primer.style/product/primitives/token-names/) and [Nordhealth](https://nordhealth.design/naming/). Other good references: [Atlassian](https://atlassian.design/tokens/design-tokens), [Duet](https://www.duetds.com/tokens/), [Engie](https://www.engie.design/fluid-design-system/design-tokens/), [NewsKit](https://newskit.co.uk/theme/foundation/design-tokens/), [Pinterest Gestalt](https://gestalt.pinterest.systems/foundations/design_tokens/overview), [Twilio Paste](https://paste.twilio.design/tokens), [Workday Canvas](https://canvas.workday.com/styles/tokens/overview/).

## Publish with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root.
