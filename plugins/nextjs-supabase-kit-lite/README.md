# Stackproof Next.js + Supabase kit (lite)

A free starter for Claude Code in Next.js App Router projects that use Supabase. It contains an `init` skill that writes a CLAUDE.md with commands checked against your repository, an `rls-policy` skill for row level security policies and pgTAP tests, a `nextjs-reviewer` subagent, and a guard hook that protects committed migrations, env files and generated types.

Install:

```
/plugin marketplace add beingRealFrank/stackproof
/plugin install nextjs-supabase-kit-lite@stackproof
```

Then run `/nextjs-supabase-kit-lite:init` in your project. The hooks need Python 3.8+, make no network calls and collect nothing. Turn the guard off for one session with `STACKPROOF_GUARD=off claude`. MIT licensed.

## Full kit

The paid Next.js + Supabase kit adds:

- 4 more skills: `migration`, `server-actions`, `server-auth`, `typegen`
- 2 more subagents: `rls-auditor`, `test-writer`
- A format hook that runs your project's own formatter after edits
- Verified on makerkit-lite@9ff430d: 6/6 cases, suite 1.00 vs 0.74 without the kit

Price: $29 one-time for this kit, $79 for all four, $99 team license (up to 10 developers). Buy: https://buy.polar.sh/polar_cl_Izvu3nAOu5LjAvyL4n02IdjKYBoaMl5yV1tdS0Bfur2
