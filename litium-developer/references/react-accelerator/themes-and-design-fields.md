# Themes and design fields (React Accelerator)

How the React Accelerator gets its look from the Litium platform: design fields, themes, the design stylesheet and the design tokens that blocks use. Read this before you style a block, add a colour or size, or change a theme.

## Concepts

| Term | What it is | Where it lives |
|------|-----------|----------------|
| **Design field** | A named set of tokens of one type, for example `BrandColors` (Color) with the tokens `primary`, `surface`, `on-primary` | `litium-definitions/design/designFields.yaml` |
| **Token** | One value of a design field, for example `BrandColors.primary` | inside the design field |
| **Theme** | A set of values for the tokens of the design fields, for example `Standard` or `Elegant` | `litium-definitions/design/themes.yaml` |
| **Website design** | The theme a website uses, with the values an editor changed on the website in the back office | platform data |
| **Design stylesheet** | CSS the platform generates from the website design: one CSS variable per token | served at `/design/{website}.{hash}.css` |
| **Design value field** | A block field of type `DesignValue` that lets an editor pick a token, for example a Section's background | `litium-definitions/blocks/fields/*.yaml` |

Editors change colours, fonts and sizes in the back office. Code never hard-codes them: it reads the token's CSS variable, so a theme change or an editor's change shows without a deploy.

## The design stylesheet and CSS variable names

- `app/layout.tsx` links the stylesheet in `<head>`: `stylesheetUrl(website.design)` from `services/designService.ts`. The URL is relative (`/design/{website}.{hash}.css`); the `litium-storefront` proxy (and Litium Cloud) passes it to the platform. The hash changes when a value changes, so browsers never keep an old stylesheet.
- `proxy.ts` does not route `design/*.css` as a page (see its `matcher`).
- The website query (`services/websiteService.server.ts`) reads `design { stylesheet { url hash } theme { id name } }` on `AcceleratorWebsiteWebsite`.

**Naming rule:** `--{design field id in kebab case}-{token id}`.

| Design field | Token | CSS variable |
|--------------|-------|--------------|
| `BrandColors` | `primary` | `--brand-colors-primary` |
| `BrandColors` | `on-primary` | `--brand-colors-on-primary` |
| `BrandTextSize` | `m` | `--brand-text-size-m` |
| `BrandCorners` | `theme` | `--brand-corners-theme` |
| `BrandFonts` | `heading` | `--brand-fonts-heading` |

Helpers in `services/designService.ts`:

```ts
toKebab('BrandColors');                          // 'brand-colors'
cssVariableName('BrandColors', 'primary');       // '--brand-colors-primary'
tokenCss('BrandColors', 'primary', '#111827');   // 'var(--brand-colors-primary, #111827)'
tokenOf(field);                                  // token id of a DesignValue field, undefined for empty or 'inherit'
INHERIT;                                         // 'inherit'
```

## Design fields in the accelerator

From `litium-definitions/design/designFields.yaml`:

| Design field | Type | Tokens | Used by |
|--------------|------|--------|---------|
| `BrandColors` | Color | `surface`, `primary`, `secondary`, `accent`, `text`, `on-surface`, `on-primary`, `on-secondary`, `on-accent` | backgrounds, text, buttons |
| `BrandSpacing` | Size | `none`, `s`, `m`, `l`, `xl` | space above and below a Section |
| `BrandPadding` | Size | `none`, `s`, `m`, `l` | space inside a Card |
| `BrandGap` | Size | `none`, `s`, `m`, `l` | space between Columns |
| `BrandHeadingSize` | Size | `display`, `xl`, `l`, `m`, `s` | Heading |
| `BrandTextSize` | Size | `s`, `m`, `l` | Text |
| `BrandCorners` | Radius | `theme`, `none`, `s`, `m`, `l` | Image corners; `theme` is the site-wide radius |
| `BrandFonts` | Font | `heading`, `body` | fonts (`inter`, `lora`, `playfair`, `dm-sans`, `source-serif`) |
| `BrandPageWidth` | Size | `text`, `wide`, `full` | Section content width |
| `ButtonStyle` | Option | `primary`, `secondary`, `outline`, `text` | Button |
| `ButtonSize` | Option | `s`, `m`, `l` | Button |

Every colour has an `on-` partner (`on-primary` is the text colour on `primary`). `BrandColors` also lists `contrastPairs` (foreground/background) that the back office uses to warn about poor contrast.

A design field in YAML:

