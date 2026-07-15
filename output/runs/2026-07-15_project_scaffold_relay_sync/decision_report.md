# Project Scaffold Sync Decision Report

## Outcome

The correct relay is `Kyblearner/-`, branch `agent/traveler-constitution-staging`, pinned at `9e7683fea6219a5d596fd057d3ff184ee7443bf6`. The commit's `traveler/` subtree was synchronized to the local project root without overwriting the pre-existing general constitution.

## Governance Decision

- `CONSTITUTION.md` remains the general project constitution and is upgraded from 1.2.0 to 1.3.0.
- `task_specs/SOCIAL_MEDIA_TRAVEL_INTELLIGENCE_CONSTITUTION.md` remains the specialized food/lodging/mobility research constitution and is upgraded from 1.1.0 to 1.2.0.
- `AGENTS.md` now requires the general constitution before the specialized constitution.
- The specialized constitution may raise standards but may not weaken the general constitution.

## Propagated Boundaries

- Platform queries must disclose access mode, login state, keywords, filters, visible result range, barriers and whether the result is a complete check, limited sample or lead only.
- Xiaohongshu, Zhihu, Meituan and Dianping are treated as different evidence environments rather than interchangeable databases.
- Announced rules, observed enforcement, visible behavior, mechanism inference and traveler action are separate layers.
- Apparent lax enforcement never licenses a recommendation to violate an announced rule.

## Remote Actions Deliberately Excluded

- PR #1 was not merged.
- The staging branch was not modified.
- No commit or push was made.
- The local directory was not silently initialized as a clone of the relay repository because the relay stores the project under a nested `traveler/` subtree and is not the final repository.
