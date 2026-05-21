# NOTICE

`dedesfr` is a soft-fork of the [French DSFR](https://github.com/GouvernementFR/dsfr) at upstream tag `v1.14.4`.

## Relationship to the French State

This project is **not** affiliated with, endorsed by, or controlled by:
- The Service d'Information du Gouvernement (SIG)
- Any French ministry, administration, or public body
- The Government of the French Republic

## What was removed

The original DSFR is governed by both the MIT license (for source code) and a separate [conditions générales d'utilisation](https://github.com/GouvernementFR/dsfr/blob/main/doc/legal/cgu.md) (CGU) covering the State brand. To avoid any appropriation of the Marque de l'État — which is punishable by civil and criminal sanctions under French law — this fork strips:

- The **Marianne** font family (excluded from upstream's MIT license)
- The **Spectral** secondary font family
- All **République Française**, **Liberté Égalité Fraternité**, and tricolor visual markers
- Sample links to `*.gouv.fr` ministry domains
- The `etalab-2.0` license link in default footers

## What was substituted

- Fonts → system-ui / ui-serif CSS stacks (no font files shipped)
- Icons → [Radix Icons](https://www.radix-ui.com/icons) (MIT-licensed by WorkOS), with a generic placeholder for unmapped icons
- Color palette → [Radix Colors](https://www.radix-ui.com/colors) (MIT-licensed)
- Brand header/footer content → configurable placeholders

## What was kept

- All component HTML structure and CSS class names (`fr-*` prefix)
- The MIT license on the underlying source code (preserved verbatim from upstream)
- Component behavior and JavaScript APIs

## Source code license

This fork inherits the MIT license from upstream DSFR. See `LICENSE.md`.
