# Litium Agent Skills

A collection of AI agent skills for building on the Litium platform. Works with GitHub Copilot, Cursor, Windsurf, Claude Code, and any other agent that supports the skills standard.

## Available Skills

| Skill | Description |
|-------|-------------|
| [litium-developer](./litium-developer/README.md) | Comprehensive development skill for Litium partner developers — covers React Accelerator (Next.js), MVC Accelerator (.NET), back office UI extensions (React, Vue, Angular, Vanilla JS via `@litiumab/platform-extension-sdk`), data modelling, APIs, local setup, and troubleshooting. |
| [litium-cloud-cli](./litium-cloud-cli/README.md) | Manage Litium Serverless Cloud with the `litium-cloud` CLI — environments, apps and manifests, artifacts and deployments, secrets, access control, backups and restore, custom domains, and CI/CD pipelines with service principals. |
| [litium-cloud-migration](./litium-cloud-migration/README.md) | Guide a migration of an existing Litium 8 site from Litium legacy cloud to Serverless Cloud — assessment, code changes for Linux, environment setup, pipeline conversion, rehearsal, go-live runbook and support requests. Works together with `litium-cloud-cli`. |

## Install in Claude Code (plugin)

One command installs all Litium skills and the Litium documentation MCP server (`https://docs.litium.dev/mcp`) as the `litium` plugin:

```bash
claude plugin install litium --marketplace LitiumAB/agent-skills
```

Inside Claude Code, the same works as `/plugin install litium --marketplace LitiumAB/agent-skills`. Use `--scope project` to add it to the project's `.claude/settings.json` for your whole team. Update later with `claude plugin update litium@litium`.

The React Accelerator offers the plugin when you open it in Claude Code.

The platform MCP server of a Litium site (`/litium/mcp`) is not part of the plugin, because it needs the site's URL and a sign-in: see [Agent skills](https://docs.litium.dev/platform/get-started/developer-tools/agent-skills) on docs.litium.dev.

## Installing a Skill (any agent)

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
Create a testimonial block for the React Accelerator using the theme's colours: a quote, the person's name and role, and a background colour from the brand colours. Editors should be able to put it in a Section or a Card. Include the definitions, the fragment, the component and a Jest test.
```

```
Add a Campaign page template with a Hero area and a Main area built from Sections.
```

```
Add a "highlight" brand colour to our design fields and themes, and offer it as a Section background.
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
