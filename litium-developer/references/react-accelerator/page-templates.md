# Page templates from sections (React Accelerator)

How to make a page template that editors fill with blocks (Sections and the layout kit), on the React Accelerator. For the routing rules behind templates, see `template-routing.md`; for the blocks, see `layout-blocks.md`.

## How a block page works

1. The page template definition (YAML) has one or more **block containers** (page areas), each with the blocks it allows.
2. Editors add blocks to the areas in the back office (for example a Section with Columns and Cards).
3. `proxy.ts` asks the platform which template a URL uses and rewrites the request to `/{GraphQL type}/{path}` (for the Landing template: `/LandingPage/...`), which renders `app/(content)/{layout group}/{GraphQL type}/[[...slug]]/page.tsx`.
4. The page queries its areas (`blocks { main { ...AllBlockTypes } }`) and renders each with `BlockContainer`.

## The Landing page as the model

Definition: `litium-definitions/websites/fieldTemplates/Landing.yaml`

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
    id: Landing
    name:
      en-US: Landing page
      sv-SE: Landningssida
```

Route: `app/(content)/(StickyHeader)/LandingPage/[[...slug]]/page.tsx`

```tsx
import { gql } from '@apollo/client';
import BlockContainer from 'components/blocks/BlockContainer';
import { Metadata } from 'next';
import { queryServer } from 'services/dataService.server';
import { createMetadata } from 'services/metadataService.server';

export default async function Page(props: { params: Promise<any> }) {
  const params = await props.params;
  const content = await getContent({ params });
  return (
    <BlockContainer priority blocks={content.blocks.main} className="mb-4" />
  );
}

export async function generateMetadata(props: {
  params: Promise<any>;
}): Promise<Metadata> {
  const params = await props.params;
  const content = await getContent({ params });
  return createMetadata(content.metadata);
}

async function getContent({ params }: { params: any }) {
  return (
    await queryServer({ query: GET_CONTENT, url: params.slug?.join('/') ?? '/' })
  ).content;
}

const GET_CONTENT = gql`
  query GetLandingPage {
    content {
      ... on LandingPage {
        ...Metadata
        id
        blocks {
          main {
            ...AllBlockTypes
          }
        }
      }
    }
  }
`;
```

- Block container id `Main` becomes `blocks.main` in GraphQL (camelCase).
- `BlockContainer` (`components/blocks/BlockContainer.tsx`) wraps each block in `<section data-litium-block-id ...>` for the page editor's live preview, marks the first blocks `priority` (images preload) and gives a Section no bottom margin (Sections bring their own spacing).
- `AllBlockTypes` (`operations/fragments/blocks/allBlockTypes.ts`) spreads `BannerBlock`, `ProductsBlock` and `SectionBlock`; the Section fragment brings the whole kit below it.
- The route group only picks the layout: `(StickyHeader)` (header and footer), `(plain)`, `(noNavigation)`.

Other templates with Section areas: `Article.yaml` (areas `Top` and `Content`) and the product `Category.yaml` (area `Top`).

## Create a page template

Example: a **Campaign** page with a top area for a hero Section and a main area.

1. **Definition** `litium-definitions/websites/fieldTemplates/Campaign.yaml`: copy `Landing.yaml`, set `id: Campaign`, the names, and the block containers:

   ```yaml
   - blockContainers:
       - id: Hero
         childBlocks:
           combination: IncludeSelected
           selections:
             - id: Section
       - id: Main
         childBlocks:
           combination: IncludeSelected
           selections:
             - id: Section
             - id: Products
   ```

   Add page fields (for example `_name`, `_url`, an introduction) to `fieldGroups`.

2. **Import** the definitions (`litium-storefront definition import ...`). The Storefront schema now has a `CampaignPage` type with `blocks { hero main }`.

3. **Route** `app/(content)/(StickyHeader)/CampaignPage/[[...slug]]/page.tsx`: copy the Landing page, query `... on CampaignPage { ...Metadata id blocks { hero { ...AllBlockTypes } main { ...AllBlockTypes } } }` and render one `BlockContainer` per area:

   ```tsx
   <>
     <BlockContainer priority blocks={content.blocks.hero} />
     <BlockContainer blocks={content.blocks.main} className="mb-4" />
   </>
   ```

   Only the first area gets `priority`.

4. **Types:** run `npm run generate-possible-types` (or `npm run generate-block-components`) so `possibleTypes.json` knows the new page type.

5. **Check:** create a page with the template in the back office, add a Section with Columns and Cards in each area, and open it through the proxy. The page editor's live preview should select blocks in both areas.

The folder name must be the GraphQL type name (`{TemplateId}Page` for pages). A wrong name gives the 404 template.

## Build a page from sections with AI

Pages are content, not code: an agent builds the template and the blocks, and editors (or an import) fill them. Good prompts:

> Create a Campaign page template for the React Accelerator with a Hero area that allows only Section and a Main area that allows Section and Products. Add the definition, the route and the query.

> Allow our Testimonial block in the Main area of the Landing page.

Keep the layout in Sections, Columns and Cards so the theme styles the whole page. Avoid page templates that hard-code layout or colours in the route component.
