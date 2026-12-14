---
name: litium-developer
description: "Help Litium partner developers build, configure, and deploy e-commerce sites and backoffice UI extensions. Use for React Accelerator (Next.js, GraphQL, blocks, layout blocks, themes, design tokens, page templates, cart, checkout, wishlist), MVC Accelerator (.NET Razor views, controllers, view models, client builds), local setup, Litium Cloud deployment, data modelling and product fields, Litium Admin, Storefront GraphQL, Connect, and Extension Management APIs, or forum.litium.com solutions. Covers @litiumab/platform-extension-sdk extensions in React, Vue, Angular, or Vanilla: scaffolding, extension.manifest.json, window.litiumExtension, sub-path routing, IIFE/Vite builds, testing, installation, and deployment. Triggers: build Litium site, create Litium project, product field, block, theme, design token, page template, accelerator, Litium API, wishlist, cart, placeOrder, custom field, backoffice extension, platform-extension-sdk, UI extension, panel, or settings page extension."
---

# Litium Developer

## Overview

Partner developers building on Litium platform use this skill for implementation guidance. This skill delegates to the `litium-cloud-cli` skill for cloud deployment and to `litium-cloud-migration` for moving a site from Litium legacy cloud to Serverless Cloud. For all other Litium topics — including React Accelerator, MVC, data modelling, and APIs — it loads reference files on demand.

Always read `references/partner-guidance.md` first before helping modify Litium platform files.

## Delegation

For this area, delegate entirely to the named skill — do not duplicate its content here:

| Topic | Skill to use |
|-------|-------------|
| Litium Serverless Cloud operations: deploy, environments, apps and YAML manifests, artifacts, secrets, access control, backups and restore, custom domains, CI/CD with service principals | `litium-cloud-cli` |
| Migrate an existing site from Litium legacy cloud (Windows/IIS, Web Deploy) to Serverless Cloud: assessment, Linux-ready code changes, test environment from legacy backups, pipeline conversion, rehearsal and go-live runbook, `MIGRATION.md` | `litium-cloud-migration` |

## Reference map

Read these files **only** when the user's task requires that area:

| Reference file | Load when the user asks about |
|----------------|-------------------------------|
| `references/partner-guidance.md` | what partners can/cannot modify, correct extension patterns, internal API disclaimer, protected projects, NuGet feeds, Elasticsearch index separation |
| `references/setup-empty-project.md` | set up bare Litium, empty project, install bare platform, download Litium locally, `litemptyweb` template |
| `references/setup-mvc-accelerator.md` | install MVC Accelerator locally, `litmvcacc` template, yarn build, deploy accelerator in back office |
| `references/setup-react-accelerator.md` | install React Accelerator locally, `litreactacc` template, storefront proxy, `.env.local`, headless accelerator |
| `references/setup-troubleshooting.md` | setup error, local environment issue, install fails, SQL connection, certificate, port conflict, package restore |
| `references/mvc-accelerator.md` | MVC development, .NET controller, Razor view, view model, webpack client build, MVC + React component, Elasticsearch MVC |
| `references/data-modelling.md` | custom field types, create field type, field template, folder template, product template, multi-field, field not in template, `FieldTypeMetadataBase` |
| `references/cart-and-wishlist.md` | cart, checkout, order, wishlist, `addVariantToCart`, `createCheckoutSession`, `placeOrder`, `CartContext`, `BuyButton`, payment widget |
| `references/apis.md` | Admin Web API, Storefront GraphQL API, Connect ERP API, Payment API, Shipment API, Extension Management API, OpenAPI spec |
| `references/forum-api.md` | search forum.litium.com, community solution, Discourse API, find forum post |
| `references/react-accelerator/overview.md` | React Accelerator development, Next.js architecture, server vs. client components, GraphQL patterns, component conventions, testing |
| `references/react-accelerator/template-routing.md` | create page/product/category/block template, proxy routing, `[[...slug]]` catch-all, template naming conventions |
| `references/react-accelerator/code-patterns.md` | React Accelerator code patterns, `queryServer`, `mutateClient`, service layers, fragments, Apollo Client usage |
| `references/react-accelerator/project-structure.md` | React Accelerator directory layout, `app/`, `components/`, `services/`, `operations/` folders |
| `references/react-accelerator/graphql-sdl.md` | fetch Storefront GraphQL SDL, schema download, `RUNTIME_LITIUM_SERVER_URL`, available operations |
| `references/react-accelerator/themes-and-design-fields.md` | theme, design field, design token, brand colours, fonts, `--brand-colors-*` CSS variables, design stylesheet, `DesignValue` field, Inherit, `tokens.ts`, `theme.css`, import or export themes with the Storefront CLI |
| `references/react-accelerator/layout-blocks.md` | layout blocks, Section, Columns, Card, Heading, Text, Image, Button blocks, nested blocks, `LayoutChildren`, allowed child blocks, `layout.ts` fragments |
| `references/react-accelerator/create-a-block.md` | create a new block end to end: block definition YAML, fields, fragment, component, registration with `npm run generate-block-components`, Jest test, themed block |
| `references/react-accelerator/page-templates.md` | page template with block areas, block containers, page built from sections, `BlockContainer`, new page route, Landing page |
| `references/extension/cli-commands.md` | scaffold new extension, `create` command, `add` command, `dev` command, `@litiumab/platform-extension-sdk` CLI |
| `references/extension/manifest-reference.md` | `extension.manifest.json` fields, targets, `common.web-component`, `admin.menu-item`, `admin.settings-page`, `api.proxy`, `customElementTag`, `bundleUrl` |
| `references/extension/bridge-api.md` | `window.litiumExtension`, `navigate()`, `replaceUrl()`, `showNotification()`, `getContext()`, `on()`, `off()`, `routeChanged`, `contextChanged` |
| `references/extension/framework-patterns.md` | Custom Element entry point, React extension, Vue extension, Angular extension, Vanilla extension, panel component, Admin Web API requests |
| `references/extension/routing.md` | sub-path routing, MemoryRouter, `createMemoryHistory`, MemoryLocationStrategy, `sub-path` attribute, `routeChanged`, deep link |
| `references/extension/testing.md` | unit testing extensions, mock `window.litiumExtension`, Vitest, Jest, `@testing-library/react`, `@vue/test-utils` |
| `references/extension/deployment.md` | install extension, enable extension, Extension Management API, `bundleUrl`, HTTPS, CDN, Settings > Extensions, IIFE bundle |

