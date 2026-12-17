# Project Football — development brief

## Product goal
Build the closest practical, high-fidelity recreation of the World Soccer Champs experience: career flow, menu hierarchy, dashboard density, team management, match presentation and on-pitch gameplay should feel familiar and complete. The user's stated ambition is an exact copy; implement the same kinds of features and interaction patterns as closely as possible, but do not copy proprietary source code, logos, club crests, artwork, sounds, text, or other protected assets. Use original implementation and replacement assets.

## Existing project
The starting point is the user's existing Project Football HTML/JavaScript game (the v2.5 WSC-style baseline), not a blank scaffold. Preserve its working systems and data. Inspect the code before changing it.

## Must-have experience
- New career flow: country → league → club → career dashboard.
- Complete career dashboard, not an empty blue screen: club identity, season and matchday, next fixture, recent results, league table, squad/team management, training, calendar, transfers and scouting.
- Working navigation and meaningful actions for every visible tile.
- Playable top-down football with responsive controls, player movement, passing, shooting, defending, switching and goalkeeper behavior; preserve existing mechanics and improve them rather than replacing them with mock screens.
- Simulated matches show a final score and persistent report with chronological goal events, minute, eligible scorer, substitutions and in/out players.
- Score equals goal events; events use players from actual match squads; standings, fixtures, player stats and career saves update exactly once and consistently.
- Responsive layout suitable for Android phones.

## Workflow
Use focused branches and pull requests: career dashboard/UI, match simulation/report, career systems, and QA/regression. Do not claim parallel autonomous agents are running unless they are actually launched and available. Each change must include what changed, tests run, and what remains untested.

## First milestones
1. Import and preserve the existing HTML baseline.
2. Audit current career flow, dashboard placeholder, simulation and persistence functions.
3. Replace the post-club-selection placeholder with the full dashboard.
4. Implement consistent match events/reports and connect them to career progression.
5. Test new-career → club → dashboard → simulate → report → table/save/load.