# Dreambase

Connect agents to Dreambase Observability to monitor Supabase health, performance and cost, and to Dreambase data for connected sources, scratch datasets, saved metrics and workspace context. The package includes dreambase-mcp for everyday operations and dreambase-setup for guided onboarding.

## Install and connect

```bash
npx plugins add DreambaseAI/plugin --yes
```

Native Claude Code:

```bash
claude plugin marketplace add DreambaseAI/plugin
claude plugin install dreambase@dreambase
```

Native Codex:

```bash
codex plugin marketplace add DreambaseAI/plugin
codex plugin add dreambase@dreambase
```

Complete the client's Dreambase OAuth flow. New users sign up on the platform, connect Supabase, and return to their original client connection. Run setup to verify the workspace and source and configure requested alerts. Installation and notification authorization are separate.

## What agents can do

Review graded Supabase recommendations with evidence and approved fix SQL; see organizations, projects and estimated cost; find the workloads and statements that drive database load; compare periods around a release; read the project timeline of migrations, restarts and deploys; configure authorized alert destinations and, where advertised, triggers on a signal or metric. For data questions: discover source schemas; author exact SQL/API/MCP dataset definitions; save and query scratch snapshots; retain verified data; manage dataset refresh schedules; define and query metrics; store caller-authored context documents and data-domain rules.

The external surface uses primitives. Dataset authoring and context creation do not run Dreambase's internal generation agent. Minute collection is controlled by the system. Availability depends on scopes, workspace role, plan, analytics access and deployment.

ChatGPT Work sessions that support MCP Events can subscribe to observability.alert. Other clients can configure supported email, Slack or webhook destinations. Do not assume a channel will wake an unsupported client in the background.

## Privacy and support

Use only data you are authorized to access. Review the [privacy policy](https://dreambase.com/legal/privacy) and [terms](https://dreambase.com/legal/terms). Report issues through [support](https://github.com/DreambaseAI/plugin/issues), excluding credentials and private data.

## Development

Run npm run check:plugin, npm test, npm run build:plugin and npm run check:hosted -- --origin https://the-explicit-deployment.example. Review docs/submission.md before public submission. Static checks do not establish successful OAuth, model behavior, event delivery or directory acceptance.

MIT licensed. Hosted service: https://app.dreambase.com/mcp.

The OpenAI MCP profile declares OAuth with CIMD preference and explicit granular default scopes, including data-domain writes. Users authorize those scopes through the host’s normal OAuth flow. Existing account-only grants do not silently gain them. Legacy client overlays retain their native MCP format.

CI validates the exact supported OpenAI configuration and then checks an extension-free portable projection against the generic Agent Plugins 1.0 schema, which does not model OpenAI server extensions. The projection rejects unknown or missing authentication fields before removing the validated extension.

Agent scenarios are runnable with an explicit host adapter and disposable fixture; see [evaluation instructions](docs/evaluations.md). Default runs record not_run, never a behavioral pass. Hosted checks require the exact target origin and verify OAuth metadata/challenges; they do not exercise signed-in tools or prove directory acceptance.
