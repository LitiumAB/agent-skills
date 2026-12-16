# Blocks on the React Accelerator

The single source for adding a block to the React Accelerator: definitions, fragment, registration, component and test. A block styles itself with the website's design tokens (theme colours, fonts, corners, spacing), so it follows whichever theme the website uses. For the design fields and themes themselves, read `references/react-accelerator/themes-and-design-fields.md`; for page templates that hold blocks, `references/react-accelerator/page-templates.md`.

**Reference blocks:** the layout kit. `components/blocks/HeadingBlock.tsx` is the smallest token-driven block, `components/blocks/CardBlock.tsx` and `components/blocks/SectionBlock.tsx` show colours and child blocks. `BannerBlock`, `ProductsBlock`, `ProductsAndBannerBlock` and the navigation blocks predate the design tokens; copy the layout kit.

## Names

A block template id gives every other name. Worked example, template id `Testimonial`:

| What | Name | Where |
|---|---|---|
| Block template id | `Testimonial` | `litium-definitions/blocks/fieldTemplates/<Id>.yaml` |
| GraphQL type and `__typename` | `TestimonialBlock` | the schema, `possibleTypes.json` |
| Fragment | `fragment TestimonialBlock on TestimonialBlock` | `operations/fragments/blocks/` |
| Component and `Components` key | `TestimonialBlock` | `components/blocks/<Id>Block.tsx`, `services/blockService.server.ts` |
| Field ids | `TestimonialQuote`, `TestimonialAuthor` | `litium-definitions/blocks/fields/<FieldId>.yaml` |
| Field in GraphQL | `testimonialQuote` (camelCase of the field id) | `fields { ... }` of the fragment |

Field ids are global across all block templates. Give a new block's fields their own prefix: the `Layout` prefix belongs to the layout kit, and `litium-definitions/blocks/layoutDefinitions.test.ts` checks every `Layout*` field.

## Add a block

Work through the steps in order; each ends on its done condition.

### 1. Field definitions

Add one file per new field in `litium-definitions/blocks/fields/`, top-level key `blockFields:`. Copy the closest kit field:

| Field kind | Copy | `type` |
|---|---|---|
| Plain text | `LayoutHeadingText.yaml` | `Text` (`multiCulture: true`) |
| Rich text | `LayoutRichText.yaml` | `Editor` |
| Image | `LayoutImage.yaml` | `MediaPointerImage` |
| Link | `LayoutCardLink.yaml` | `Link` |
| Fixed choice (alignment, style) | `LayoutTextAlign.yaml` | `TextOption` (`option.items[]` of `name` and `value`) |
| Design token (colour, size, corners) | `LayoutBackground.yaml` | `DesignValue` (see `themes-and-design-fields.md`, "Design value fields on blocks") |

Every `name` and `description` has both `en-US` and `sv-SE`. Quote any text that contains `#`.

**Done when:** each field the component reads has a file whose `id` matches its file name, with `en-US` and `sv-SE` names.

### 2. Block template and where it may sit

1. Add `litium-definitions/blocks/fieldTemplates/<Id>.yaml` (top-level `blockTemplates:`), copying `Heading.yaml` for a leaf block or `Card.yaml` for a block with children. Set `id`, `name` (`en-US`, `sv-SE`), `category` (`Content` for content, `Layout` for containers; files in `litium-definitions/blocks/categories/`), `icon`, and the field groups `General` (`_name`), `Settings` and `_design` (design value fields go in `_design`, the reserved Design tab).
2. A leaf block keeps `childBlocks: combination: IncludeSelected` with no `selections`.
3. Add `- id: <Id>` to the `childBlocks.selections` of every parent that may hold it: `Section.yaml` and `Card.yaml` for a content block. A block placed directly on a page goes into the page template's `blockContainers` instead (`litium-definitions/websites/fieldTemplates/Landing.yaml`, see `page-templates.md`).
4. The definition tests pin the allow-lists. When you change `Section.yaml`, `Card.yaml`, `Columns.yaml`, `Landing.yaml` or `Article.yaml`, update the expected lists in `litium-definitions/blocks/layoutDefinitions.test.ts` in the same change.

