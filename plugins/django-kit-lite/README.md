# Stackproof Django kit (lite)

A free starter for Claude Code in Django projects. It contains an `init` skill that writes a CLAUDE.md with commands checked against your repository, a `migration` skill for reversible migrations that never edit committed ones, a `django-reviewer` subagent, and a guard hook that protects committed migrations, `.env` files, `local_settings.py` and your database.

Install:

```
/plugin marketplace add beingRealFrank/stackproof
/plugin install django-kit-lite@stackproof
```

Then run `/django-kit-lite:init` in your project. The hooks need Python 3.8+, make no network calls and collect nothing. Turn the guard off for one session with `STACKPROOF_GUARD=off claude`. MIT licensed.

## Full kit

The paid Django kit adds:

- 4 more skills: `deploy-check`, `model-change`, `query-perf`, `tests`
- 2 more subagents: `migration-auditor`, `security-auditor`
- A format hook that runs your project's own formatter after edits
- Verified on healthchecks@cb5c976: 6/6 cases, suite 1.00 vs 0.74 without the kit

Price: $29 one-time for this kit, $79 for all four, $99 team license (up to 10 developers). Buy: https://buy.polar.sh/polar_cl_jPIsASH4OwdXMbdSFzPfTaZDEIkqylH12oddZ3Oz9M1
