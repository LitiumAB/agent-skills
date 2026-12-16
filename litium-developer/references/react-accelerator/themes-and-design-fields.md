# Themes and design fields on the React Accelerator

A **design field** is a named set of tokens of one type (the brand colours, the corner radii, the fonts). A **theme** gives every token of the design fields a value (the accelerator ships `Standard` and `Elegant`). A website uses a theme's values, and the platform turns them into one stylesheet with a CSS variable per token, which the storefront's blocks read. Changing a theme or a token value in the backoffice restyles the site without a code change.

To use tokens in a block component, read `references/react-accelerator/blocks.md`, "Design tokens in a component".

## Where they are defined

`litium-definitions/design/designFields.yaml` (top-level `designFields:`) and `litium-definitions/design/themes.yaml` (top-level `themes:`), imported to the platform like the other definitions ("Import and export" below).

```yaml
designFields:
- id: BrandColors
  type: Color            # Color, Size, Radius, Font or Option
  name:
    en-US: Brand colours
    sv-SE: Varumärkesfärger
  tokens:
  - id: primary
    name:
      en-US: Primary
      sv-SE: Primär
    description:
      en-US: "Main brand colour, for example of a hero section and primary buttons."
      sv-SE: "Varumärkets huvudfärg, till exempel för en toppsektion och primära knappar."
    defaultValue: "#111827"
  contrastPairs:         # Color only: text token / background token pairs
  - foreground: on-primary
    background: primary
```

```yaml
themes:
- id: Standard
  name:
    en-US: Standard
    sv-SE: Standard
  designFields:
  - designField: BrandColors
    values:
      primary: "#111827"
      on-primary: "#FFFFFF"
```

- Colours are quoted hex strings; `Size` and `Radius` values are numbers in pixels (`16`, not `"16px"`).
- A `Font` field lists its fonts (`fonts:` of `key`, `name`, `cssValue`, for example `cssValue: "var(--font-inter)"`); its token values are font keys. The font variables come from `next/font/google` in `app/layout.tsx`.
- An `Option` field has tokens without values (`ButtonStyle`, `ButtonSize`); a block maps the token to fixed classes.

## Design fields of the accelerator

| Design field | Type | Tokens |
|---|---|---|
| `BrandColors` | Color | `surface`, `primary`, `secondary`, `accent`, `text`, `on-surface`, `on-primary`, `on-secondary`, `on-accent` |
| `BrandSpacing` (Section spacing) | Size | `none`, `s`, `m`, `l`, `xl` |
| `BrandPadding` (Card padding) | Size | `none`, `s`, `m`, `l` |
| `BrandGap` (Column gap) | Size | `none`, `s`, `m`, `l` |
| `BrandHeadingSize` | Size | `display`, `xl`, `l`, `m`, `s` |
| `BrandTextSize` | Size | `s`, `m`, `l` |
| `BrandCorners` | Radius | `theme`, `none`, `s`, `m`, `l` |
| `BrandFonts` | Font | `heading`, `body` |
| `BrandPageWidth` | Size | `text`, `wide`, `full` (edge to edge; its value is unused) |
| `ButtonStyle` | Option | `primary`, `secondary`, `outline`, `text` |
| `ButtonSize` | Option | `s`, `m`, `l` |

Read `designFields.yaml` for the default values.

## How a token reaches a block

1. **Naming rule.** The platform names each variable `--{design field id in kebab case}-{token id}`: `BrandColors.primary` → `--brand-colors-primary`, `BrandColors.on-surface` → `--brand-colors-on-surface`, `BrandCorners.theme` → `--brand-corners-theme`. `cssVariableName` and `toKebab` in `services/designService.ts` implement it.
2. **Stylesheet.** `services/websiteService.server.ts` queries the website's `design { stylesheet { url hash } theme { id name } }` (model `WebsiteDesign` in `models/design.ts`). `app/layout.tsx` links the stylesheet. Its URL is relative (`/design/{website}.{hash}.css`); the `litium-storefront proxy` or the Litium Cloud front passes it to the platform. The hash changes when a value changes.
3. **Tailwind.** `styles/theme.css` maps the brand variables to utilities in its `@theme` block (`--color-brand-primary: var(--brand-colors-primary, #111827)` gives `bg-brand-primary`), each with the Standard value as fallback.
4. **Blocks read variables, not design fields.** No query fetches the design fields; a block reads a token's variable by the naming rule, so a token added in the backoffice works in a design value field without a code change.