**Done when:** the template file exists, every intended parent lists the id, and `npx jest litium-definitions/blocks/layoutDefinitions.test.ts` passes.

### 3. Fragment

1. Write `fragment <Id>Block on <Id>Block { systemId fields { ... } }`, one entry per field the component reads. Design value fields spread `...DesignValue` (`{ value name cssValue }`); option fields ask for `{ value }`.
2. Put it either in `operations/fragments/blocks/layout.ts` inside `LAYOUT_BLOCKS_FRAGMENT` (already registered), or in a new file under `operations/fragments/blocks/` whose constant you add to `createFragmentRegistry(...)` in `services/apollo-client.ts`.
3. Spread it where the block can appear, mirroring step 2: in `ContentBlocks` in `layout.ts` for a content block inside Section and Card, in a parent's `children { }` for one parent only, or in `AllBlockTypes` in `operations/fragments/blocks/allBlockTypes.ts` for a block placed directly on a page. The query depth follows the allow-lists (Section > Columns > Card > content); a deeper allow-list needs a deeper fragment.
4. `operations/fragments/blocks/layout.test.ts` pins the children each kit fragment asks for. Update its expected lists when you add the block to `ContentBlocks` or a kit `children { }`.

**Done when:** every allow-list from step 2 has a matching spread, and `npx jest operations/fragments/blocks/layout.test.ts` passes.

### 4. Import the definitions

The platform must know the block template before the schema has its type. Import the definitions as `themes-and-design-fields.md`, "Import and export", describes (design fields first when the block uses a design field that is new). When the block uses a new design field or token, first check the CLI's design support there: an older CLI exits without an error and skips `litium-definitions/design/` without a message, so without design support run `node scripts/import-design-definitions.mjs` first.

The import goes to the platform in `.env.local` (`RUNTIME_LITIUM_SERVER_URL`) and needs a backoffice user with the Design settings permission. Without one, ask the developer for it. When you can't ask, register the block by hand (step 5), finish the other steps, and end your reply with these two commands, in this order, with the URL from `.env.local` filled in. They work with every CLI version: the script imports the design fields and themes, the CLI the rest.

```bash
node scripts/import-design-definitions.mjs --litium <url> -u <user> -p <password> --insecure
litium-storefront definition import --litium <url> -u <user> -p <password> -f './litium-definitions/**.yaml' --insecure
```

**Done when:** the import reports no error and the block appears in the page editor's block picker under its category.

### 5. Register the block

Run:

```bash
npm run generate-block-components
```

