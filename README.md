# Builder project resources

Clone this repository to get the [Builder project workflow](docs/resources/project-bible/SKILL.md) and its resources together. Codex discovers the Builder project workflow, Auto Grill, and Auto Plan through the checked-in links in `.agents/skills/`. For a standalone copy, [download Auto Plan](https://bible.ourstuff.space/resources/auto-plan.zip). To use it in a game or app repository, see [Set up and update a Builder project](docs/AGENTS.md).

Edit the source in `docs/`. The site and the agent skill use the same chapter guide in `docs/resources/game-bible-guide.md`. Add design notes to `docs/resources/joes-notes.md`. Add new agent resources to `docs/resources/agent-index.md` so readers and agents can find them from the live index. The browser reader opens files from `docs/` through `read.html?file=/path/to/file.md`. Keep the raw Markdown URLs for agents and downloads.

Open **Tutorial → Task List** to see the Island Post checklist in chapter order. In a consuming project, keep the current checklist beside its Bible and link it from the reader. See [Set up a project copy](docs/AGENTS.md#set-up-the-project-copy).

The [Chapter 1 gameplay showcase](https://bible.ourstuff.space/read.html?file=/resources/game-bible-guide.md#gameplay-showcase) uses five screenshots from the playable Dock. The [shared template](https://bible.ourstuff.space/read.html?file=/resources/game-bible-template.md#gameplay-showcase) explains how to make one for another game.

Run `npm ci` and `npm run build` with Node.js and Python 3. The build validates the chapter order and the index's local links, renders the notes, template and ticket list from Markdown, and builds the planning kit and skill ZIP downloads. Preview the result with `python3 -m http.server 8000 --directory dist`.

The Island Post example lives in `examples/island-post/`. The site build packages its player demo at `/island-post/` and developer Sandbox at `/island-post/sandbox/`. Use `node --test examples/island-post/rules.test.js` to check the shared Dock rules. The Dock ships with light rain, a short score, and two captioned lines for Mina. See the [audio cue list](docs/resources/island-post/verification.md#audio-cues) for the mix, credits, and the remaining phone listening check.

Pushing to `main` builds and publishes `dist/` to [bible.ourstuff.space](https://bible.ourstuff.space/) through the **Publish Bible** workflow. Check the run in GitHub Actions after a release.

The Pages build publishes its Git revision at `/version.json`. Private Builder project readers use it to compare their installed shared copy with the published release. See [reader setup](tools/bible-reader/README.md).
