# Stackproof Ruby on Rails kit (lite)

A free starter for Claude Code in Rails apps. It contains an `init` skill that writes a CLAUDE.md with commands checked against your repository, a `migration` skill for reversible migrations that never hand-edit `db/schema.rb`, a `rails-reviewer` subagent, and a guard hook that protects the schema file, committed migrations and credentials.

Install:

```
/plugin marketplace add beingRealFrank/stackproof
/plugin install rails-kit-lite@stackproof
```

Then run `/rails-kit-lite:init` in your project. The hooks need Python 3.8+, make no network calls and collect nothing. Turn the guard off for one session with `STACKPROOF_GUARD=off claude`. MIT licensed.

## Full kit

The paid Ruby on Rails kit adds:

- 4 more skills: `feature`, `n-plus-one`, `tests`, `upgrade-check`
- 2 more subagents: `migration-auditor`, `security-auditor`
- A format hook that runs your project's own formatter after edits
- Verified on lobsters@28bc8d6: 6/6 cases, suite 0.92 vs 0.78 without the kit

Price: $29 one-time for this kit, $79 for all four, $99 team license (up to 10 developers). Buy: https://buy.polar.sh/polar_cl_9NLwJkKEIefJRi2QQLiS9FZPv98lGAbvyGYyj0qDh4A
