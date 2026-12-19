# Stackproof

Claude Code kits for Drupal 11, Next.js + Supabase, Rails and Django, each tested against a real open-source repository.

## Free lite install

```
/plugin marketplace add beingRealFrank/stackproof
/plugin install drupal11-kit-lite@stackproof
/plugin install nextjs-supabase-kit-lite@stackproof
/plugin install rails-kit-lite@stackproof
/plugin install django-kit-lite@stackproof
```

## Lite versus full kit

| | Lite (free, MIT) | Full kit |
|---|---|---|
| `init` skill (writes CLAUDE.md) | yes | yes |
| First workflow skill | yes | yes |
| More workflow skills | no | 4 more |
| Reviewer subagent | yes | yes, plus 2 more |
| Guard hook | yes | yes |
| Format hook | no | yes |

Full kits: https://beingrealfrank.github.io/stackproof/

## Verification

| Kit | Fixture | Commit | Cases | Suite | Without kit |
|---|---|---|---|---|---|
| Drupal 11 | localgov_directories | af3551c | 5/6 | 0.86 | 0.65 |
| Next.js + Supabase | makerkit-lite | 9ff430d | 6/6 | 1.00 | 0.74 |
| Ruby on Rails | lobsters | 28bc8d6 | 6/6 | 0.92 | 0.78 |
| Django | healthchecks | cb5c976 | 6/6 | 1.00 | 0.74 |

## Guides and full reports

- Per-kit verification reports: [Drupal 11](https://beingrealfrank.github.io/stackproof/kits/drupal11-verification.html), [Next.js + Supabase](https://beingrealfrank.github.io/stackproof/kits/nextjs-supabase-verification.html), [Ruby on Rails](https://beingrealfrank.github.io/stackproof/kits/rails-verification.html), [Django](https://beingrealfrank.github.io/stackproof/kits/django-verification.html)
- Guides: [CLAUDE.md for Rails](https://beingrealfrank.github.io/stackproof/guides/claude-md-for-rails.html), [CLAUDE.md for Django](https://beingrealfrank.github.io/stackproof/guides/claude-md-for-django.html), [CLAUDE.md for Drupal 11](https://beingrealfrank.github.io/stackproof/guides/claude-md-for-drupal-11.html), [CLAUDE.md for Next.js + Supabase](https://beingrealfrank.github.io/stackproof/guides/claude-md-for-nextjs-supabase.html), [Stop edits to schema.rb](https://beingrealfrank.github.io/stackproof/guides/stop-claude-code-editing-db-schema-rb.html), [Supabase RLS checklist](https://beingrealfrank.github.io/stackproof/guides/supabase-rls-checklist-for-agent-created-tables.html), [Guard hook for dangerous commands](https://beingrealfrank.github.io/stackproof/guides/claude-code-hook-block-dangerous-commands.html)

## Contributing

Issues are welcome.

Claude and Claude Code are trademarks of Anthropic. Stackproof is an independent project by Frank Gilroy and is not affiliated with Anthropic.

MIT license.
