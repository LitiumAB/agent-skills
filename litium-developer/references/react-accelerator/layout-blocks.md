# Layout blocks (React Accelerator)

The React Accelerator has a kit of layout and content blocks that editors nest to build pages without code: **Section › Columns › Card › content blocks**. Read this before you build a block that sits inside them, or change how they look. For themes and tokens, see `themes-and-design-fields.md`; for a new block end to end, see `create-a-block.md`.

## The kit

| Block template | GraphQL type | Component | Category | Allowed children |
|----------------|--------------|-----------|----------|------------------|
| `Section` | `SectionBlock` | `components/blocks/SectionBlock.tsx` | Layout | Columns, Card, Heading, Text, Image, Button, Products |
| `Columns` | `ColumnsBlock` | `components/blocks/ColumnsBlock.tsx` | Layout | Card |
| `Card` | `CardBlock` | `components/blocks/CardBlock.tsx` | Layout | Heading, Text, Image, Button |
| `Heading` | `HeadingBlock` | `components/blocks/HeadingBlock.tsx` | Content | none |
| `Text` | `TextBlock` | `components/blocks/TextBlock.tsx` | Content | none |
| `Image` | `ImageBlock` | `components/blocks/ImageBlock.tsx` | Content | none |
| `Button` | `ButtonBlock` | `components/blocks/ButtonBlock.tsx` | Content | none |

Each component has a Jest test next to it (`SectionBlock.test.tsx`, ...). Page areas (block containers) of the Landing, Article and Category templates allow `Section`, `Banner` and `Products` at the top level.

## Where things live

| What | Where |
|------|-------|
| Block templates (fields, field groups, allowed children) | `litium-definitions/blocks/fieldTemplates/{Section,Columns,Card,Heading,Text,Image,Button}.yaml` |
| Block fields | `litium-definitions/blocks/fields/Layout*.yaml` |
| Block picker categories | `litium-definitions/blocks/categories/{Layout,Content}.yaml` |
| GraphQL fragments | `operations/fragments/blocks/layout.ts` (`LAYOUT_BLOCKS_FRAGMENT`) |
| Design tokens and class maps | `components/blocks/layout/tokens.ts` |
| Child rendering | `components/blocks/layout/LayoutChildren.tsx` |
| Definition checks | `litium-definitions/blocks/layoutDefinitions.test.ts`, `operations/fragments/blocks/layout.test.ts` |

## Fields

Field ids are PascalCase in YAML (`LayoutBackground`) and camelCase in GraphQL and props (`layoutBackground`). Design value fields (type `DesignValue`) pick a token of a design field; option fields (type `TextOption`) map to class maps in `tokens.ts`.

| Block | Settings | Design |
|-------|----------|--------|
| Section | `LayoutBackgroundImage`, `LayoutAlignment` (start, center), `LayoutHideOn` (never, mobile, desktop) | `LayoutBackground`, `LayoutTextColor`, `LayoutSpacing` (BrandSpacing, default m), `LayoutContentWidth` (BrandPageWidth, default wide) |
| Columns | `LayoutSplit` (50-50, 33-67, 67-33, 33-33-33, 25-25-25-25), `LayoutVerticalAlignment`, `LayoutMobileOrder` (stack, stack-reversed) | `LayoutGap` (BrandGap, default m) |
| Card | `LayoutCardStyle` (plain, filled, outlined), `LayoutAlignment`, `LayoutVerticalAlignment`, `LayoutCardLink` | `LayoutBackground`, `LayoutTextColor`, `LayoutPadding` (BrandPadding) |
| Heading | `LayoutHeadingLabel`, `LayoutHeadingText`, `LayoutHeadingLevel` (h1–h4, p), `LayoutTextAlign` | `LayoutHeadingSize` (BrandHeadingSize) |
| Text | `LayoutRichText`, `LayoutTextAlign` | `LayoutTextSize` (BrandTextSize, default m) |
| Image | `LayoutImage`, `LayoutAspectRatio`, `LayoutImageFit`, `LayoutLink` | `LayoutCorners` (BrandCorners) |
| Button | `LayoutButtonLink`, `LayoutButtonOpenInNewTab` | `LayoutButtonStyle`, `LayoutButtonSize`, `LayoutButtonColor` |

Field groups in each template: `General` (`_name`), `Settings` (content and options) and `_design` (only the `DesignValue` fields). Every text an editor writes is `multiCulture: true`. Every field has a `name` and a `description` (help text) in each back office language.

Behaviour worth knowing:

- **Section:** a background image wins over the background colour and adds the `bg-brand-overlay` overlay. `full` content width goes edge to edge; other widths are a maximum width.
- **Card:** a filled card on Inherit uses `surface`. Padding on Inherit is none for a plain card without a background, else m. With a link the whole card is clickable, unless it holds a Button, a linked Image or a Text with a link (a link inside a link fails for keyboard and screen reader users).
- **Inherit:** a block on Inherit sets no value of its own and shows the look of the block around it.

## How children render

A layout block passes its `children` to `LayoutChildren`:

```tsx
<LayoutChildren
  blocks={children}
  priority={priority}
  alignment={alignment}
  parentBlockSystemId={props.systemId}
/>
```

`LayoutChildren`:

- finds each child's component with `getComponent(block.__typename)` from `services/blockService.server.ts`;
- wraps each child in its own `<section data-litium-block-id={systemId} data-litium-parent-block-id={parentId}>`. The page editor's live preview needs these wrappers as direct siblings: do not wrap children in extra elements between the parent and these sections;
- renders a child type without a component as an empty `hidden` section, so the order still matches the live preview;
- passes `{...block, priority, nested: true, parentAlignment: alignment}` to the child. A content block can read `parentAlignment` to follow its parent's alignment.

Each container asks only for the children its template allows: `SectionBlock { children { ...ContentBlocks ...ColumnsBlock ...CardBlock ... } }`, `ColumnsBlock { children { ...CardBlock } }`, `CardBlock { children { ...ContentBlocks } }`. `ContentBlocks` (on `IBlock`) spreads the content block fragments. **The YAML allow-list and the fragment must match**, and two tests check that they do (see below).

## Allow a new block inside Section or Card

1. Add `- id: {Template}` to `childBlocks.selections` of `Section.yaml` and/or `Card.yaml`.
2. Spread its fragment in the parent's `children` selection in `layout.ts`. For a content block allowed in both Section and Card, add it to the `ContentBlocks` fragment.
3. Register the fragment in `createFragmentRegistry(...)` in `services/apollo-client.ts` (fragments from other files resolve through the registry).
4. Update the allow-list tests: `allowedChildren('Section')` / `allowedChildren('Card')` in `litium-definitions/blocks/layoutDefinitions.test.ts`, and `childTypes('SectionBlock')` / `childTypes('CardBlock')` in `operations/fragments/blocks/layout.test.ts`. They fail on purpose until you do.
5. Import the definitions so editors see the block in the picker.

## Styling rules for blocks in the kit

- Read colours, sizes and spacing from tokens (`tokens.ts`, `brand` Tailwind utilities). No hard-coded colours.
- Fill the width you get: `LayoutChildren` makes each child `w-full` (a Button `max-w-full`).
- Leave outer spacing to the parent: Section spacing, Columns gap and Card padding come from tokens.
- An empty block renders `<></>` (the block registry's type does not allow `null`).
- Add a `data-testid="block-{name}"` for unit tests; E2E tests use roles and text, because production builds strip test ids.
