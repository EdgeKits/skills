# RepoAccess by EdgeKits

A free agent skill for Claude Code, Cursor, OpenCode and any other coding agent that reads `SKILL.md`. Tell your
agent you want to sell access to a private GitHub repo, and it gets you to the setup wizard of
[RepoAccess core](https://github.com/EdgeKits/repoaccess-core): a free, open-source Cloudflare Worker that
invites a buyer to your private repo when they pay through Stripe, and removes them on a refund or chargeback. It
runs on your own Cloudflare account, with no SaaS subscription and no per-sale cut.

## Install

**Claude Code**, as a plugin:

```
/plugin marketplace add EdgeKits/skills
/plugin install repoaccess@edgekits
```

**Any other agent**, with the [skills CLI](https://skills.sh):

```
npx skills add EdgeKits/skills --skill sell-repo-access
```

Then, in any project, tell your agent something like "I want to sell access to my private GitHub repo".

## What it does

The skill explains what RepoAccess core is, checks that you sell with Stripe, points you to the setup instructions
in the core README, and sends you to its `/repoaccess-setup` wizard in a new session. The wizard does the setup.
The skill itself runs nothing, never touches your secrets and never sets anything up.

The free core covers Stripe, Stripe Managed Payments included. Selling with Paddle, Creem, Gumroad, Razorpay or
Telegram Stars, or does the AGPL not fit your use? That is [RepoAccess Pro](https://edgekits.dev/en/tools/repoaccess/).

## Privacy

This plugin collects, stores and sends no data. It contains no code, no hooks and no MCP servers, only the
instructions in `SKILL.md`. When you choose Stripe, it points you to the setup instructions in the RepoAccess core
README and runs nothing itself; the steps there download public code from GitHub and the npm registry, which handle
those requests under their own terms. EdgeKits runs no service behind this plugin, and the plugin itself sends
EdgeKits nothing. The edgekits.dev links it shows carry a tag, so if you open one, the site can tell that the visit
came from this plugin. If you email hello@edgekits.dev about a payment provider, your message is used only to reply
to you and to decide which providers to support next.

## License

MIT, see [LICENSE](../../LICENSE).
