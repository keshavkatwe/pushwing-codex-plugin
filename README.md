<div align="center">
  <img src="./.github/assets/logo.png" width="88" height="88" alt="Pushwing logo" />
  <h1>Pushwing for Codex</h1>
  <p>Publish anywhere from any AI.</p>
  <p>Publish and schedule your YouTube and Instagram content,<br />track uploads, and understand how your posts perform.</p>
  <p>
    <a href="https://github.com/keshavkatwe/pushwing-codex-plugin/actions/workflows/validate.yml"><img src="https://github.com/keshavkatwe/pushwing-codex-plugin/actions/workflows/validate.yml/badge.svg?branch=main" alt="Plugin validation" /></a>
    <img src="https://img.shields.io/badge/works_with-Codex-B2C6FF?style=flat-square" alt="Works with Codex" />
    <img src="https://img.shields.io/badge/connection-hosted_MCP-18181B?style=flat-square" alt="Hosted MCP connection" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-B2C6FF?style=flat-square" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://pushwing.com">Website</a> ·
    <a href="https://app.pushwing.com/connections">Connect accounts</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="https://github.com/keshavkatwe/pushwing-codex-plugin/issues">Get help</a>
  </p>
</div>

---

## Your content, from conversation to publication

Start with a video, image or publishing plan. Pushwing connects your AI client to
**your own YouTube channels and Instagram professional accounts** through the hosted
Pushwing service.

- **Publish** videos, Shorts, Reels, images, Stories and carousels.
- **Schedule** a release and check that its media stays valid until publication.
- **Track** uploads, processing, queued jobs and failures.
- **Post performance** available views, likes, comments and other supported metrics.

## Quick start

### 1. Install the plugin

```sh
codex plugin marketplace add keshavkatwe/pushwing-codex-plugin
codex plugin add pushwing@pushwing-plugins
```

No build step or local server is needed. The marketplace is `pushwing-plugins`;
the plugin is `pushwing`.

For desktop installation, run the marketplace command, open **Plugins**, select
**Pushwing** as the source and install it there.

### 2. Connect your accounts

