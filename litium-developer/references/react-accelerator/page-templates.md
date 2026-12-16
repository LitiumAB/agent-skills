# Page templates on the React Accelerator

A page template defines the block areas of a page type; editors fill them with Sections in the page editor. A new page template needs a definition in YAML and a Next.js route named after its GraphQL type. For product and category templates and the routing background, read `references/react-accelerator/template-routing.md`; for the blocks inside, `references/react-accelerator/blocks.md`.

## How a page template reaches React

- **Definition:** `litium-definitions/websites/fieldTemplates/<Id>.yaml`, top-level `websiteTemplates:`, `type: Page`. Each entry in `blockContainers` is a block area: its `id` (`Main`) becomes the camelCase field under `blocks` in GraphQL (`blocks { main { ... } }`), and its `childBlocks.selections` lists the blocks an editor may add there.
- **Route:** `proxy.ts` asks the platform which template the URL uses and rewrites the request to the folder named after the GraphQL type: template `Landing` → type `LandingPage` → `app/(content)/(StickyHeader)/LandingPage/[[...slug]]/page.tsx`. The route group (`(StickyHeader)`, `(plain)`, `(noNavigation)`) only picks the layout.
- **Rendering:** the page queries its areas with `...AllBlockTypes` and renders each with `components/blocks/BlockContainer.tsx`.

`Landing.yaml` (one area) and `Article.yaml` (areas `Top` and `Content`, rendered from `blocks.top` and `blocks.content`) are the references.

## Add a page template

### 1. Definition

Add `litium-definitions/websites/fieldTemplates/<Id>.yaml`, copying `Landing.yaml`:

```yaml
websiteTemplates:
  - blockContainers:
      - id: Main
        childBlocks:
          combination: IncludeSelected
          selections:
            - id: Section
            - id: Banner
            - id: Products
    settings:
      indexThePage: true
    type: Page
    fieldGroups:
      - id: Settings
        name:
          en-US: Settings
          sv-SE: Inställningar
        fields:
          - id: _name
          - id: _url
        administration:
          collapsed: false
        storefront:
          visible: false
    id: Campaign
    name:
      en-US: Campaign page
      sv-SE: Kampanjsida
```

List `Section` in every area that editors compose from layout blocks; Columns, Cards and content blocks nest under it.

**Done when:** the file has `type: Page`, an `id`, `en-US` and `sv-SE` names, and every area lists `Section`.

### 2. Route

Copy `app/(content)/(StickyHeader)/LandingPage/[[...slug]]/page.tsx` to `app/(content)/(StickyHeader)/<Id>Page/[[...slug]]/page.tsx` (or under `(plain)` or `(noNavigation)` for another layout), then:

- Rename the query (`query Get<Id>Page`) and its type condition to `... on <Id>Page`.
- Ask for each area: `blocks { main { ...AllBlockTypes } }`, one entry per `blockContainers` id in camelCase.
- Render each area with `<BlockContainer priority blocks={content.blocks.main} />` (`priority` preloads the images of the area's first blocks).
- Keep `generateMetadata` with `createMetadata(content.metadata)` and the `...Metadata` spread.

**Done when:** the folder name equals the GraphQL type `<Id>Page` and every area of the YAML has a query entry and a `BlockContainer`.

### 3. Import and schema types

1. Import the whole folder (`-f './litium-definitions/**.yaml'`) as `references/react-accelerator/themes-and-design-fields.md`, "Import and export", describes, not the new template file alone: the CLI resolves a template's block references only within the files of the same import, so `<Id>.yaml` alone fails with "Reference for block field template types [Section] that not exists in definition". When the change includes design fields or themes, first check the CLI's design support there: an older CLI skips `litium-definitions/design/` without a message, so without design support run `node scripts/import-design-definitions.mjs` first.

   The import needs a backoffice user with the Design settings permission. Without one, ask the developer for it. When you can't ask, end your reply with these two commands, in this order, with the URL from `.env.local` (`RUNTIME_LITIUM_SERVER_URL`) filled in. They work with every CLI version:

   ```bash
   node scripts/import-design-definitions.mjs --litium <url> -u <user> -p <password> --insecure
   litium-storefront definition import --litium <url> -u <user> -p <password> -f './litium-definitions/**.yaml' --insecure
   ```
2. Run `npm run generate-possible-types` so `possibleTypes.json` knows `<Id>Page`. Right after the import the schema can lack the new type for a few seconds; run it again when `<Id>Page` is missing. When the definitions aren't imported yet, add `<Id>Page` by hand to every list in `possibleTypes.json` that holds the other page types, in alphabetical order as the generator writes it (a test checks the layout).

**Done when:** `possibleTypes.json` lists `<Id>Page` and `npm run build` succeeds, and the definitions are imported or your reply ends with the two import commands above.

### 4. Create and compose a page

1. In the backoffice, create a page with the new template and publish it.
2. In the page editor, add a Section to an area, then Columns, Cards and content blocks (Heading, Text, Image, Button) inside it. Section > Columns > Card > content is the deepest nesting the accelerator queries.
3. Set backgrounds, spacing and padding from the design tokens in each block's Design tab.

The editor selects, adds, moves and deletes blocks in place through the `data-litium-block-id` and `data-litium-parent-block-id` attributes that `BlockContainer` and `LayoutChildren` render; keep them when you change these components. `components/blocks/LiveEditing.tsx` (wrapped around every page in `app/layout.tsx`) revalidates the page on each edit.

**Done when:** the page opens through the proxy (`npm run dev` and `npm run proxy`, then `https://localhost:3001/<page url>`) without a 404 and shows the composed Sections.

## Checks

- [ ] `npm run test:ci`, `npm run lint` and `npm run build` succeed.
- [ ] When a block area of `Landing.yaml` or `Article.yaml` changed, the expected lists in `litium-definitions/blocks/layoutDefinitions.test.ts` match and `npx jest litium-definitions/blocks/layoutDefinitions.test.ts` passes.
- [ ] A page with the template renders through the proxy, and a block added in the page editor appears without a reload of the editor.
