# Create a block (React Accelerator)

End-to-end steps to add a new block type that editors can place on pages, styled with the website's theme. Worked example: a **Testimonial** block (quote, name, role, background colour) that editors can place in a Section or a Card.

Read first: `themes-and-design-fields.md` (tokens) and `layout-blocks.md` (where blocks nest). Naming: block template `{Name}` → GraphQL type `{Name}Block` → component `components/blocks/{Name}Block.tsx`.

## What you produce

| Part | File |
|------|------|
| Block fields | `litium-definitions/blocks/fields/{Name}{Field}.yaml` (reuse existing `Layout*` fields where they fit) |
| Block template | `litium-definitions/blocks/fieldTemplates/{Name}.yaml` |
| Allow-list | `childBlocks.selections` of the parent template (Section, Card) or of a page template's block container |
| GraphQL fragment | `operations/fragments/blocks/{name}.ts` |
| Fragment wiring | parent's `children` selection (`layout.ts`) or `allBlockTypes.ts`, and `createFragmentRegistry` in `services/apollo-client.ts` |
| Component | `components/blocks/{Name}Block.tsx` |
| Registration | `services/blockService.server.ts`, via `npm run generate-block-components` |
| Jest test | `components/blocks/{Name}Block.test.tsx` |

## Steps

### 1. Block fields

New fields get the block's name as prefix (`TestimonialQuote`), so they do not mix with the kit's `Layout*` fields. Reuse the kit's design fields instead of making new ones: `LayoutBackground`, `LayoutTextColor`, `LayoutTextAlign`.

```yaml
# litium-definitions/blocks/fields/TestimonialQuote.yaml
blockFields:
- id: TestimonialQuote
  type: MultirowText
  name:
    en-US: Quote
    sv-SE: Citat
  description:
    en-US: "What the customer said, without quotation marks."
    sv-SE: "Vad kunden sa, utan citattecken."
  settings:
    multiCulture: true
    administration:
      columns: false
      filter: false
      readonly: false
    storefront:
      visible: true
      searchable: false
```

`TestimonialAuthor` and `TestimonialRole` are the same with `type: Text`. Every text an editor writes is `multiCulture: true`. Give every field a `name` and a `description` in each back office language. Quote any YAML text that contains `#`.

Common field types: `Text`, `MultirowText`, `Editor` (rich text), `Link`, `MediaPointerImage`, `Boolean`, `Int`, `Decimal`, `TextOption` (options), `DesignValue` (a token of a design field), `Pointer`.

### 2. Block template

```yaml
# litium-definitions/blocks/fieldTemplates/Testimonial.yaml
blockTemplates:
- category: Content
  icon:
    style: fas
    id: fa-quote-left
  childBlocks:
    combination: IncludeSelected      # no selections: no child blocks
  type: Block
  fieldGroups:
  - id: General
    name:
      en-US: General
      sv-SE: Allmänt
    fields:
    - id: _name
    administration:
      collapsed: false
    storefront:
      visible: false
  - id: Settings
    name:
      en-US: Settings
      sv-SE: Inställningar
    fields:
    - id: TestimonialQuote
    - id: TestimonialAuthor
    - id: TestimonialRole
    - id: LayoutTextAlign
    administration:
      collapsed: false
    storefront:
      visible: false
  - id: _design                        # design values only
    name:
      en-US: Design
      sv-SE: Design
    fields:
    - id: LayoutBackground
    - id: LayoutTextColor
    administration:
      collapsed: false
    storefront:
      visible: false
  id: Testimonial
  name:
    en-US: Testimonial
    sv-SE: Omdöme
```

`category` is a block picker category: `Layout`, `Content` or `Pages` (`litium-definitions/blocks/categories/`). `icon` is a Font Awesome icon.

### 3. Allow it where editors need it