Right after an import the schema can lack the new type for a few seconds; run it again when your block is missing. It runs `generate-possible-types` (refreshes `possibleTypes.json` from the platform's schema), then rewrites `services/blockService.server.ts` so every block type in the schema is imported and listed in `Components`, and writes a stub `components/blocks/<Type>.tsx` for each type that has no component yet. It needs the platform running with the definitions imported and `RUNTIME_LITIUM_SERVER_URL` in `.env.local`.

Then review the diff with `git diff --ignore-cr-at-eol services/blockService.server.ts` (older accelerator versions store the file with CRLF line endings, so a plain diff shows every line):

- `services/blockService.server.ts` has `import 'server-only';` and `import React from 'react';`. Older accelerator versions drop them when they regenerate the file; add them back when they are missing.
- Keep the stub and the registration of your block only: delete every other new stub, remove every import and `Components` entry you didn't add, and restore every one the generator removed. The generator registers exactly the block types in the platform's schema. It adds types the storefront doesn't render as blocks: blocks of another accelerator on the same platform, or `SecondaryNavigationLinkBlock`, which `components/navigation/Navigation.tsx` renders directly (it has a component, so it gets no stub, only the registration). It drops types the schema lacks, for example after a partial import.
- Run `npm run format` so the regenerated file matches Prettier.

When the platform's schema doesn't have the block yet (the definitions aren't imported, or no platform is set up), write the same lines by hand: add `<Id>Block` to the `IBlock`, `IBlockItem` and `ITemplateInfo` lists in `possibleTypes.json`, each list in alphabetical order as the generator writes it (a test checks the layout), and the import and `Components` entry in `services/blockService.server.ts`. In your reply, give the reason you wrote them by hand.

**Done when:** `possibleTypes.json` lists `<Id>Block` under `IBlock`, `services/blockService.server.ts` imports `components/blocks/<Id>Block` and has the key `<Id>Block` in `Components` (the key equals the GraphQL `__typename`), the file has `import 'server-only';` and `import React from 'react';`, and `git diff --ignore-cr-at-eol services/blockService.server.ts` shows every type that was in `Components` before still there and only your block added.

### 6. Component

Replace the stub `components/blocks/<Id>Block.tsx` with a Server Component (no `'use client'` unless it needs browser state):

- `interface <Id>BlockProps extends Block { fields: { ... } }` from `models/block`, typing design value fields as `DesignValue[]` (`models/design`) and option fields as `TextOption[]` (`models/option`).
- `export default function <Id>Block(props: <Id>BlockProps)`; return `<></>` when a required field is empty.
- Style it with design tokens by the rules in "Design tokens in a component" below.
- Add `data-testid="block-<kebab-id>"` on the root for Jest. Production builds strip `data-testid`, so Playwright specs use roles and text.
- Import `Link` from `components/Link`, never `next/link` (ESLint enforces it). Imports are absolute from the repo root (`models/...`, `services/...`, `components/...`).
- A block with children follows "Blocks with child blocks" below.

```tsx
import clsx from 'clsx';
import { Block } from 'models/block';
import { DesignValue } from 'models/design';
import {
  backgroundToken,
  blockColors,
  BlockStyle,
  designCss,
  headingSizeClassOf,
  paddingClass,
} from './layout/tokens';

interface TestimonialBlockProps extends Block {
  fields: {
    testimonialQuote?: string;
    testimonialAuthor?: string;
    testimonialBackground?: DesignValue[];
  };
}

export default function TestimonialBlock(props: TestimonialBlockProps) {
  const { fields } = props;
  if (!fields.testimonialQuote) {
    return <></>;
  }
  // The editor's colour, else Surface; blockColors pairs it with its on- text colour.
  const colors = blockColors(
    backgroundToken(fields.testimonialBackground) ?? { token: 'surface' },
    undefined
  );
  const style: BlockStyle = {
    ...colors.style,
    '--card-padding': designCss('BrandPadding', 'm'),
    '--heading-size': designCss('BrandHeadingSize', 'm'),
  };
  return (
    <figure
      className={clsx(
        'rounded-brand font-body m-0',
        paddingClass,
        colors.className
      )}
      style={style}
      data-testid="block-testimonial"
    >
      <blockquote className={clsx('font-heading m-0', headingSizeClassOf('m'))}>
        {fields.testimonialQuote}
      </blockquote>
      {fields.testimonialAuthor && (
        <figcaption className="mt-4">{fields.testimonialAuthor}</figcaption>
      )}
    </figure>
  );
}
```

**Done when:** the component reads every field of its fragment, renders nothing for an empty required field, and the hard-coded colour grep in the final checklist prints nothing.

### 7. Jest test

Add `components/blocks/<Id>Block.test.tsx` next to the component, with Testing Library, following `HeadingBlock.test.tsx` (leaf) or `CardBlock.test.tsx` (with children):

- Build the props as the Storefront API returns them: `{ __typename: '<Id>Block', systemId: '1', fields }`, design values as `[{ value, name, cssValue }]`.
- Assert what renders (role, text), the token classes, and the CSS variables in `style` (`element.style.getPropertyValue('--block-bg')` gives `var(--brand-colors-primary, #111827)`).
- Cover the edges: empty required field renders nothing, an unknown option value falls back, `inherit` and an empty design value fall back to the default token, a removed token uses the API's `cssValue`.
- A block that renders children mocks `services/blockService.server` as `CardBlock.test.tsx` does.

**Done when:** `npx jest components/blocks/<Id>Block.test.tsx` passes, and fails when you swap a token class for a fixed colour.

### 8. Design docs

Run `npm run design:generate`. The token map (`design/token-map.md`, `design/token-map.json`) lists every element each token styles, so a new component that uses tokens leaves it out of date, and a unit test fails until it is regenerated. Commit the regenerated files with the block.

**Done when:** `npm run test:ci` passes. It runs every test, including the pinned allow-lists and the token map.

## Design tokens in a component

Colours, fonts, corners, spacing and sizes come from the website's design. The platform writes one CSS variable per token (`--{design field in kebab case}-{token}`, see `themes-and-design-fields.md`); a block reads them through the brand classes or the helpers in `components/blocks/layout/tokens.ts`.

**Fixed styling: brand classes** (defined in `styles/theme.css`, with the Standard theme as fallback):

| Token | CSS variable | Class |
|---|---|---|
| `BrandColors.surface` | `--brand-colors-surface` | `bg-brand-surface` |
| `BrandColors.on-surface` | `--brand-colors-on-surface` | `text-on-brand-surface` |
| `BrandColors.primary` / `.secondary` / `.accent` | `--brand-colors-primary` ... | `bg-brand-primary`, `text-brand-primary` ... |
| `BrandColors.on-primary` / `.on-secondary` / `.on-accent` | `--brand-colors-on-primary` ... | `text-on-brand-primary` ... |
| `BrandColors.text` | `--brand-colors-text` | `text-brand-text` |
| `BrandCorners.theme` | `--brand-corners-theme` | `rounded-brand` |
| `BrandFonts.heading` / `.body` | `--brand-fonts-heading` / `--brand-fonts-body` | `font-heading` / `font-body` |
| image overlay (no token) | none | `bg-brand-overlay`, `text-on-brand-overlay` |

Pair every background with its `on-` text colour: `bg-brand-primary text-on-brand-primary`.

**Editor-chosen tokens: helpers** from `components/blocks/layout/tokens.ts`. The block sets a CSS custom property in `style`, and a fixed class reads it:

| Helper | Use |
|---|---|
| `blockColors(background, textColor)` | `{ className, style }` for a background and text colour field: sets `--block-bg` and `--block-fg` (the background's `on-` colour, or the chosen text colour), read by `bg-(--block-bg)` and `text-(color:--block-fg)`. Takes `backgroundToken(field)` |
| `chosenToken(field, fallbackToken, ignore?)` | The token a design value field holds, or the fallback when it is empty or `inherit` |
| `designCss(designField, token, cssValue)` | `var(--<field>-<token>, <fallback>)` for a `style` value: the API's `cssValue`, then the Standard value |
| `optionValue(option, allowed, fallback)` | A `TextOption` value when it is in `allowed`, else the fallback |
| Class constants and maps | `paddingClass` (`p-(--card-padding)`), `gapClass`, `sectionSpacingClass`, `cornersClass`, `textSizeClass`, `headingSizeClassOf(token)`, `alignmentClass`, `textAlignClass`, `buttonStyleClass` |

Example (from `HeadingBlock`): `const size = chosenToken(fields.layoutHeadingSize, 'm')`, then `style={{ '--heading-size': designCss('BrandHeadingSize', size.token, size.cssValue) }}` with `className={headingSizeClassOf(size.token)}`.

**Rules:**

- Write every class string in full. Tailwind finds classes by scanning the source, so map values to classes with a `Record<string, string>` as `tokens.ts` does; a class built by concatenation (`` `p-${size}` ``) never gets generated.
- Pass every option value through `optionValue` with a fallback, and every design value through `chosenToken` or `backgroundToken`, so unknown values, `inherit`, an empty field and a removed token still render.
- Colour values live in the design: `designDefaults` in `tokens.ts` and the fallbacks in `styles/theme.css` are the only colour literals in the styling path.
- Legacy classes that ignore the theme, do not use: `bg-primary`, `bg-secondary`, `text-hyperlink`, `--text-h1` to `--text-h6`, Tailwind palette colours (`bg-gray-100`, `text-slate-500`), and the deprecated variables in `styles/brand-aliases.css` (`--brand-primary`, `--brand-radius`).

## Layout blocks: Section, Columns, Card

Editors build pages from layout blocks; a new content block usually sits inside them.

| Block | Component | Template | Allowed children |
|---|---|---|---|
| Section | `components/blocks/SectionBlock.tsx` | `litium-definitions/blocks/fieldTemplates/Section.yaml` | Columns, Card, Heading, Text, Image, Button, Products |
| Columns | `components/blocks/ColumnsBlock.tsx` | `litium-definitions/blocks/fieldTemplates/Columns.yaml` | Card |
| Card | `components/blocks/CardBlock.tsx` | `litium-definitions/blocks/fieldTemplates/Card.yaml` | Heading, Text, Image, Button |
| Heading, Text, Image, Button | `HeadingBlock.tsx`, `TextBlock.tsx`, `ImageBlock.tsx`, `ButtonBlock.tsx` | `Heading.yaml`, `Text.yaml`, `Image.yaml`, `Button.yaml` | none |

- A page area holds Sections (`AllBlockTypes` spreads `...SectionBlock`); everything else nests under a Section, at most Section > Columns > Card > content.
- Nesting is an allow-list in the template YAML (`childBlocks.selections`), mirrored by the fragments. Change both together, with their tests (steps 2 and 3).
- A Section sets the background, text colour, spacing (`BrandSpacing`) and content width (`BrandPageWidth`); Columns sets the split and gap (`BrandGap`); Card sets style, background, text colour and padding (`BrandPadding`). A child set to Inherit shows its parent's colours.

### Blocks with child blocks

- Render children with `components/blocks/layout/LayoutChildren.tsx`: `<LayoutChildren blocks={children} priority={priority} alignment={alignment} parentBlockSystemId={props.systemId} />`.
- Place `LayoutChildren` directly inside the block's own element. It gives each child a `<section data-litium-block-id data-litium-parent-block-id>` wrapper as a direct child of that element; the page editor relies on this structure to select, add, move and delete nested blocks, so add no wrapper elements between the parent element and `LayoutChildren`.
- Each child receives `nested: true` and `parentAlignment`. A child type without a component renders a hidden wrapper.
- Top-level blocks render through `components/blocks/BlockContainer.tsx`, which adds the `data-litium-block-id` wrapper itself.

## Final checklist

Run from the accelerator root; each line must hold:

- [ ] `npm run test:ci` passes (every test, including the block's own, the pinned allow-lists and the token map).
- [ ] `npm run lint` and `npm run prettier` report no errors (`npm run format` fixes formatting).
- [ ] `npm run build` succeeds.
- [ ] The hard-coded colour grep prints nothing:

  ```bash
  grep -nE "#[0-9a-fA-F]{3,8}\b|rgba?\(|hsla?\(|\b(bg|text|border)-(primary|secondary|hyperlink|white|black|(slate|gray|zinc|neutral|stone|red|orange|amber|yellow|lime|green|emerald|teal|cyan|sky|blue|indigo|violet|purple|fuchsia|pink|rose)-[0-9]+)\b|--brand-(primary|secondary|accent|surface|radius)\b" components/blocks/<Id>Block.tsx
  ```

- [ ] `services/blockService.server.ts` has `import 'server-only';`, `import React from 'react';`, the import of the block and its `Components` key.
- [ ] The definitions are imported, or your reply ends with the two import commands of step 4.
- [ ] On a running site (`npm run dev` and `npm run proxy`, open `https://localhost:3001`), the block added in the page editor renders, and switching the website's theme changes its colours.