## Documentation search priority

1. **Primary**: https://docs.litium.dev/ — always try first for official docs. When the `litium-docs` MCP server is connected (the Litium Claude Code plugin adds it, or add `https://docs.litium.dev/mcp` yourself), search the docs with it.
2. **Community**: https://forum.litium.com/ — for real-world solutions; load `references/forum-api.md` to search programmatically.

## Quick-start routing

**Step 0 (always):** Read `references/partner-guidance.md` first to understand what partners can/cannot modify.

- **"How do I work on the React storefront?"** → read `references/react-accelerator/overview.md` first, then load specific references as needed (template-routing, code-patterns, etc.).
- **"How do I deploy/manage Litium Cloud environments?"** → delegate to `litium-cloud-cli`.
- **"How do we move our site from legacy cloud to Serverless Cloud?"** → delegate to `litium-cloud-migration`.
- **"How do I set up Litium locally?"** → load the matching setup reference (empty / MVC / React).
- **"Create a block / a themed block for the React Accelerator"** → read `references/react-accelerator/create-a-block.md`, with `themes-and-design-fields.md` for colours and sizes and `layout-blocks.md` when it goes in a Section or Card.
- **"Change the theme, colours, fonts or design fields"** → load `references/react-accelerator/themes-and-design-fields.md`.
- **"Make a page template from sections"** → load `references/react-accelerator/page-templates.md`.
- **"How do I add cart or wishlist functionality?"** → load `references/cart-and-wishlist.md`.
- **"How do I create a custom field type or field template?"** → load `references/data-modelling.md`.
- **"How do I call the Admin Web API or a Connect API?"** → load `references/apis.md`.
- **"How do I build a backoffice UI extension?"** → read `references/extension/cli-commands.md` first, then load specific references as needed (framework-patterns, bridge-api, routing, etc.).
- **"How do I add a panel or settings page to an extension?"** → load `references/extension/cli-commands.md` (always use the CLI — never create files manually).
- **"How do I navigate or show notifications in an extension?"** → load `references/extension/bridge-api.md`.

## Backoffice UI Extension Architecture

Extensions are **Web Components (Custom Elements)** loaded as IIFE bundles. They run in complete isolation from the Angular 20 admin host — React, Vue, Angular, or Vanilla JavaScript all work. The host communicates with extensions exclusively through `window.litiumExtension`.

