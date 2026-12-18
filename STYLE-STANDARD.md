# HB style standard

For Honey Badger Universe LLC and James's personal projects.

## README

Introduce the project in plain language. Aim for 50–150 words: what it does, supported platforms or important limitations, how to start, and links to the relevant docs and license. More is fine when needed. Keep useful screenshots; skip marketing copy, badge walls, repeated summaries and technical inventories.

## Code

Prefer simple, idiomatic implementations and descriptive names. Follow the existing project's conventions. Comments explain why something is necessary, not what an obvious line does. Avoid unnecessary layers, wrappers, abstractions and speculative features. Keep changes focused; don't rewrite working code just to meet a style preference.

## Documentation

Write for the person using or maintaining the software. Put instructions where they are needed. Use examples when they clarify something. Avoid duplicated information, filler, generic checklists, and promotional language. Keep API contracts, important edge cases, security considerations, setup instructions and troubleshooting complete. Store detailed test evidence, architecture and release notes in their appropriate documents rather than the README.

## Quality

Do not trade correctness, accessibility, security, compatibility, attribution or useful tests for brevity. Verify claims. Keep license notices intact. Apply this standard to new work and when revising existing work, including AI-assisted contributions.

## Maintenance and integration

Apply [HBCI 1.0](HBCI.md) for proportionate CI and automation. The [CODE RED stabilization policy](CODE-RED.md) remains in effect until explicitly lifted.

## Repository organization

Use the established public project name in the README and About description; internal identifiers need not change. Keep repository links current after ownership moves and renames. Distinguish personal products, LLC projects, upstream contribution forks, historical snapshots and research prototypes. The [public project directory](PROJECTS.md) is the portfolio navigation entry point; never include private repositories in public indexes.

State supported targets and maturity honestly: experimental, preview, released, maintenance-only, archived or reserved as applicable. A build, hardware test, store approval and public release are distinct milestones. Preserve useful screenshots and specialist documentation; put beginner instructions before implementation details. For OS projects, keep a user guide and a separate technical guide. Keep the About description concise, with relevant search topics and a working project-specific homepage when one exists. Keep prior grants, provenance and notices intact; see the [licensing policy](LICENSING-POLICY.md).