Add `- id: Testimonial` to `childBlocks.selections` of `Section.yaml` and `Card.yaml` (or to a page template's block container to allow it at the top level, see `page-templates.md`). A block that no template allows never shows in the block picker.

### 4. Import the definitions

```bash
litium-storefront definition import --litium https://my-site.example.com -u <user> -p <password> -f "./litium-definitions/**/*.yaml"
```

After the import the platform's Storefront GraphQL schema has `TestimonialBlock` with `fields { testimonialQuote testimonialAuthor testimonialRole layoutTextAlign layoutBackground layoutTextColor }`.

### 5. Register the component with the generator

```bash
npm run generate-block-components
```

It needs `RUNTIME_LITIUM_SERVER_URL` in `.env.local` and the platform running. It:

- refreshes `possibleTypes.json` from the platform schema (so Apollo knows `TestimonialBlock` is an `IBlock`);
- rewrites `services/blockService.server.ts` with every block type of the platform, sorted, keeping `import 'server-only'`;
- adds a placeholder component in `components/blocks/` for each block type that has none yet (here `TestimonialBlock.tsx`). It never overwrites an existing component.

Check `git status` afterwards. The platform can have block types the accelerator does not build (in the demo data, for example `BrandBlock`, `ProductBlock`, `SliderBlock`, `VideoBlock`): the generator adds placeholders for those too. A placeholder only renders its type name. Keep them, or build them; if you delete one, remove its import and map entry from `blockService.server.ts` as well.

Without a platform at hand, add the component to `blockService.server.ts` by hand (an import and an entry in `Components`) and the type to `IBlock` in `possibleTypes.json`; run the generator later to check.

### 6. Fragment

```ts
// operations/fragments/blocks/testimonial.ts
import { gql } from '@apollo/client';

export const TESTIMONIAL_BLOCK_FRAGMENT = gql`
  fragment TestimonialBlock on TestimonialBlock {
    systemId
    fields {
      testimonialQuote
      testimonialAuthor
      testimonialRole
      layoutTextAlign {
        value
      }
      layoutBackground {
        ...DesignValue
      }
      layoutTextColor {
        ...DesignValue
      }
    }
  }
`;
```

Wire it up:

- **Inside Section and Card:** add `...TestimonialBlock` to the `ContentBlocks` fragment in `operations/fragments/blocks/layout.ts` (or only to one parent's `children` selection).
- **At the top level of a page area:** add `...TestimonialBlock` to `AllBlockTypes` in `operations/fragments/blocks/allBlockTypes.ts`.
- **Always:** add `TESTIMONIAL_BLOCK_FRAGMENT` to `createFragmentRegistry(...)` in `services/apollo-client.ts` (and import it). Named fragments from other files resolve through this registry, on the server and in the browser.

The `DesignValue` fragment (`value name cssValue`) is defined in `layout.ts`.

### 7. Component

Replace the placeholder:

```tsx
// components/blocks/TestimonialBlock.tsx
import clsx from 'clsx';
import { Block } from 'models/block';
import { DesignValue } from 'models/design';
import { TextOption } from 'models/option';
import {
  backgroundToken,
  blockColors,
  optionValue,
  textAlignClass,
} from './layout/tokens';

interface TestimonialBlockProps extends Block {
  fields: {
    testimonialQuote?: string;
    testimonialAuthor?: string;
    testimonialRole?: string;
    layoutTextAlign?: TextOption[];
    layoutBackground?: DesignValue[];
    layoutTextColor?: DesignValue[];
  };
}

/**
 * A customer quote with the person's name and role. Colours come from the
 * website's design: a background brings its `on-` text colour, and on
 * Inherit the block shows the colours of the block around it.
 */
export default function TestimonialBlock({ fields }: TestimonialBlockProps) {
  if (!fields.testimonialQuote) {
    return <></>;
  }
  const background = backgroundToken(fields.layoutBackground);
  const colors = blockColors(background, fields.layoutTextColor);
  const align = optionValue(fields.layoutTextAlign, textAlignClass, 'inherit');

  return (
    <figure
      className={clsx(
        'flex flex-col gap-4',
        background && 'rounded-brand p-6',
        colors.className,
        textAlignClass[align]
      )}
      style={colors.style}
      data-testid="block-testimonial"
    >
      <blockquote className="font-heading text-xl leading-snug">
        <p>&ldquo;{fields.testimonialQuote}&rdquo;</p>
      </blockquote>
      {fields.testimonialAuthor && (
        <figcaption className="font-body text-sm">
          <span className="font-semibold">{fields.testimonialAuthor}</span>
          {fields.testimonialRole && (
            <span className="block opacity-80">{fields.testimonialRole}</span>
          )}
        </figcaption>
      )}
    </figure>
  );
}
```

Rules:

- Colours, fonts and corners come from the theme: `blockColors`, `font-heading`, `font-body`, `rounded-brand`. No hex values or Tailwind palette colours.
- An empty block returns `<></>`, not `null`: the block registry's type (`(props) => JSX.Element | Promise<JSX.Element>`) does not allow `null`.
- Block components are Server Components by default. Put interactivity in a small client component (`'use client'`) that the block renders.
- Pass `priority` to `next/image` images when the block is at the top of the page.
- Rich text (`Editor` fields) goes through `HtmlText` and `sanitizeHtml`, as `TextBlock.tsx` does.

### 8. Jest test

```tsx
// components/blocks/TestimonialBlock.test.tsx
import { render, screen } from '@testing-library/react';
import TestimonialBlock from './TestimonialBlock';

const renderTestimonial = (fields: Record<string, unknown>) =>
  render(
    <TestimonialBlock
      __typename="TestimonialBlock"
      systemId="testimonial-1"
      fields={fields}
    />
  );

describe('TestimonialBlock', () => {
  test('shows the quote, the name and the role', () => {
    renderTestimonial({
      testimonialQuote: 'Fast delivery and great coffee.',
      testimonialAuthor: 'Alex Doe',
      testimonialRole: 'Café owner',
    });
    expect(screen.getByText(/Fast delivery and great coffee\./)).toBeInTheDocument();
    expect(screen.getByText('Alex Doe')).toBeInTheDocument();
  });

  test('a background uses the theme token and its on- text colour', () => {
    renderTestimonial({
      testimonialQuote: 'Great',
      layoutBackground: [{ value: 'primary', cssValue: '#123456' }],
    });
    const block = screen.getByTestId('block-testimonial');
    expect(block).toHaveClass('bg-(--block-bg)', 'text-(color:--block-fg)');
    expect(block.style.getPropertyValue('--block-bg')).toBe(
      'var(--brand-colors-primary, #123456)'
    );
    expect(block.style.getPropertyValue('--block-fg')).toBe(
      'var(--brand-colors-on-primary, #FFFFFF)'
    );
  });

  test('a removed token falls back to the Standard value', () => {
    renderTestimonial({ testimonialQuote: 'Great', layoutBackground: [{ value: 'surface' }] });
    expect(
      screen.getByTestId('block-testimonial').style.getPropertyValue('--block-bg')
    ).toBe('var(--brand-colors-surface, #F5F5F4)');
  });

  test('Inherit sets no colours of its own', () => {
    renderTestimonial({ testimonialQuote: 'Great', layoutBackground: [{ value: 'inherit' }] });
    expect(screen.getByTestId('block-testimonial')).not.toHaveClass('bg-(--block-bg)');
  });
});
```

A block that imports `services/blockService.server.ts` (directly or through `LayoutChildren`) needs `jest.mock('server-only', () => ({}));` at the top of its test.

### 9. Update the allow-list tests

If you allowed the block inside Section or Card, two tests fail on purpose until you add it:

- `litium-definitions/blocks/layoutDefinitions.test.ts`: `allowedChildren('Section')` and `allowedChildren('Card')`;
- `operations/fragments/blocks/layout.test.ts`: `childTypes('SectionBlock')` and `childTypes('CardBlock')`.

### 10. Check

```bash
npm run lint
npm run prettier
npx jest components/blocks operations litium-definitions
npm run build
```

Then on a test site (`npm run dev` and `npm run proxy`): add the block to a page in a Section, set a background, and check:

1. the block renders with the theme's colours and fonts;
2. switching the website to another theme (for example `Elegant`) changes the block's colours and fonts without a code change;
3. a block on Inherit shows the Section's background.

## Prompt example

> Create a testimonial block for the React Accelerator using the theme's colours: a quote, the person's name and role, and a background colour from the brand colours. Editors should be able to put it in a Section or a Card. Include the definitions, the fragment, the component and a Jest test.

The agent should follow the steps above and finish with lint, Jest and a build passing.