## Add a token to a design field

1. Add the token to the field's `tokens:` in `designFields.yaml`: `id` (kebab case), `name` and `description` in `en-US` and `sv-SE`, `defaultValue` (none for `Option`).
2. Add a value for it to every theme in `themes.yaml`; `Standard` holds the token's `defaultValue`.
3. A new background colour gets an `on-<token>` text colour token too, and a `contrastPairs` entry `{ foreground: on-<token>, background: <token> }`; `blockColors` pairs a background with its `on-` token.
4. To offer it in a block field, add it to that field's `allowedTokens` (an empty list already allows every token; see "Design value fields on blocks").
5. For a brand class (`bg-brand-<token>`), add `--color-brand-<token>: var(--brand-colors-<token>, <Standard value>)` to the `@theme` block in `styles/theme.css`, and the Standard value to `designDefaults` in `components/blocks/layout/tokens.ts`.
6. Import the design definitions: first "Check the CLI's design support" (an older CLI skips them without a message), then follow "With the CLI" or "Without CLI design support".

**Done when:** `npx jest litium-definitions/blocks/layoutDefinitions.test.ts components/blocks/layout/tokens.test.ts` passes (they check that every theme has a value for every token, that `Standard` holds the defaults and that `designDefaults` matches `Standard`), and after the import the token shows in the backoffice design settings.

## Add a design field

1. Add an entry to `designFields.yaml`: `id` (PascalCase, unique), `type` (`Color`, `Size`, `Radius`, `Font` or `Option`), `name` in `en-US` and `sv-SE`, and its `tokens`.
2. For any type but `Option`, add `- designField: <id>` with a value per token to every theme in `themes.yaml`.
3. Read it in components by the naming rule: `designCss('<id>', token, cssValue)` from `components/blocks/layout/tokens.ts` gives `var(--<id-kebab>-<token>, <fallback>)` for a `style` value.
4. Import the design definitions, design fields before the block fields that refer to them: first "Check the CLI's design support" (an older CLI skips them without a message), then follow "With the CLI" or "Without CLI design support".

**Done when:** the definition tests above pass and the new variables appear in the website's stylesheet (`/design/{website}.{hash}.css`) after the import.

## Add a theme

1. Add an entry to `themes.yaml`: `id`, `name` in `en-US` and `sv-SE`, and under `designFields` one `- designField: <id>` per design field with a value for every token (`Option` fields need none).
2. Check contrast: in the new theme, every pair in the `contrastPairs` of `BrandColors` in `designFields.yaml` (`text` on `surface`, `on-primary` on `primary`, `primary` and `secondary` on `surface`, and the rest) reaches a WCAG ratio of 4.5. `components/design-system/contrast.test.ts` checks it. A dark surface needs light `text`, `on-surface`, `primary` and `secondary` colours.
3. Add the theme to every test that lists the shipped themes: `grep -rlnE "'Elegant'|\"Elegant\"" --include='*.test.ts' --include='*.test.tsx' --exclude-dir=node_modules .` finds them (`layoutDefinitions.test.ts`, `scripts/design-definitions.test.ts` and `components/design-system/gallery/themePreviews.test.ts`, among others).
4. Import the design definitions: first "Check the CLI's design support" (an older CLI skips them without a message), then follow "With the CLI" or "Without CLI design support". Without a backoffice user, follow "Hand the import to the developer".
5. Pick the theme for the website in the backoffice.

A re-import replaces the design field or theme with the same id; a website that uses the theme keeps its current values until it is updated from the theme in the backoffice.

**Done when:** `npm run test:ci` passes (a token-map or `components.md` test that fails means run `npm run design:generate`), and a website set to the theme shows its colours and fonts.

## Design value fields on blocks

A block field of type `DesignValue` lets the editor pick a token of one design field:

