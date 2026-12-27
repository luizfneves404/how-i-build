# Dev

Orca orchestrator has many features, but herdr is just so much more performant and stable (orca crashed so much for me). and you can replicate the extra orca features with smart herdr stuff.

Take a look at [https://artificialanalysis.ai/](https://artificialanalysis.ai/) to see what's best right now. Especially the cost per performance charts which show the pareto frontier. Look for coding stuff. Found this: [https://artificialanalysis.ai/models/capabilities/engineering](https://artificialanalysis.ai/models/capabilities/engineering) and this [https://artificialanalysis.ai/agents/coding-agents](https://artificialanalysis.ai/agents/coding-agents)

**Subscriptions are the best way to get lots of usage for coding.** `opencode go`, `command code` and `ollama cloud` are good value. I'm still considering signing up for more than one account on Claude Pro or opencode go, just so i dont have to go for the big plan (claude) or lose out on its economics (opencode go plus). API credits drain way too quickly ANYWHERE: claude, opencode zen, openrouter. DONT FALL FOR THIS.
Subscriptions from the original makers of the models seem more subsidized and give a bigger multiplier. For example, getting GLM-5.3 directly from the GLM Coding Plan gives more usage than through Opencode Go or Go Plus, which in turn gives more usage than api credits. the disadvantage: you are locked into the provider's models, and AI is moving so fast that a new model comes out and you're stuck on the dumber or less efficient one.
That said, deepseek v4.1 flash doesnt have a provider-plan, so stuck with the other ones.

Possible meta strategy: keep tooling the same (e.g. opencode v2) so you don't have a lot of cognitive overhead and be very opportunistic on the models: when a better model releases and has a good coding plan, subscribe it for one month, ride the wave, change whenever better options appear. Example: Mimo models from Xiaomi are really good right now, 3 Oct. Claude models too. Problem with claude: either $20 pro or $100 max, no middle term.

## What model for what task

Use smart model for grilling and planning. Final artifact is a well-scoped issue, with important implementation details, main seams and patterns, open to conscious deviation by the implementer.

Use cheap model for implementation and owning the PR cycle.

Ideally use a stronger model for review, checking if the issue was properly addressed in spirit.

Standard workflow, basically the only way not to exhaust claude pro: strong model talks to one submanager of the weak model, via herdr, and the submanager spawns native subagents in the harness (this setup works well with claude code -> opencode). Tell claude to delegate by default. this pushes work to the cheap models and leaves claude for smart decisions.

09 oct: i need the smart model to be quite smart, which nowadays leaves only claude opus 5.5, outside of OpenAI. so i need at least the claude pro subscription. whether i also need the max one (or another pro?) depends if the submanager flow above saves enough claude tokens not to hit limits.

## OpenCode

fast quick dumb: deepseek v4.1 flash

need something a bit smarter but outside claude? mimo v2.6 pro

## Claude Code

Use plugins for everything you use: GitHub, Cloudflare, Supabase, etc. (For me on ubuntu github plugin just wouldn't work, so i set up a custom user MCP pointing to their official MCP server)
If something doesn't have a plugin but has skills (like shadcn), use `pnpx skills` to install skills for all AI agents. Only add `-g` for a skill you want in every repo, and name it with `-s <skill>`: bare `-y` installs the repo's entire skill set, not a subset. Run pnpx skills update frequently to keep skills up to date (or add a cron job with `crontab -e`: `0 9 * * 1 pnpx skills update -y`. Maybe dangerous because of supply chain attacks?). If skills don't exist for a third-party thing, use an official MCP.

There are many cool skills out there not directly related to things you already use. If you want to browse the most popular stuff: [https://www.skills.sh/](https://www.skills.sh/)
Take a look at this mattpocock/skills for example, seems good. actually dont get all of them, get only those you like.

Add context7 plugin and add rules/instructions to make the agent always use context7 when using features of an external library that don't yet exist in the repo.

Add playwright plugin to test with playwright.

Enable/disable these per project so you don't spend more context with tools than is needed.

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

| Need                                       | Pick                                                                |
| :----------------------------------------- | :------------------------------------------------------------------ |
| Speed                                      | Groq or Cerebras                                                    |
| General purpose / broadest model selection | Fireworks AI or DeepInfra (very cheap) or Replicate (very flexible) |
| Custom code or niche models                | Modal                                                               |
| Scale / long-running                       | RunPod                                                              |

Vast.ai: VERY CHEAP GPUS!!! Couldn't find anything cheaper.

# AI frameworks

- Vercel AI SDK. Use in serverless, like Cloudflare Workers