```
┌───────────────────────────────────────────────────────────┐
│  Litium Admin (Angular 20 host)                           │
│                                                           │
│  ┌─────────────────────────────┐                         │
│  │  <litium-ext-my-widget>     │  ← Custom Element       │
│  │                             │    (your extension)     │
│  │  ┌─────────────────────┐   │                         │
│  │  │   Your framework    │   │                         │
│  │  │   (React / Vue /    │   │                         │
│  │  │    Angular / Vanilla│   │                         │
│  │  └─────────────────────┘   │                         │
│  │            │               │                         │
│  │            ▼               │                         │
│  │  window.litiumExtension     │  ← Bridge API           │
│  └─────────────────────────────┘                         │
│              │                                            │
│  navigate() · showNotification() · getContext()           │
│  on('routeChanged') · on('contextChanged') · off()        │
└───────────────────────────────────────────────────────────┘
```

## Extension Critical Rules

These rules MUST be followed in every extension. Violating them causes runtime failures.

### Always Use the CLI — Never Create Files Manually
When scaffolding a new project, adding a panel, or adding a settings page, **MUST** use the `@litiumab/platform-extension-sdk` CLI (see `references/extension/cli-commands.md`). Do **NOT** manually create component files, manifest entries, or index imports — the CLI handles all three correctly.

Only write code manually _inside_ the generated component files (implementing the UI logic).

### Custom Element Tag Naming
- All tags MUST start with `litium-ext-`
- Pattern: `litium-ext-{extension-id}` for the main element
- Panels: `litium-ext-{extension-id}-panel-{slug}`
- Must match regex: `/^litium-ext-[a-z][a-z0-9-]*$/`

### Guard `customElements.define`
```typescript
if (!customElements.get('litium-ext-my-extension')) {
  customElements.define('litium-ext-my-extension', MyElement);
}
```

### Cleanup Event Subscriptions
Always unsubscribe from `window.litiumExtension.on()` in `disconnectedCallback` / `onUnmounted` / `ngOnDestroy`. Failing to do so causes memory leaks.

### Never Call `navigate()` Inside a `routeChanged` Handler
Creates an infinite loop. Only call `navigate()` in response to user actions.

### Use Memory-Based Routing
Extensions must NOT call `history.pushState` directly. Use `MemoryRouter` (React), `createMemoryHistory` (Vue), or `MemoryLocationStrategy` (Angular).

### NPM Registry Configuration
```ini
# .npmrc
@litiumab:registry=https://registry.npmjs.org/
```

## Extension Quick Workflows

### Creating a New Extension
1. Read `references/extension/cli-commands.md`
2. Ask the user which framework: `react`, `vue`, `angular`, or `vanilla`
3. Run: `npx @litiumab/platform-extension-sdk create <name> --framework <framework>`
4. `cd <name> && npm install`
5. Read `references/extension/framework-patterns.md` for the chosen framework
6. Start dev server: `npm run dev`
7. Register in Litium via Settings > Extensions (see `references/extension/deployment.md`)

### Adding a Panel / Settings Page
1. Read `references/extension/cli-commands.md`
2. From the extension project root, run `npx @litiumab/platform-extension-sdk add panel` or `add settings-page`
3. The CLI generates the component file, updates the manifest, and injects the import
4. For settings pages: add the route in the framework router (see `references/extension/routing.md`)

### Building and Deploying
1. Read `references/extension/deployment.md`
2. `npm run build` — produces `dist/extension.js`
3. Upload to a CDN or hosting server (HTTPS required for production)
4. Update `bundleUrl` in `extension.manifest.json`
5. Install via Settings > Extensions or POST to the Extension Management API

## Extension Common Mistakes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| 403 Forbidden on admin API calls | Calling `/Litium/api/admin/` without a valid bearer token | Request an OAuth token with `VITE_LITIUM_CLIENT_ID` and `VITE_LITIUM_CLIENT_SECRET`, then send it in the `Authorization` header |
| Extension blank / not rendering | Custom element tag mismatch between manifest and code | Ensure tag in `customElements.define()` matches `customElementTag` in manifest |
| Back button doesn't work | Using framework router instead of bridge API | Call `window.litiumExtension.navigate()` for cross-boundary navigation |
| Infinite re-renders | Calling `navigate()` inside a `routeChanged` handler | Only call `navigate()` in response to user actions |
| Hot-reload error: element already defined | Missing `customElements.get()` guard | Wrap `customElements.define()` with the guard pattern |
| `npm ERR! 404 Not Found` for SDK | Missing `.npmrc` registry config | Add `@litiumab:registry=https://registry.npmjs.org/` to `.npmrc` |
| Deep links load root page instead | Not reading `sub-path` attribute on first render | Read `getAttribute('sub-path')` in `connectedCallback` |
| Stale context after channel switch | Caching `getContext()` result forever | Subscribe to `contextChanged` event |
| Memory leak warnings on unmount | Not unsubscribing from events | Call the unsubscribe function in `disconnectedCallback` / cleanup hook |