Sign in when your client prompts you to connect Pushwing. Link YouTube or Instagram
at [app.pushwing.com/connections](https://app.pushwing.com/connections).
Registration may be waitlisted, and provider permissions and quotas apply.

### 3. Check your accounts

Start a new chat and run `$pushwing:channels`, or choose **Channels** from the
skill picker. Try these requests:

> Which accounts do I have connected, and what are my publishing limits?

> Help me upload this video to YouTube as private, then check its processing.

> Compare the available performance of my latest YouTube video and Instagram post.

## Nine workflows

| Workflow | Command | What it does |
| --- | --- | --- |
| **Channels** | `$pushwing:channels` | Check accounts, permissions and publishing limits |
| **Brand kit** | `$pushwing:brand-kit` | Save channel identity, kit and playbooks |
| **New post** | `$pushwing:new-post` | Create a draft for a brand, account and post type |
| **Continue post** | `$pushwing:continue-post` | Resume, revise and save a handoff |
| **Review post** | `$pushwing:review-post` | Inspect work and record separate review decisions |
| **Publish** | `$pushwing:publish` | Upload or publish selected media now |
| **Schedule** | `$pushwing:schedule` | Plan a release or change an existing schedule |
| **Status** | `$pushwing:status` | Inspect jobs, processing and visibility |
| **Post performance** | `$pushwing:post-performance` | Summarize available statistics and insights |

## You're in control

Setup, status and reports are read-only. Publishing requires your request and a
resolved destination. On supported catalogs, both public publication and private YouTube uploads use a server preview and wait for your approval.
Installing the plugin does not authorize posting.

The plugin connects to `https://mcp.pushwing.com/mcp` with host-managed OAuth.
It contains no local server, executable hooks or embedded credentials. Selected
media and metadata move to Pushwing and the destination provider when you request
publication. Staging can create a temporary public-by-link copy; returned expiry
values are authoritative. Assets expire after 24 hours and upload URLs after one
hour. If local file transfer is unavailable, use an accessible URL or staged asset.

Account permissions, publishing limits and optional analytics access depend on
the live service. Check your personal allowances and operation availability with
`pushwing_get_usage_limits`. The plugin does not persist analytics locally. See the [privacy policy](https://pushwing.com/privacy)
and [terms](https://pushwing.com/terms) for service-side handling.

## Codex marketplace compatibility

Plugin 0.3.0 retains one native Codex package in `plugins/pushwing/`, with its
manifest at `.codex-plugin/plugin.json`. The native package passes the controlled 98-tool baseline and preserves the
existing OAuth connection and all nine workflows. No build step is needed.

Codex currently applies a shared 64,000-byte schema budget and an 8,000-byte
per-tool budget to Agent Plugins, silently hiding tools beyond those limits.
Pushwing's previous Agent Plugins manifest exposes only 33 tools in Codex 0.171.0-alpha.13.
This is tracked in [OpenAI Codex #44308](https://github.com/openai/codex/issues/44308).
The native Codex package avoids that client limitation without reducing schemas.

Existing users can refresh the Git marketplace and update their installed plugin:

```sh
codex plugin marketplace upgrade pushwing-plugins
codex plugin add pushwing@pushwing-plugins
```

## Updates and support

Keep your installed plugin current through your client's marketplace update flow.
The plugin version is independent of the hosted MCP server. Git distribution and
official directory approval are separate; check each intended client surface.

- [Report an integration issue](https://github.com/keshavkatwe/pushwing-codex-plugin/issues/new/choose)
- [Suggest an improvement](https://github.com/keshavkatwe/pushwing-codex-plugin/issues/new/choose)
- [Contribute](CONTRIBUTING.md) · [Release checklist](docs/RELEASE.md)
- [Report a security issue privately](SECURITY.md)

## License

[MIT](LICENSE) covers the files in this repository. The hosted Pushwing service
remains governed by its own [terms](https://pushwing.com/terms).

## Other clients

Use [Pushwing for Claude](https://github.com/keshavkatwe/pushwing-claude-plugin)
for the other plugin format. Both use the same hosted service and maintain their
own skills and versions.

<div align="center">
  <sub><a href="https://pushwing.com">Pushwing</a> · <a href="https://pushwing.com/privacy">Privacy</a> · <a href="https://pushwing.com/terms">Terms</a> · <a href="https://pushwing.com/support">Support</a></sub>
</div>

## Saved brand and content workflows

Brand setup, new post, continue post and review post ship from plugin 0.2.0 and
require the workspace tools introduced in MCP 0.14. The Git marketplace source
and live service are versioned separately; tool availability must be checked
in the intended client.
If they are missing, the skill explains the missing capability and leaves any
draft unsaved. Refresh the tool catalog after the server rollout; normal plugin
updates do not require OAuth reconnection.

A brand stores channel identity, structured guidance, reusable playbooks and assets such as logos, fonts and music.
Content supports image, carousel, reel, story, video and short, with an exact
intended account and independent layout. Existing revisions retain pinned context;
new brand guidance is adopted only when explicitly chosen. Save-progress notes
support a fresh-chat handoff. Content reviews and publication approval are separate.
Host-side SKILL.md/HyperFrames production skills still run in the AI client;
saving a playbook does not install or execute a renderer.

Git marketplace availability, installed package versions and authenticated client
acceptance are separate. Automated checks cover packaging and controlled CLI
discovery; they do not establish that a desktop installation exposes every tool.

## Tool discovery troubleshooting

The plugin package supplies nine workflows and declares the hosted MCP connection;
the live service supplies the tools. Their versions are independent. The prepared
MCP 0.16.0 catalog contains **99 tools**, including publishing preview, brand save, brand deletion, post rename
and 56 YouTube tools.

Plugin versions before 0.2.2 used the Agent Plugins manifest, which makes Codex
silently hide tools once its schema budget is exhausted. Version 0.2.2 uses the
native Codex manifest. The 99-tool fixture is a historical MCP 0.16 baseline. MCP 0.18.0 registers 100 tools in source. Check the deployed catalog in a fresh client. The custom MCP connection can serve as a fallback. Verify the inventory
in a fresh desktop chat separately after updating.
Check the actual host tool inventory after installation; a server count, package
validation or reinstall alone does not prove model-facing availability. The
custom connection and packaged skills are separate: connecting the server does
not by itself install the nine skills. See [client checks](docs/TESTING.md) for the
discovery checker and the distinction between automated CLI and desktop acceptance.

## Brand deletion from plugin 0.3.0

Use the existing `brand-kit` workflow to delete a saved brand and all content
inside it. It requires MCP 0.15.0 and `pushwing_delete_workspace_brand`: select
the exact brand, inspect its deletion preview and explicitly approve it before
execution. The brand kit, playbooks, content, revisions, notes and reviews are
permanently removed. Connected accounts, provider posts, publishing jobs and
referenced files remain; queued schedules can still run. Cancellation does
nothing. Older catalogs require a refresh; OAuth reconnection is not a routine
update step. The nine workflow names and hosted endpoint are unchanged.
