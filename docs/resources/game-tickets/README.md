# Preset Builder project tickets

Copy these drafts into the game’s tracker or keep them as local Markdown tickets. Fill the [game spec template](../game-spec-template.md) first, then give each ticket the actual project, release, story IDs, and acceptance criteria. The chapter checks run in this order. Split large tickets into smaller slices and make the parent chapter depend on the slices that prove its result.

| ID | Chapter ticket | Blocked by | What the agent can demonstrate |
| --- | --- | --- | --- |
| 01 | [Define the first release](01-vision-and-scope.md) | None | The owner can show the Git repository and folder map and explain the first playable. |
| 02 | [Specify the workflow and rules](02-game-design-document.md) | 01 | The core workflow has observable rules and a map of the screens or scenes. |
| 03 | [Design the core interface workflow](ui-and-ux-design.md) | 02 | A sketch shows where someone finds the next action, feedback, and recovery on the intended screens. |
| 04 | [Run the first interaction on the target](03-engine-and-assets.md) | 03 | A fresh checkout runs a representative interaction using its assets. |
| 05 | [Produce and audition one audio encounter](audio-engineering.md) | 04 | A contributor can replay the cues on target devices and complete the encounter muted. |
| 06 | [Prove the mechanics in the sandbox](04-development-sandbox.md) | 05 | A contributor can play and reset the release’s required cases in one dedicated development scene before player-scene assembly. |
| 07 | [Assemble and playtest each scene](05-scene-scripts-and-playtests.md) | 06 | A player can enter, complete, and exit each in-scope scene. |
| 08 | [Build and play the game](06-build-and-play-the-game.md) | 07 | A player can install or open the build on the target and complete the core loop. |
| 09 | [Build and verify the demo, manual, and wiki](07-player-manual-and-wiki.md) | 08 | A first-time user can complete the demo and use its help. The verified demo is ready to capture. |
| 10 | [Verify the release candidate](08-release-pricing-and-marketing.md) | 09 | The exact candidate works from the planned delivery entry point. |
| 11 | [Walk a new contributor through a change](09-contributor-training.md) | 10 | A contributor can run, change, and verify the released workflow. |
| 12 | [Prove multiplayer and hosting](multiplayer.md) | 11; start its proof during 04–06 if required by vision | Players complete a shared encounter and recover, or scope records N/A. |
| 13 | [Rehearse or deliver an update](10-updates-and-dlc.md) | 12 | One change goes through the affected checks and documentation. |
| 14 | [Plan engagement and try a conversation](11-intake-and-feedback.md) | 13 | Feedback reaches an owner and produces a next-cycle scope decision. |
| 15 | [Run one scale trial](15-scaling.md) | 14 | The operator can show the outcome and limits at the tested size, recover affected work, and explain the next decision, or record why no trial is warranted yet. |

Start with the earliest ticket whose blockers are complete. Some preparation can start sooner. Draft the help outline during design and open an intake channel before a playtest or launch. Treat that preparation as a separate task. Start each chapter ticket after its listed blocker is complete. If multiplayer is required for the release, pull its two-player proof into Engine & Assets and the Sandbox, and block that release on the applicable Chapter 12 checks. Chapter placement is not permission to defer a core multiplayer promise until after launch.

## Ticket fields to fill in

- **Spec and story:** link to the relevant chapter, story IDs, and decisions.
- **What to build:** one result a player or contributor can exercise or review.
- **Blocked by:** use the copied ticket IDs or replace them with tracker IDs.
- **Acceptance:** use a known starting state, an action, and an observable outcome where applicable.
- **Evidence:** record the build or revision, target, verification steps and result, and links to observations or outputs.
- **Handoff:** link to the finished work, note any unresolved items, and name the next unblocked ticket.

When feedback or a scale trial changes the promise or scope, open Chapter 01 for the next cycle and link back to the evidence. If the promise holds and the scale trial passes, use its measured baseline for the next increment. Keep each release’s dependency list in order.
