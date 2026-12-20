# Stackproof Drupal 11 kit (lite)

A free starter for Claude Code in Drupal 10.3+ and Drupal 11 projects. It contains an `init` skill that writes a CLAUDE.md with commands checked against your repository, a `module-scaffold` skill for modules, services, attribute plugins and OOP hooks, a `drupal-reviewer` subagent, and a guard hook that blocks destructive commands and edits to Drupal core, contrib code and settings.php.

Install:

```
/plugin marketplace add beingRealFrank/stackproof
/plugin install drupal11-kit-lite@stackproof
```

Then run `/drupal11-kit-lite:init` in your project. The hooks need Python 3.8+, make no network calls and collect nothing. Turn the guard off for one session with `STACKPROOF_GUARD=off claude`. MIT licensed.

## Full kit

The paid Drupal 11 kit adds:

- 4 more skills: `config-workflow`, `deprecation-fix`, `drupal-tests`, `update-hooks`
- 2 more subagents: `security-auditor`, `upgrade-planner`
- A format hook that runs your project's own formatter after edits
- Verified on localgov_directories@af3551c: 5/6 cases, suite 0.86 vs 0.65 without the kit

Price: $29 one-time for this kit, $79 for all four, $99 team license (up to 10 developers). Buy: https://buy.polar.sh/polar_cl_zIpKoheojZxhpUNeNFx6Gwb34nVcouH1bA6OS1BlbDm

Upgrading a site from Drupal 10? Liftpatch's free scanner gives a fixed price: https://beingrealfrank.github.io/liftpatch/#scan