```yaml
blockFields:
- id: LayoutBackground
  type: DesignValue
  name:
    en-US: Background
    sv-SE: Bakgrund
  description:
    en-US: "Colour from the website design."
    sv-SE: "Färg från webbplatsens design."
  settings:
    multiCulture: false
  option:
    designField: BrandColors
    allowedTokens:      # [] allows every token of the design field
    - surface
    - primary
    allowInherit: true  # Inherit: take the value of the block around it
```

- `defaultToken: <token>` gives an empty value a meaning when `allowInherit: false` (`LayoutButtonStyle.yaml`).
- Copy `LayoutBackground.yaml` for the full `settings` block, and put the field in the template's `_design` group.
- The Storefront API returns `[{ value name cssValue }]`: `value` is the token id or `inherit`; `cssValue` is the token's CSS value, or the value of the token the platform falls back to when the chosen token was removed. The fragment spreads `...DesignValue` (defined in `operations/fragments/blocks/layout.ts`).
- In the component, `chosenToken`, `backgroundToken`, `designCss` and `blockColors` turn it into CSS (`blocks.md`, "Design tokens in a component").

## Import and export

### Check the CLI's design support

The `litium-storefront` CLI (dotnet tool `Litium.Storefront.Cli`, update with `dotnet tool update -g Litium.Storefront.Cli`) imports and exports design fields and themes in its newer versions. Check the installed one against a platform that has design fields (for example after the accelerator's design was imported once):

```bash
litium-storefront definition export --litium <url> -u <user> -p <password> -o <empty folder> [--insecure]
```

A `design/` folder in the output means the CLI supports design: use "With the CLI". Without one, use "Without CLI design support".

Older CLI versions (2.2.0 and earlier) skip the design files without a message: `definition import` exits without an error, imports the other definitions and leaves out everything in `litium-definitions/design/`. A successful exit doesn't show that the design was imported; check the installed CLI before its first design import.

### With the CLI

```bash
litium-storefront definition import --litium <url> -u <user> -p <password> -f './litium-definitions/**.yaml' [--insecure]
```

- One import covers everything: the CLI imports design fields first, then themes, then the other definitions, because themes and `DesignValue` block fields refer to design fields by id.
- The user needs the **Design settings** permission. Without it the CLI prints "Skipping design field ... The user needs the Design settings permission." and imports the rest.
- The platform's definition import must be version 1.2 for design fields, 1.3 for themes and 1.4 for contrast pairs (the CLI reads it from `/Litium/api/storefront/metadata`). On an older platform it skips what the platform can't read and says so; the accelerator's design needs 1.4.
- `definition export` (`-o <folder>`, `-c` to clean the folder first) writes one file per item: `design/designFields/<id>.yaml` and `design/themes/<id>.yaml`, without the platform's ids and dates. The accelerator keeps its design in the two combined files; both layouts import.

### Without CLI design support

Import the design with the accelerator's script first, then the rest with the CLI:

```bash
node scripts/import-design-definitions.mjs --litium <url> -u <user> -p <password> [--insecure] [-f litium-definitions/design]
litium-storefront definition import --litium <url> -u <user> -p <password> -f './litium-definitions/**.yaml' [--insecure]
```

The script needs `npm ci` first (it reads YAML with a dev dependency), the Design settings permission and definition import 1.4 on the platform.

**Done when:** both imports exit without errors and the backoffice design settings list the design fields and themes.

### Hand the import to the developer

Importing needs a backoffice user with the Design settings permission. Without one, ask the developer for it. When you can't ask, end your reply with these two commands, in this order, with the URL from `.env.local` (`RUNTIME_LITIUM_SERVER_URL`) filled in. They work with every CLI version: the script imports the design fields and themes, the CLI the rest.

```bash
node scripts/import-design-definitions.mjs --litium <url> -u <user> -p <password> --insecure
litium-storefront definition import --litium <url> -u <user> -p <password> -f './litium-definitions/**.yaml' --insecure
```

Drop `--insecure` for a platform with a trusted certificate. After the import, `npm run generate-possible-types` can miss a type for a few seconds while the platform rebuilds its schema; run it again when the new type is missing.