```yaml
designFields:
- id: BrandColors
  type: Color
  name:
    en-US: Brand colours
  tokens:
  - id: surface
    name:
      en-US: Surface
    description:
      en-US: "Light background of filled cards and quiet sections."
    defaultValue: "#F5F5F4"
  # more tokens...
  contrastPairs:
  - foreground: on-primary
    background: primary
```

Size and radius values are numbers (pixels): `defaultValue: 16`. A Font field lists the fonts it offers under `fonts:` (`key`, `name`, `cssValue: "var(--font-inter)"`); the fonts themselves are loaded with `next/font` in `app/layout.tsx` as CSS variables (`--font-inter`, `--font-lora`, ...). Add a font in both places.

A theme in YAML (`themes.yaml`):

```yaml
themes:
- id: Standard
  name:
    en-US: Standard
  designFields:
  - designField: BrandColors
    values:
      surface: "#F5F5F4"
      primary: "#111827"
      on-primary: "#FFFFFF"
  - designField: BrandSpacing
    values:
      none: 0
      s: 16
      m: 32
```

## Using tokens in code

There are two ways, and both read the stylesheet's CSS variables with a fallback.

### 1. Tailwind theme utilities (fixed tokens)

`styles/theme.css` maps brand tokens into Tailwind's `@theme`, with the Standard values as fallbacks:

```css
--color-brand-primary: var(--brand-colors-primary, #111827);
--color-on-brand-primary: var(--brand-colors-on-primary, #ffffff);
--font-heading: var(--brand-fonts-heading, var(--font-inter, var(--font-sans)));
--radius-brand: var(--brand-corners-theme, 0.5rem);
```

So these classes follow the theme: `bg-brand-primary`, `text-on-brand-primary`, `bg-brand-surface`, `text-brand-text`, `bg-brand-accent`, `font-heading`, `font-body`, `rounded-brand`. Use them when the colour is fixed by the design of the component (a quote mark in the accent colour, a card in the surface colour).

The older site tokens in the same file (`--color-primary`, `--text-color-primary`, ...) are not theme tokens. Do not use them in new blocks.

### 2. Token chosen by the editor (design value fields)

