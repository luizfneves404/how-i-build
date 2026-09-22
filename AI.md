# Dev

Take a look at https://artificialanalysis.ai/ to see what's best right now. Especially the cost per performance charts which show the pareto frontier. Look for coding stuff. Found this: https://artificialanalysis.ai/models/capabilities/engineering and this https://artificialanalysis.ai/agents/coding-agents 

## OpenCode

The strong option when you want open source models. It's provider-agnostic, so you can swap models per task instead of being locked to one vendor.

**GLM 5.3 Flash** and **DeepSeek v4.1** are the best value for money right now. 10 sept.

**Subscriptions are the best way to get lots of usage for coding.** `opencode go`, `ollama cloud`, and `command code` are all very good value. Check each one's data retention policy yourself before committing. Use **OpenRouter** as a second, non-subsidized option once the subscriptions have gone dry. That gets us a subsidized setup, cheap, with lots of usage, at our specific, made-up price point.

## Claude Code

Maybe better than Cursor (Cursor is faster though). Pro plan suffices for me, personally, in my current levels of AI usage. Probably not enough if you work on big codebases or use multiple agents or use it the whole day.

Use plugins for everything you use: GitHub, Cloudflare, Supabase, etc. (For me on ubuntu github plugin just wouldn't work, so i set up a custom user MCP pointing to their official MCP server)
If something doesn't have a plugin but has skills (like shadcn), use `pnpx skills` to install skills for all AI agents. Only add `-g` for a skill you want in every repo, and name it with `-s <skill>`: bare `-y` installs the repo's entire skill set, not a subset. Run pnpx skills update frequently to keep skills up to date (or add a cron job with `crontab -e`: `0 9 * * 1 pnpx skills update -y`. Maybe dangerous because of supply chain attacks?). If skills don't exist for a third-party thing, use an official MCP.

There are many cool skills out there not directly related to things you already use. If you want to browse the most popular stuff: https://www.skills.sh/
Take a look at this mattpocock/skills for example, seems good.

Add context7 plugin and add rules/instructions to make the agent always use context7 when using features of an external library that don't yet exist in the repo.

Add playwright plugin to test with playwright.

Enable/disable these per project so you don't spend more context with tools than is needed.

Use RTK. Reduces token consumption. Be careful with the problems it may cause (e.g. hiding biome errors). Remove the filtering if it's causing issues.

## Devin

Devin Fusion with codex + SWE-2 sounds really cost benefit. Insight: https://cognition.com/blog/devin-fusion we have to mix models the right way. If not using Devin CLI, maybe a manual smart planner & reviewer + efficient executor is a good tactic.

## Skills I usually add to projects

Global skills (`pnpx skills add … -g`, in `~/.agents/skills`) are the ones I use everywhere. Stack skills are installed **without** `-g` into the repo's `.agents/skills/` and committed, so a project only carries what it needs:

- Supabase → `supabase`, `supabase-postgres-best-practices`
- Vercel / Next → `vercel-cli`, `ai-sdk`
- shadcn/ui → `shadcn`
- better auth → `better-auth-best-practices`, `better-auth-security-best-practices`
- Neon → `neon-postgres`
- Hono → `hono`, `zod`
- TanStack → `tanstack-query-best-practices`

If a skill only serves one repo, it lives in that repo, never in the global set.

# AI providers

Don't get bogged down by the "Need". These are ideas and you should pick the best option for your use case.
| Need | Pick |
| :--- | :--- |
| Speed | Groq or Cerebras |
| General purpose / broadest model selection | Fireworks AI or DeepInfra (very cheap) or Replicate (very flexible) |
| Custom code or niche models | Modal |
| Scale / long-running | RunPod |

# AI frameworks

- Vercel AI SDK. Use in serverless, like Cloudflare Workers
