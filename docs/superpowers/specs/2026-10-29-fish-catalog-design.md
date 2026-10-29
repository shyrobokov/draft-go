# Draft & Go: Fish and Snacks Catalog Design

## Goal

Update the published Draft & Go catalog by removing both Slush products and adding a presentation-focused fish and seafood-snack category. The new products must use the shop's real photographs, show no prices, and work in Russian, Romanian, and Ukrainian.

## Scope

- Remove `Slush Căpșună` and `Slush Mojito` from the catalog data and rendered product grid.
- Add a filter tab and catalog group named `Рыба и снеки` / `Pește și gustări` / `Риба та снеки`.
- Add seven product cards:
  - Taran / `Тарань`
  - Vobla / `Вобла`
  - Roach / `Плотва`
  - Salted tuna strips / `Солёная стружка тунца`
  - Spicy tuna strips / `Острая стружка тунца`
  - Dried squid rings / `Сушёные кольца кальмара`
  - Salted cod / `Солёная треска`
- Keep all existing beverage products and prices unchanged.

## Product Images

Use the seven supplied photographs as the source of truth for product shape, color, and portion:

- `2026-10-29 09.19.28.jpg`: taran
- `2026-10-29 09.19.15.jpg`: vobla
- `2026-10-29 09.19.11.jpg`: roach
- `2026-10-29 09.19.24.jpg`: salted tuna strips
- `2026-10-29 09.19.02.jpg`: spicy tuna strips
- `2026-10-29 09.19.20.jpg`: dried squid rings
- `2026-10-29 09.19.07.jpg`: salted cod

Each image will be retouched into a consistent product photograph:

- Remove the paper napkin, planter, storage boxes, walls, and countertop clutter.
- Preserve the real product's appearance; do not invent packaging, garnish, or a different quantity.
- Place the product on a dark rustic wood or slate serving surface that matches the site's vintage bar style.
- Use warm, controlled light and restrained shadows so the product remains clear and appetizing.
- Export optimized web images with a consistent aspect ratio for stable card layout.

## Catalog Interaction

The existing filter bar gains a `fish` category. Selecting it displays only the seven fish and snack cards. Selecting `All` includes them alongside existing beverages.

The group heading and filter label change with the site's existing language selector. Product names and short descriptions also change between Russian, Romanian, and Ukrainian.

## Card Presentation

Fish cards reuse the existing product-card structure and visual rhythm. They contain:

- Retouched product photograph.
- Product family label.
- Localized product name.
- One short localized description.
- No price, currency, volume, placeholder price, or availability badge.

The absence of a price must not leave an empty price row or excessive blank space.

## Responsive Behavior

The new category follows the current catalog grid breakpoints. Images use a fixed aspect ratio and `object-fit: cover` so cards remain aligned on desktop and mobile without cropping out the product.

## Verification

- Confirm both Slush cards are absent in all languages and filters.
- Confirm all seven new products render under `All` and the new fish filter.
- Confirm no fish card shows a price or empty price container.
- Confirm all labels, names, and descriptions switch correctly between RU, RO, and UA.
- Confirm each retouched image loads and the product remains recognizable.
- Check desktop and mobile layouts for clipping, overflow, and uneven card heights.

## Deployment

Implement on branch `codex/fish-catalog`, verify locally, commit the finished changes, and push the branch. Merge or deploy only after the local result has been reviewed.
