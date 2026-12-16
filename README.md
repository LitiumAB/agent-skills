# Litium Agent Skills

A collection of AI agent skills for building on the Litium platform. Works with GitHub Copilot, Cursor, Windsurf, Claude Code, and any other agent that supports the skills standard.

## Available Skills

| Skill | Description |
|-------|-------------|
| [litium-developer](./litium-developer/README.md) | Comprehensive development skill for Litium partner developers — covers React Accelerator (Next.js), MVC Accelerator (.NET), back office UI extensions (React, Vue, Angular, Vanilla JS via `@litiumab/platform-extension-sdk`), data modelling, APIs, local setup, and troubleshooting. |
| [litium-cloud-cli](./litium-cloud-cli/README.md) | Manage Litium Serverless Cloud with the `litium-cloud` CLI — environments, apps and manifests, artifacts and deployments, secrets, access control, backups and restore, custom domains, and CI/CD pipelines with service principals. |
| [litium-cloud-migration](./litium-cloud-migration/README.md) | Guide a migration of an existing Litium 8 site from Litium legacy cloud to Serverless Cloud — assessment, code changes for Linux, environment setup, pipeline conversion, rehearsal, go-live runbook and support requests. Works together with `litium-cloud-cli`. |

## Claude Code plugin

In Claude Code, the `litium` plugin installs every Litium skill and the Litium docs MCP server in one step. From your shell (Claude Code 2.1.292 or later):

```bash
claude plugin install litium --marketplace LitiumAB/agent-skills
```

Or in a Claude Code session (Claude Code 2.1.275 or later):

```
/plugin install litium --marketplace LitiumAB/agent-skills
```

On an older Claude Code, add the marketplace first, then install the plugin:

```bash
claude plugin marketplace add LitiumAB/agent-skills
claude plugin install litium@litium
```

The plugin installs:

- the skills `litium-developer`, `litium-cloud-cli` and `litium-cloud-migration`, which Claude Code lists as `litium:litium-developer`, `litium:litium-cloud-cli` and `litium:litium-cloud-migration`;
- the `litium-docs` MCP server (`https://docs.litium.dev/mcp`), a public, read-only search of [docs.litium.dev](https://docs.litium.dev).

The plugin doesn't connect your Litium platform's MCP server: each site has its own URL and sign-in. To connect it, see [MCP Server Overview](https://docs.litium.dev/apis/mcp-server/overview).

### What the plugin sends and runs

- The skills are Markdown and JSON reference files. The plugin has no hooks, scripts or local servers, and runs nothing on its own.
- Through the `litium-docs` MCP server, Claude sends its documentation searches and page requests to `https://docs.litium.dev/mcp`. The server needs no sign-in and receives no project files.
- The skills guide Claude to run commands in your project, such as `npm`, `dotnet`, the `litium-cloud` CLI and the Litium Storefront CLI. Those commands reach npm, the Litium NuGet feed, Litium Cloud and your own Litium installation, and Claude Code asks for your permission as for any other command.
- The plugin collects no data.

### Update the plugin

Each release raises the plugin's version. Auto-update is off for third-party marketplaces. To get the latest release, refresh the marketplace and update the plugin:

```bash
claude plugin marketplace update litium
claude plugin update litium@litium
```

## Installing a Skill

Use the commands below for other agents. In Claude Code, install either the plugin or the skills with `npx skills add`, not both: with both, Claude Code loads every skill twice under two names.

Skills are installed with the [`skills` CLI](https://www.npmjs.com/package/skills):

```bash
npx skills add https://github.com/LitiumAB/agent-skills --skill <skill-name>
```

### Install `litium-developer`

```bash
npx skills add https://github.com/LitiumAB/agent-skills --skill litium-developer
```

This copies the skill files into your project's `.agents/skills/litium-developer/` directory and registers it in your `skills-lock.json`.

### Install `litium-cloud-cli`

```bash
npx skills add https://github.com/LitiumAB/agent-skills --skill litium-cloud-cli
```

### Install `litium-cloud-migration`

```bash
npx skills add https://github.com/LitiumAB/agent-skills --skill litium-cloud-migration
```

Install `litium-cloud-cli` as well: the migration skill owns the process and delegates every command to it.

## Sample Usage

Once installed, the skill is automatically available to your AI agent. You can invoke it conversationally:

**litium-developer:**

```
Set up a new Litium project with the React Accelerator.
```

```
Create a new storefront page component with GraphQL data fetching.
```

```
Create a testimonial block using the theme's colours.
```

```
Add a custom field type and field template for products.
```

```
Create a new Litium back office extension called "product-labels" using React.
```

**litium-cloud-cli:**

```
Create a test environment and install Litium platform, CDN and Insights in it.
```

```
Set up a service principal and an Azure DevOps pipeline that deploys our .NET artifact.
```

**litium-cloud-migration:**

```
We have a Litium 8.14 MVC site on legacy cloud with SFTP integration to an ERP and Klarna. Help me plan the move to Serverless Cloud.
```

```
Write the go-live runbook for next Thursday. The customer is already on Fastly.
```

The agent will follow the skill's instructions — scaffolding projects, generating code, explaining patterns, and guiding deployments — without any extra configuration.

## Releasing

The plugin version is `version` in `.claude-plugin/plugin.json`, in [semantic versioning](https://semver.org). Claude Code installs a change only when that version changes, so raise it in every pull request that changes the plugin:

- **Patch** (`1.0.1`): fixes and wording changes.
- **Minor** (`1.1.0`): new references, new skill content or a new MCP server.
- **Major** (`2.0.0`): a skill removed or renamed, or another change that breaks how partners use the plugin.

Don't set `version` in `.claude-plugin/marketplace.json`. The `Validate` workflow fails a pull request that changes anything outside `.github/` without raising the version. `npx skills add` doesn't read the version.

## License

[MIT](./LICENSE)