When an editor picks the token (a block's background, text size, padding), use the helpers in `components/blocks/layout/tokens.ts`. The block sets a small inline CSS custom property, and a fixed Tailwind class reads it:

```tsx
import { chosenToken, designCss, BlockStyle, textSizeClass } from './layout/tokens';

const size = chosenToken(fields.layoutTextSize, 'm');           // token, or 'm' when empty or Inherit
const style: BlockStyle = {
  '--text-size': designCss('BrandTextSize', size.token, size.cssValue),
};
// style['--text-size'] === 'var(--brand-text-size-m, 16px)'

<div className={textSizeClass} style={style} />                  // textSizeClass = 'text-(length:--text-size)'
```

| Helper | Returns |
|--------|---------|
| `designCss(field, token, cssValue?)` | `var(--{field}-{token}, fallback)`. The fallback is the API's `cssValue`, then the Standard value in `designDefaults`. |
| `chosenToken(field, fallbackToken, ignore?)` | `{ token, cssValue }`: the selected token, or the fallback token when the field is empty or set to Inherit |
| `backgroundToken(field)` | the background token, or `undefined` for Inherit, empty or `none` |
| `blockColors(background, textColor)` | `{ className, style }` that set `--block-bg` and `--block-fg` (the `on-` colour of the background; a chosen text colour wins) |
| `onColorCss(background)` | the `on-` text colour of a background token |
| `optionValue(option, allowed, fallback)` | the selected option value when it is allowed, else the fallback (unknown values never produce a missing class) |

Fixed classes that read the custom properties: `backgroundClass` (`bg-(--block-bg)`), `textColorClass` (`text-(color:--block-fg)`), `sectionSpacingClass`, `contentWidthClass`, `gapClass`, `paddingClass`, `cornersClass`, `textSizeClass`, `headingSizeClassOf(token)`, `buttonStyleClass`.

**Why a fixed class and an inline variable:** Tailwind only generates classes it finds written out in the source. A class like `bg-(--block-bg)` is always there; the variable carries the token. A token an editor adds to a design field later works without a code change.

### Inherit

A design value field with `allowInherit: true` can hold the value `inherit`. The block then sets no value of its own and shows the look of the block around it (a Card on Inherit shows its Section's background). Fields with `allowInherit: false` have a `defaultToken` instead. `tokenOf` and `chosenToken` treat `inherit` as "no token".

### Fallbacks and removed tokens

`designCss` always gives a fallback, so a block keeps a sensible look when:

- the website has no design (no stylesheet): the Standard value from `designDefaults` applies;
- a token was removed from the design field after an editor chose it: the stylesheet no longer has the variable, and the `cssValue` the Storefront API returned (or the Standard value) applies.

Never render `var(--x)` without a fallback for a token, and never hard-code a hex colour in a block.

## Design value block fields

A block field that lets the editor pick a token (`litium-definitions/blocks/fields/LayoutBackground.yaml`):

```yaml
blockFields:
- id: LayoutBackground
  type: DesignValue
  name:
    en-US: Background
  settings:
    multiCulture: false
    storefront:
      visible: true
      searchable: false
  option:
    designField: BrandColors
    allowedTokens:        # empty list = every token of the design field
    - surface
    - primary
    - secondary
    - accent
    allowInherit: true
```

- `allowInherit: false` with `defaultToken: m` gives a default instead of Inherit (`LayoutTextSize`, `LayoutSpacing`).
- `contrastWith: LayoutBackground` on a text colour field lets the back office warn about poor contrast (`LayoutTextColor`).
- In GraphQL, a design value field is a list of `DesignValueDefinition`. Query it with the `DesignValue` fragment from `operations/fragments/blocks/layout.ts`: `layoutBackground { ...DesignValue }` (`value name cssValue`). The TypeScript type is `DesignValue[]` from `models/design`.

## Import and export themes and design fields

Design fields and themes are definitions, like field templates, and are moved between environments with the Storefront CLI (`litium-storefront`, the `Litium.Storefront.Cli` dotnet tool).

```bash
# Import every definition, design fields and themes included
litium-storefront definition import --litium https://my-site.example.com -u <user> -p <password> -f "./litium-definitions/**/*.yaml"

# Export the definitions of an environment (for example after editors changed a theme)
litium-storefront definition export --litium https://my-site.example.com -u <user> -p <password> -o ./litium-definitions
```

- Import order is handled by the CLI: design fields first, then themes, then the rest. A theme and a `DesignValue` block field refer to a design field by id, so the design field must exist first.
- Export writes one file per design field in `design/designFields/{id}.yaml` and one per theme in `design/themes/{id}.yaml`. Import reads any YAML file with a `designFields:` or `themes:` key, so both the accelerator's combined files and exported files work.
- The user needs the **Design settings** permission. Without it the CLI skips design fields and themes with a message and imports the rest.
- A platform version without design support skips them with a message. Contrast pairs are skipped on a platform that does not support them.
- A re-import replaces a design field or theme with the same id. Websites keep their own values until an editor updates the website from the theme.
- Design import and export need a Storefront CLI release that supports them. With an older CLI, the accelerator's `scripts/import-design-definitions.mjs` imports `litium-definitions/design` (run it before `definition import`): `node scripts/import-design-definitions.mjs --litium <url> -u <user> -p <password>`.

## Recipes

### Add a colour to the brand colours

1. Add the token (and its `on-` partner) to `BrandColors` in `designFields.yaml`, with a `defaultValue`. Add a contrast pair.
2. Add the values to every theme in `themes.yaml`.
3. Optional: add it to `allowedTokens` of the block fields that should offer it (`LayoutBackground`), and to `designDefaults` in `tokens.ts` so it has a fallback without a stylesheet.
4. Optional, for fixed use in code: add `--color-brand-{token}` to `styles/theme.css`.
5. Import the definitions, then in the back office update the website from its theme (or set the value on the website).

### Add a theme

Copy a theme in `themes.yaml`, give it a new `id` and `name`, and change its values. Import, then pick the theme on the website in the back office. No code change is needed.

### Restyle a block for every theme

Change the block's token choice or class, not a colour value: for example `bg-brand-surface` instead of `bg-brand-primary`. Check the block under two themes (the accelerator ships `Standard` and `Elegant`).

## Checklist for themed code

- No hex, `rgb()` or Tailwind palette colours (`bg-gray-100`, `text-indigo-600`) in a block. Use `brand` utilities or token helpers.
- Every background brings its `on-` text colour (`blockColors` does this).
- Every `var()` for a token has a fallback (`designCss`, `tokenCss` with a fallback, or the `@theme` mapping).
- Unknown option values fall back (`optionValue`).
- A Jest test asserts the CSS variable, for example `expect(el.style.getPropertyValue('--text-size')).toBe('var(--brand-text-size-m, 16px)')`.
