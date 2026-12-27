# Contributing

Read the project's README, Wiki and license before proposing changes. Open an issue for a substantial change. Keep pull requests focused, include reproducible tests or hardware test notes, and preserve existing attribution. Do not include secrets or private data. The maintainer reviews changes as time permits; there is no guaranteed support or response time.

## Contribution branches and release protection

- Please open an issue first if the repository does not explicitly name a current contribution branch, or if the intended target is unclear. The maintainer will confirm the branch and whether a proposed change fits the project. Do not assume the GitHub default branch is the development target.
- When a project names a development or maintenance branch, branch from it in your fork and target that branch in your pull request. Do not target `main`, `master` or another release branch without maintainer agreement. Version-specific or experimental branches are not automatically general contribution targets.
- Stable `main`/`master` branches require pull requests, including for the maintainer; force pushes and deletion are blocked. Any existing project CI and review requirements still apply. A solo-maintainer repository does not add a blanket second-person approval requirement.
- Keep changes small, include actual test results and limitations, and leave releases, tags and golden/archived versions alone. For a security vulnerability, follow the repository's private reporting instructions rather than opening a public issue. Third-party forks follow their own upstream contribution policies.

Current explicitly designated targets: Satchel/OS uses [`develop/satchel-7.0`](https://github.com/HoneyBadgerUniverseLLC/Satchel_OS/tree/develop/satchel-7.0) for maintenance fixes; TesseraGrid uses [`develop`](https://github.com/HoneyBadgerUniverseLLC/TesseraGrid/tree/develop). Follow each project guide for its specific testing and release requirements.
