# Builder chapter guide

I put this guide together for the way I want to build games with people and with agents. I want to be able to open the project, see what we're trying to make, and play enough of it to tell if it's going the way we pictured. That starts with the first idea and goes all the way through helping people play, putting out updates, and figuring out what to work on next.

Use the [Builder project template](game-bible-template.md) to keep the decisions for your own game. The [Demo](../demo.html) follows one worked project from scope through feedback and includes a proposed scale trial.

Choose a [Work mode](project-phases.md) for what you want to do today. In each chapter, read **Work mode instructions** to see what to focus on and what to leave behind. Keep exploration findings and Grilling answers as working records. After Grilling and Plan, draft the chapters for the agreed scope and make a [concept board](concept-boards.md) for each applicable chapter before building. During Build, update the relevant chapters with what you make, what changes, and what you verify.

### Carry the work through the chapters

Work through the chapters in order for the current playable scope. Each chapter takes something from the previous one, improves it, and checks the result. Carry the same scene or interaction from the vision art into a design, a UI sketch, engine-ready assets, a sandbox case, and then a playable scene. When testing exposes a gap, return to the chapter that owns it and repeat the affected checks before moving on. Keep the next unmet check visible when work pauses.

Start with what you want the player to experience in one moment. Name what they'll notice, what they can do, and what tells them it worked. For example, a player walks up to the bed, sees they can lie down, and watches their character settle onto the mattress. Use that moment to see whether the rules, art, and engine work together.

Before starting a chapter, read its completion check and link the earlier output you'll use. In the project overview, record the output someone can open or run, the expected result, what you observed, and the build or device when it matters. Name the next action and who owns it. For a decision chapter, the output can be a written decision with a reason. For a build chapter, link the working artifact and the check that exercised it. Mark unfinished checks open and return to the earliest one the next piece depends on. If a chapter does not apply to this release, record why.

Embed every image generated for the project in the chapter where it was made or discussed. Save the image in the project and put it next to the decision, asset, or result it illustrates. Give it useful alt text and a short caption explaining its purpose and current status. Link the source or prompt and reuse the same file when a later chapter needs it. Follow [Keep full-resolution artwork](concept-boards.md#keep-full-resolution-artwork) when making and saving those visuals. Open the rendered chapter to confirm the image loads. For chapters that change the playable build, record what you tried, the result, and what the next chapter can build on.

## Vision & Scope

### Work mode instructions

- **Explore** · Compare who the project could serve, what they would come for, and which moment would show the promise.
- **Grilling** · Agree on the audience, target devices, player promise, one representative moment, and what the first release includes. Save the creator’s approved visual reference and one prediction you can observe in play.
- **Plan** · Open the project folder and initialize or locate Git. Set up the project overview and task list, map the folders in the README, and turn the agreed scope and prediction into a release brief and first tasks.
- **Concept Generation** · Show the signature scene or app outcome in the lead panel. Compare related visual directions or show the other scenes or screens that establish the scope. [Chapter concept board](concept-boards.md)
- **Build** · Save the starting revision, chosen art references, and release brief. Keep the runnable candidate and its entry point tied to the milestone in the brief.
- **Testing** · Watch someone from the intended audience try the representative moment. Record what they did, whether it matched the prediction, and what needs to change.
- **Maintenance** · Review evidence and feedback before revising the scope. Save the next release brief when the audience, promise, or milestone changes.

### What to carry forward

1. Start with the creator’s sources and any feedback from the previous release. Agree on one moment the audience should experience.
2. Save the player promise, chosen visual direction, target, scope, and the first playable milestone. If an uncertain part of the player promise could change what you build, record what you expect to see in play and what would make you revisit the decision.
3. Ask the creator to walk through the moment and confirm what belongs in it. Link the agreed brief and visual to Design Document. Resolve a mismatch here before handing off.

### Kick off the project

Start each new Builder project with Vision & Scope. If you're working with an agent, use Builder project and Grill with Docs together. Read the project notes and check the repository first, then use the chat pop-out to work through decisions in rounds. Put the recommended choice first and explain what each realistic option changes. Ask the next set of questions after the answers it depends on are in.

Save agreed decisions in the project overview as you go. Keep a short glossary in `CONTEXT.md` as the project's terms settle. Once the owner confirms the player promise, audience, platforms, visual direction, first playable, and how we'll check it, use that scope to start the Design Document. Keep the open decisions visible so the next person knows what still needs an answer.


When I'm picturing a game, I usually have more ideas than I can use in the first release. I want to get far enough with one of them that I can put the game in someone's hands and see what they do. That means agreeing on who we're making it for, what they'll get to do, and what we can finish well enough for them to try.

### Research and source collection

Start collecting material during kickoff so you have something concrete to work from in the first scope conversation. Begin with the project's own notes, existing work, and original sources that explain the subject or the people who will use what you're making. Gather useful text files, PDFs, datasets, videos, recordings, and transcripts as they apply. Keep authorized copies in the project when they help. Link to originals that should stay where they are.

Keep a short source record with the author or organization, original link or file, relevant page or timestamp, what you learned, and which decision it informs. Mark material you still need to review and record any limits on reuse. When a source changes what you're picturing, bring the finding into the next scope conversation. Collect Similar Projects alongside this work so you can also see how other people handled a comparable experience.

### Project folders and Git

Use the [project overview setup instructions](https://bible.ourstuff.space/AGENTS.md) to keep a local copy of the shared guide, templates, and assets that you can update from the main project.

I set up the project folder while the idea is still small. When I come back to it, or ask an agent to pick it up, I want us both looking at the same files and history. Run `git status` from the game folder. If Git is already set up, confirm the root with `git rev-parse --show-toplevel` and use that repository. For a new project, run `git init` in the game folder.

Put a short folder map in the README. I might start with scenes, objects, and interface code in `src/`, original art and sound in `assets/`, and the Builder project and decisions in `docs/`. Give the sandbox and tests a place in the map when you add them. If the engine puts things somewhere else, record where they actually live so the next person can find them.

Stage the README and first notes with `git add`, look over what you staged, and save that starting point with `git commit`. Keep credentials and local engine caches out of Git. If you use GitHub, I start with a private repository unless the owner wants it public. Confirm the remote and its visibility before you push. [GitHub’s setup walkthrough](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)

### Player promise, audience, and platforms


A phone and a desktop can deliver the same experience with different controls. If I say both are in scope, I'm agreeing to try the actual game with touch and a keyboard before I tell people it works on both.

### Visual Vision

Ask the creator, “Picture one moment that shows what you're trying to make. What do you see in your mind’s eye?” Start with their description of a scene in the game or a screen in the software. Ask which details give it the feeling they want. If they bring a reference, ask what they see in it that belongs in their project.

Show the creator one sheet with six labeled art-style panels. Use the same scene, characters, and action across the panels so they can compare how each style feels in the game. Ask them which direction they want and what they would keep or change. Make another six-panel sheet with variations closer to that direction. Repeat until the look matches what they pictured. Save the sheets, feedback, and chosen style in the project overview.

Embed the chosen image in this chapter beside the creator's description and the details they want to carry forward. If the conversation pauses, save the latest image as a draft and record what still needs their reaction. Use the chosen image as a reference when you sketch the interface and make the assets.

### Gameplay showcase

When you have a playable build, add five in-game screenshots. Put one large shot on top that shows the most compelling part of the game in context. Place one starshot caption on that image beside the detail you want the reader to notice. Use open space so the words leave the player, action, and important game details visible.

Arrange four smaller shots in a two-by-two grid below it. Use one shot per mechanic and write a short caption under each one that explains what the player does or what happens. Add the showcase when you can capture the mechanics in play.

![Island Post gameplay showcase. The top shot shows the fork, puddle, lower boardwalk, and Mina. The starshot reads “Take the long way. Keep the parcel dry.” Four smaller screenshots show how to collect the parcel, soak it in the puddle, go around on the lower boardwalk, and hand it to Mina.](island-post/evidence/dock-gameplay-showcase.png)

The screenshots come from the playable Dock. [See the Island Post example](island-post-example.md#vision-and-scope) or [try the delivery](../island-post/).

### Similar Projects

Look for games, apps, products, or services that solve a similar problem, serve a similar audience, or handle one part of the experience well. Include relevant open-source and closed-source examples. For each one, link to what you looked at, say what it has in common with your project, and write down a question you want to carry into a later chapter.

For an open-source project, look at the running product as well as its source, docs, and tests where they help answer your question. Check the license before reusing code or assets. For a closed-source product or service, try the workflow if you can and use public demos, help pages, or release notes to see how it works for the people using it.

If I were building a task board, I'd look at how [Kanboard](https://github.com/kanboard/kanboard), an open-source app, handles moving a task between columns. That gives me something to check in the Development Sandbox, where I'd try moving a task and refreshing the board to see whether it stayed put. I'd also look at how [Trello](https://support.atlassian.com/trello/docs/getting-started-with-trello-video-demo/), a closed-source service, introduces a first board. I'd use that to decide what to explain in the Design Document and what to leave for Demo, Manual & Wiki. I could then watch someone add and move a card to see where they need help.

As you work through the project, bring each reference back when you get to the decision it informs. It might give you a workflow to try in a playtest, a feature to leave out of the first release, or a way to explain the product when you launch.

### First playable milestone and release scope

Decide whether this release is single-player, local multiplayer, or online. When multiplayer belongs to the promise, name the player count and shared activity and carry a small two-player proof through the earlier chapters. Use [Multiplayer & Multi-user Support](#multiplayer--multi-user-support) for the mode, state, hosting, and recovery checks.

Pick one part of the game that has a beginning, a decision, and an outcome the player can see. Write down the scenes and rules needed to get them through it, along with how they'll open the game. Keep the other ideas in the plan so you can come back to them after seeing how the first part plays.

Describe the experience you're aiming for from the player's seat. What do they notice, what do they expect will happen, and why does the outcome matter to them? On the Dock, I want a new player to feel like they worked out a dry route by reading the terrain. I'd watch which way they go and ask what led them there. If they reach Mina dry but say they guessed, I'd check the route cues before I spend time making more deliveries. Carry the prediction and the decision it could change into [Design Document](#open-design-decisions).

### Open decisions

Some choices are easier to make with the game in front of you. If I can't tell whether a route is clear on a phone, I write down who will check it, what they need to build to try it, and what other work depends on the answer. That gives us something to do when we get to the question.

When the questions will take more than one session or one answer changes what we can work on next, use [Wayfinder](game-development-playbook.md#work-through-open-decisions). Give the map one destination, then write a decision ticket for each question you can already name. Put questions that still depend on what you learn under Not yet specified. Link the map from the project overview so the next person can pick up a question that's ready.

### Complete when

I can find the repository, the folder map, and the scope notes in Git. From those notes, I can tell who we're building for, how they'll use what we're making, what belongs in the first release, and what we'd need to see to call it a good first try. I can find the sources and similar projects we reviewed, see what they tell us about the scope, and find the questions we want to bring into later chapters.

I can see the visual direction the creator confirmed and read which details they want to carry into the interface and assets.

## Design Document

### Work mode instructions

- **Explore** · Explore different ways to do the main activity. Compare where each makes the rules clearer or creates friction.
- **Grilling** · Walk through the main activity with the creator. Decide what the person can do, what changes, what feedback they get, and how they recover when it goes wrong.
- **Plan** · Write the rules and starting states in the order the player encounters them. Record the chapter tasks, expected results, and blockers. When the team is ready to break settled scope into implementation slices, follow the [development ticket workflow](task-list-workflow.md#turn-an-agreed-plan-into-work).
- **Concept Generation** · Show the main workflow as people experience it. Use the four panels for the normal path, a choice, a failure and its recovery. [Chapter concept board](concept-boards.md)
- **Build** · Implement the agreed rules as parts the sandbox and player scenes can share. Record which rules and recovery paths the build covers.
- **Testing** · Try the usual path, a failed attempt, and recovery in the integrated candidate. Compare the result with the written rules and repeat affected checks after a fix.
- **Maintenance** · Record rule changes and why they were made. Keep a repeatable case for the behavior that prompted each fix.

### What to carry forward

1. Take the chosen moment and release scope from Vision & Scope.
2. Write a walkthrough with the player’s choices, rules, feedback, outcomes, and recovery. List the pieces the moment needs.
3. Play it through on paper, including a miss and a retry where they apply. Link the walkthrough to UI & UX Design. Return to Vision & Scope if the choice no longer serves the promise.

Once I know what I want someone to get out of a project, I write down what they'll actually do. For a website, that could mean finding a resource from the home page, opening it, and getting back to where they started. If I hand an agent the idea for a delivery game, it still has to guess when a parcel gets wet or what the player sees when that happens. We can work through those details on paper and then see how they feel in the sandbox.

### Core workflow and intended experience

Walk through one complete task from where someone starts. In a delivery game, they get a parcel, choose a route, find out whether the parcel made it, and decide what to do next. I want to write down where the player gets to make a choice and what the game tells them along the way. Later I can watch someone take a route and see whether they picked it for the reason I thought they would.

At the main choice, write down what the player can tell before acting, what each option could gain or cost them, and what they learn from the outcome. In a discovery puzzle, a clue can lead to one good answer. If the game promises a tradeoff, walk through a situation where each option makes sense.

Use Schell's Elemental Tetrad to look at the same moment together. Which rule produces the consequence? What gives it meaning in the story or situation? What can the player see or hear that helps them understand it? What do the controls and technology need to make possible? On the Dock, the rain makes a wet parcel plausible, the puddle and boardwalk show the routes, one step into the puddle changes the parcel, and the map and feedback need to stay clear at phone size. [Jesse Schell, The Art of Game Design](https://schellgames.com/art-of-game-design)

### Rules and behavior

A mechanic is a rule we can put into play. I write down what the player starts with, what they do, what changes, and how they find out. If they can fail, the rule also needs to say what they can do after that. Add the touch and keyboard details where they differ. A person or agent building the rule should be able to try it and know what result to look for.

### Screens, scenes, and dependencies

For a site, outline the pages, what people can do on each one, and the content or systems they depend on. For a game, I give each scene a rough outline so I can see what it introduces and what the player should already know. The outline is also where I note which rules, art, and sounds that scene needs. When we sit down to assemble it, we can write the full scene script with its dialogue and transitions. By then we know which pieces we're putting together.

When the promise depends on repeated play, walk through an early loop and a later one. Name what the player learned, earned, or spent, what changes the next choice, and where they can finish satisfied or decide to come back. Use those beats to decide what the scene order needs to teach or introduce. For a one-delivery game like the Dock, walking through the handoff and retry or exit is enough.

### Personal and shared spaces

If the game mixes private scenes with shared online spaces, write the transition as a rule: what carries across, who owns that state, and what happens if joining fails or a player leaves. For example, someone might leave a personal home for a shared adventure and return with an earned discovery. Their pause, dialogue, or return must have a defined effect on the other players. Use the [multiplayer chapter](#multiplayer--multi-user-support) to plan a small proof before building the rest of those scenes.

### Open design decisions

I keep the questions that still affect the game close to the rules they touch. Maybe we're deciding between tapping a destination and holding a direction on a phone. Put both controls on the same short route and see where players hesitate or overshoot. The comparison gives us something to talk about before we write the control into every scene.

If a question about the defining action could change the rules, cues, or scope, try the smallest version that can answer it before building the art or scenes that depend on it. A paper map and a token can show what a player knows before choosing and what the rule gives them afterward. If the question is about timing, controls, or the feel of the action, make a rough playable version with enough of the cue and input to test that question.

While the idea is still open, try different ways to create the experience. When you're trying to learn why one version fails, compare one change at a time from the same starting state with the same task. Give an intended player a neutral task, watch what they do, and ask what led to their choice. Record what you keep, change, or still need to learn. Carry the chosen behavior into the existing [Development Sandbox](#development-sandbox) to check it with the actual runtime assets and rules.

If you're using a Wayfinder map, link the question here where it affects the workflow, rule, or scene. Once you settle it, write the decision, the reason, and the evidence in the chapter that owns that part of the project. Close the ticket with a link to that record. Use a build ticket when there's an agreed change for someone to implement.

### Complete when

I can follow a task or turn through the document, try a rule and know what to look for, and find the screens or scenes that depend on it. Each open decision has a way to get an answer.

## UI & UX Design

### Work mode instructions

- **Explore** · Sketch several ways through the same screen or workflow. Choose one interaction to test at its smallest size.
- **Grilling** · Walk through the interface with the creator. Agree on what people need to see, where they act, and which cues or recovery controls matter on each target.
- **Plan** · Sketch the workflow at target sizes. List each screen, input, and state it must show. Name the authored buttons, frames, icons, and other assets Engine & Assets will need.
- **Concept Generation** · For games, use [Impeccable and ImageGen together](#make-the-interface-part-of-the-art) to develop the interface from the game’s visual direction. Show the main interface at full size. Use the detail panels for other screens, meaningful states or a compact layout. Record the fonts, placement and behavior needed to rebuild them. [Chapter concept board](concept-boards.md)
- **Build** · Build the screens and bind the authored art to the actions and states. Capture representative screens at the intended sizes and link them to the sketch.
- **Testing** · Watch a first-time user complete and recover from the task. Check layout, readable cues, focus, and the supported inputs. Save screenshots and the build tested.
- **Maintenance** · Keep the screen record and art links current. When a control or cue changes, repeat the affected first-use and accessibility checks.

### What to carry forward

1. Take the actions, decisions, and feedback from the walkthrough.
2. Make a sketch or prototype for the supported screens and inputs. Mark the cues and artwork needed for each state.
3. Walk the task and its recovery at the smallest target size. Save the prototype and what you saw. Send the asset list to Engine & Assets and return rule changes to Design Document.

When I look at a screen, I want everything on it to feel like it was meant to be there. If someone needs to check their progress, change something, or try again, put that within reach at the moment they need it. Start with what they came to do. Then look at where their eyes go, what feels natural to click or tap, and what tells them the action worked.

### Put the next action where people need it

Take one core workflow from the Design Document and sketch it from the first screen to the outcome. At each step, ask what the person needs to see, what they'll try next, and what they need to know after they act. Keep frequent actions and important status in view. Put the action next to the thing it acts on, and put a recovery action next to the problem it solves.

### Start screen

Design what players see when they open the game. Use the title, art, and motion to show what kind of game it is, and make the first action easy to find. Sketch what a new player sees and what a returning player sees when they have a saved game. Name where Play, mode selection, and Continue lead. If you use an opening animation, decide how someone can start or skip it. Check the title, controls, and focus at the smallest supported screen size.

### Credits screen

Decide how players open Credits from the menu and where they return when they close it. List contributors and carry required names, source links, and license notices from Engine & Assets and Audio Engineering. Use readable type and make longer credits easy to scroll on a phone. Try opening and leaving Credits with the same inputs players use in the game.

### Let the layout do some of the explaining

Use alignment and spacing to show what belongs together. Use size, contrast, and position to make the next step easy to spot. Keep the text short. A familiar icon can carry something people recognize, and a short label can help when they'd have to guess. Give people a way to get more detail when they need it. Keep the instructions and labels people need to understand the task or use it with assistive technology.

### Set standards for this project

Read [Joe’s Notes](joes-notes.md) and use [Impeccable](https://github.com/pbakaus/impeccable) to shape the workflow and review the result. Write down the choices that should carry from screen to screen, like where primary actions go, how spacing groups related controls, and how buttons, icons, and feedback look and behave. For a game, decide what players need to see while they play. For an app, decide what someone needs in view to finish the task they opened it for. Link to the project's existing design notes or components when they already explain the choice.

### Present chapter data

Start with what someone wants to find or do in Open Chapter. Put the chapter text, open work, or artifacts first according to that job. Use the project’s Markdown, Task List, and linked artifacts so the reader can trace a decision, assignment, or claim to its source. Preserve the full chapter and show a clear empty state when the project has yet to record the relevant information.

Use Impeccable’s `typeset` and `layout` guidance to give titles, sections, subheadings, prose, and controls a consistent hierarchy. Use Design Wayfinder when a live comparison would settle which information belongs first. For web review, use the Web Interface Guidelines skill to check keyboard controls, visible focus, readable text, and behavior at narrow widths. [Impeccable](https://github.com/pbakaus/impeccable), [Design Wayfinder workflow](game-development-playbook.md#try-one-live-design-decision), [Web Interface Guidelines skill](https://vercel.com/design/guidelines)

Check one real chapter with a long heading, one with little or no content, and a task with a recorded blocker. Open the same work on a wide screen and a phone. Follow an outline link, open a ticket from its ID, and return from an artifact to its place in the chapter. Repeat the keyboard path with large text and user-defined text spacing. [Chapter reader research](chapter-reader-research.md)

### Make the interface part of the art

When developing a new game interface or a new visual direction, use **Impeccable and ImageGen together** during Concept Generation. Start with the game's approved references, playfield and player actions. Use Impeccable to plan what players need to see, the order they see it, how much space the controls can occupy, and how each state should read at the smallest supported size. Ask ImageGen to draw complete interface concepts over a representative gameplay screen. Specify the materials, lettering, icons, control shapes and visual references that belong to this particular game.

Compare the concepts at play size with the same game, screen and starting state. Use Impeccable again to decide what to keep and where the artwork obscures play, makes actions hard to distinguish or weakens feedback. Refine the chosen concept in ImageGen with that feedback. A hockey game might use a screen-printed pinball marquee, dot-matrix scores and a flipper-style apron. A soccer game might take its cues from a particular ground’s scoreboard, matchday signage and touchline equipment. Choose the visual references for each game from its own direction.

Use a representative screen to show progress in reviews, even when the work changes a different part of the game. Label whether it is a concept or a running build. See [Show me progress through the UI](joes-notes.md#show-me-progress-through-the-ui).

Keep the full-screen concept board, prompts and reviewed states with the project. Record what the creator chose and why. Carry the chosen artwork into Engine & Assets as separate pieces with matching state variants. Use real controls, keyboard focus and game-state bindings when building it. Verify the result in the sandbox with actual input on the supported screens.

I want the menu to show what kind of game I've opened. Draw or generate the art for every button, icon, HUD panel, and menu frame, and save it with the project. Use the same approach for the designed controls and frames in an app. Put the pieces on the sketch and write down the states people need to recognize, such as pressed, selected, disabled, or on and off. Reuse one piece of art anywhere it does the same job.

Load that artwork into the interface. Use the engine or web code for layout, input, focus, and behavior. Code can animate a lightning flash and swap in a lit frame. The button face and the frame still come from the art files. Keep labels readable and controls usable with the supported inputs.

For each item or object that appears in a menu or inventory and in play, plan two pieces of art. Show a full static illustration in the menu so players can study the details. Use a matching compact sprite or icon that players can recognize at gameplay size. In a fighting game, the inventory can show the sword’s blade, guard, and grip in detail. In the match, players should recognize that same sword in the fighter’s hand. Mark both uses on the sketch and send them to [Engine & Assets](game-bible-guide.md#engine--assets). [See the sword at both sizes](game-bible-guide.md#fighting-game-sword-example).

### Generate resting and pressed button artwork

Generate both faces of every illustrated button from the approved mockup. Ask for separate assets with the same canvas size, outer edge and alignment so the button stays in place when pressed. Draw the words and symbols into the faces when they are part of the approved artwork. Use the sample below in future mockup prompts to show how the two states fit together, and use the new game’s own art direction for the design.

[![Five pairs of actual arcade button assets. Each row shows the same Back, Reset, Lineup, Near Feed, or Far Feed button at rest on the left and pressed on the right.](interface-art/button-states.webp)](interface-art/button-states.webp)

These are faces exported for the game. Open the sheet at full size to see how the rim holds its position while the face sits deeper when pressed.

Put the artwork on a native button or link with an accessible name and visible keyboard focus. Keep changing values like scores in live text. Show the pressed face while the player holds the control and restore the resting face on release or cancel. Keep the hit area fixed. Test the swap and the action at mobile play size using the inputs the game supports, including holding, releasing and cancelling.

### Try the design on the intended screens

Walk through a sketch or clickable prototype at the screen sizes you plan to support. Check what changes when the layout gets narrow and how someone reaches the same controls with the inputs the project supports. Write down what you need to prove in the sandbox and what you need to observe in a playtest. When the workflow is running, check readable text and contrast, visible keyboard focus where supported, and whether someone can complete the task and recover without coaching.

Use [Design Wayfinder](game-development-playbook.md#try-one-live-design-decision) when you need to use the actual interface to make the choice. Pick one question and build just enough to try it from the first action to the visible result. If you're comparing two options, give both the same task and starting state. Check the supported screens and inputs, then have the person making the decision try it. Save what they chose and why here, and carry the behavior into a sandbox case and a playtest where it matters.

### Complete when

We have a sketch or prototype of the main workflow at the intended screen sizes, with project-specific standards for layout, controls, and feedback. We’ve named the artwork and states each control or frame needs, including both views of items that appear in a menu and in play. We know what to check in the sandbox and playtest. A first-time user should be able to find what they need, tell what happened after they act, and get back on track without someone pointing out where to go.

## Engine & Assets

### Work mode instructions

- **Explore** · Compare the smallest engine or asset experiments that could show where the intended experience breaks down.
- **Grilling** · Agree on the target and visual direction and identify the first interaction that will prove the engine and key assets fit the project.
- **Plan** · Choose and pin the engine version. Inventory the runtime assets for that interaction, with sources, states, owners, and what to verify at game size.
- **Concept Generation** · Show the intended runtime composition and the assets or technical views it needs. Label intended scale, variants, anchors and source requirements. [Chapter concept board](concept-boards.md)
- **Build** · Create or import the assets and wire the first interaction. Record the clean launch command, link the files, and capture how the assets look in the engine.
- **Testing** · Launch from a clean checkout on the intended device. Exercise the assets at play size, including any alignment, draw order, collision, and state changes the scene needs.
- **Maintenance** · Record asset replacements and dependency changes. Check the affected scenes and keep the source, credits, and launch instructions current.

### What to carry forward

1. Take the visual direction and the assets and states named by Design Document and UI & UX Design.
2. Make the smallest engine-ready set that can show the interaction. For usable scenery, keep a spreadsheet and load the independent objects alongside the character’s matching actions.
3. Launch a clean checkout and capture the pieces at game size. Link the inventory and runnable files to Development Sandbox and the scene events to Audio Engineering. Revisit the visual direction or UI sketch if the pieces no longer fit.

I want to get a piece of the game running while the setup is still easy to change. A little map with a character and one object can tell me whether the engine can handle our controls and give the player the feedback we want. Once I can see that interaction, I have something to build the rest of the assets around.

### Engine and launch instructions

Write down which engine and version you're using, the devices you plan to support, and what someone needs to install. Then give them the command or link that starts the game from a clean checkout. I want someone opening the project for the first time to be able to follow the README and see the same interaction I see.

### Maps, characters, objects, interface, art, and sound

I make the asset list by walking through the scenes and asking what the player will see, hear, or touch. If an icon tells them the parcel is wet, I need both versions of that icon and a place in the game to look at them. Link each asset to the scene or rule that needs it. That's how I figure out which art or sound I want to get into the game first.

I like the main screen to show the few things players need to keep track of. You can see the parcel and its condition while you move. Use icons and short words for things players check often, and give them a way to open the details by hovering, focusing with a keyboard, or pressing and holding. A game that depends on reading will need more text on screen. For this one, longer explanations can live in How to Play or with the item.

### Turn the vision art into game assets

Bring the actual Vision & Scope art and the UI & UX sketches into this chapter. For each main asset in the playable scope, identify the reference, make or import the runtime file, and embed an image showing the result. The asset list should name the scene, source, file the engine loads, and what passed or still needs work. For a game, include the main environments, characters, props, and interface states. Try them in the real engine at play size. Check that the character reads against the room, that interactive props line up with their controls, and that the art fits the chosen perspective and palette.

### Build the sprite sheet and animation map

For an animated character, plan the full action set for their role before making the sheet: resting idle and blinking, required movement, interactions, postures and reactions, plus two or three personal habits. A walking strip alone does not make a complete character sheet. Little variations can include a fidget, swinging feet while seated, or taking out a personal item after a longer idle wait. Keep the required directions, timing, interruptions, and return poses in an action table. Use one chosen character frame as the visual reference, then create each animation as a coherent strip with consistent proportions, palette, and foot position. Keep the original source and export a transparent fixed-cell sheet or an atlas with frame metadata. A pose collection with uneven spacing needs an atlas or normalization before the engine can animate it reliably.

Follow the [sprite sheet workflow](sprite-sheets.md) to record frame names or indices, playback speed, looping, anchor, and collision shape. Load it as an animated Sprite, connect actions to the actual movement rules, and inspect the loop at game size. Check every required action and direction, stopping, turning, blocked movement, and transitions. Play long-delay habits through an action picker and natural idle waits. Movement and interaction must interrupt them immediately; cosmetic motion must not change gameplay or disrupt listening and other authored moments. Embed the sheet and a captured in-game result in this chapter; link the same files from the Sandbox. An attractive sheet is an asset draft until those checks pass.

### Make objects the player can use

List the objects the player can use and give each its own asset and engine object. Keep those objects out of the room background so you can position, hide, move, or replace them independently. Make one representative object and its matching character action together. For a chair, check where the hips meet the seat and where the feet land. For a bed, check where the head meets the pillow and how the body fits on the mattress. Start from the same standing character and world scale for both. Set the object origin, collision, interaction range, approach and exit points, pose anchor, and draw order. Compare their silhouettes at game size before making more objects.

Keep an editable asset inventory spreadsheet for this work. Give each asset a stable name and record its owning chapter, scene or action, source and runtime paths, dimensions at source and game size, and status. For an interactive object, record or link its origin, collision, approach and exit, pose anchor, draw order, and matching animation. Link a preview and the sandbox result from the row. Keep live coordinates in the game data and link to them where possible. The sprite sheet or atlas supplies frames to the engine. The spreadsheet helps contributors find the files and see which pieces fit and which still need a test.

### Prop sheets and variants

Give each prop its own sheet. Put the base prop in the first frame, then put one complete variant in each remaining frame. Name the variants by what changes. A chair can have a different paint color, a carved back and cushion, or a sleeping cat occupying its seat. A crate can be painted, reinforced, or left open. Keep decorative and interactive props on their own sheets so the game can place them independently.

Use fixed cells and a shared ground anchor. When you generate the same sheet in another art style, keep each variant in the same slot, at the same scale, facing the same way. A tree, chair, or crate should stay put when the game swaps its sprite. Select appearance variants through the level or item data. Tie states that affect play, like an occupied seat, to the game rule that selects their frame. Keep a cat as its own game object when it needs to move or respond independently.

The chair and crate below each have a base and 15 variants. Their 4 × 4 layouts use the same frame order and 128 × 128 cells in the 8-, 16-, 32-, 64-, and 128-bit style examples.

| Chair variants | Crate variants |
| :---: | :---: |
| ![Four rows of chair variants, including wood and painted finishes, upholstered seats, and chairs with sleeping cats](item-art/props/chair-128-spritesheet.png) | ![Four rows of crate variants, including painted, reinforced, open, filled, and snowy crates](item-art/props/crate-128-spritesheet.png) |

[Compare all five styles and inspect frames at 1×](item-art/props/prop-preview.html) · [Frame map and art sources](item-art/props/prop-source.md)

### Create and wire the interface assets

1. Walk the screens with the UI & UX Design sketch. List the artwork, its states, and the places that use it. Make or generate the pieces against the project's art direction. Keep the source and the files the build loads together or link them from the asset ledger.
2. Import the files as textures, sprites, or images. For a resizable frame, preserve its corners and stretch or tile the middle. Give each control a readable label or accessible name, a usable hit area, and visible focus where supported.
3. Bind the art to the real control and game state. Try the states and effects with the real input in the sandbox. Check that the right art loads and labels and hit areas still fit on the smallest target screen. Capture the result in the built interface. [Follow the Dock implementation](island-post/ui-art.md).

### Make matching menu and gameplay art

Start both pieces from the same master artwork or visual reference. Keep the item's recognizable silhouette, palette, and distinguishing details as you simplify the gameplay sprite or HUD icon. Give the full static illustration and the compact asset their own names and runtime paths in the asset ledger. Link the shared source, where each appears, and its display size.

If the item moves in play, plan its gameplay poses and animations by action and facing direction. Export a sprite sheet or atlas with the frame order, timing, return pose, and anchor. For the fighting-game sword, put that anchor at the grip and check that the sword stays aligned with the fighter’s hand through its swings. Pack compact frames into an atlas when that helps the engine load them.

Open the menu and play the scene with both assets loaded. Save a side-by-side capture at their intended display sizes. Check that the full illustration shows the details players need, the compact art reads against the playfield or HUD, and both look like the same item. Link the capture from the ledger and add the sandbox result once you’ve tried it there.

### Fighting-game sword example

| Inventory illustration | Gameplay sprite sheet |
| :---: | :---: |
| ![Painted sword with a silver-blue blade, curved gold guard, and crimson grip](item-art/sword-inventory.webp) | ![Sword equipment sheet with eight rows of six frames for a slash and an overhead chop in four directions](item-art/sword-spritesheet.png) |

The painted sword shows the blue blade inset, gold guard, and red wrap. Those features carry through the 48 gameplay frames. Each swing starts in guard, winds up, strikes, follows through, and returns to guard. The grip stays at the same point in each 64 × 64 cell so the sword layer can follow the fighter’s hand.

[Play both swings at 1×](item-art/sword-preview.html) · [PNG sprite sheet](item-art/sword-spritesheet.png) · [Frame map and art source](item-art/sword-source.md)

### Frostbolt spell example

| Spellbook illustration | Gameplay sprite sheet |
| :---: | :---: |
| ![Painted Frostbolt with a sapphire ice spear, diamond shards, and a frosty halo](item-art/frostbolt-inventory.webp) | ![Frostbolt sprite sheet with cast, flight, and impact frames for four directions](item-art/frostbolt-spritesheet.png) |

The spellbook shows the ice spear and its frosty halo in detail. In play, a small ring gathers at the caster, the blue spear travels toward the target, and pale shards burst on contact. Use separate sequences for cast, flight, and impact so the engine can start each effect at the caster, projectile, or contact point.

[Cast Frostbolt at 1×](item-art/frostbolt-preview.html) · [PNG sprite sheet](item-art/frostbolt-spritesheet.png) · [Frame map and art source](item-art/frostbolt-source.md)

### Asset locations and readiness

Keep the working file or its source where the next contributor can find it. Mark which pieces are placeholders, which are ready to use, and which still need to be tried on a target device. A sprite can look right on its own and still be hard to read on the map. Open it in the game and see if it does its job at the size the player will see.

### Complete when

Someone can start the game from a clean checkout and show one real interaction with the assets it uses on an intended target. The main runtime assets for the current playable scope come from its visual references, load in the engine, and appear in the chapter with the observed results. For items used in a menu and in play, both assets are named in the ledger and checked side by side at their display sizes. Resolve any missing main asset or failed fit before handing the scene to Development Sandbox. Track smaller remaining assets with their next check.

## Audio Engineering

### Work mode instructions

- **Explore** · Explore different cues for one moment, including when silence or a visual cue fits better. Try them in context.
- **Grilling** · Agree on what the person should hear, which sounds carry information, and what they can see or use with sound off. Decide where music or silence serves the experience.
- **Plan** · Make a cue and dialogue list for one representative encounter. Record the triggers, stop rules, sources, permissions, and the listening cases to run.
- **Concept Generation** · Show the representative cue, listening case or media control in context. Use the panels for timing, different audio states, captions and the sound-off experience. [Chapter concept board](concept-boards.md)
- **Build** · Produce or source the files and wire them to the real events. Save the mix, caption or visual equivalents, and a repeatable listening case.
- **Testing** · Listen on the intended devices. Try a normal run, interruption, replay, and sound off. Record whether the words and cues stay clear and the loops stop where expected.
- **Maintenance** · Update source credits and repeat the affected listening checks after a mix, line, or engine change.

### What to carry forward

1. Take the representative encounter and its events from Design Document and the runnable engine slice.
2. Produce the cue list, representative mix, and settings, or record the decision to use silence. Link any source recordings and their permissions.
3. Try the same encounter with sound on and off, including interruption and exit. Send the cue files, inputs, and repeatable listening case to Development Sandbox. Return missing visual feedback to UI & UX Design.

Play one short scene and listen for what the player needs to hear. In a fishing game, I'd start with the tap on the line, the moment you can set the hook, and the splash when the fish comes up. A little wind can give you the feeling of sitting on the lake. Keep it low enough that you can still hear the bite on a phone.

### Spot the cues

Walk the scene from entry through success, failure, and retry. Give each sound a job. Write down the game event that starts it, what it should tell the player, and what should stop it. Mark which sounds repeat or loop, which need to cut through the mix, and which the release can do without. Give any information a player needs to act a visible or otherwise accessible equivalent.

### Plan the music

Make a music decision for each release, even if you want the whole game to go without music. Write down what music should do, where it plays, and where you want players to hear the place or the action on its own. Pick a style and a few qualities someone can work from, such as instruments, pace, and how busy the melody should be.

For each track, name what starts it, how long it runs, whether it loops, and how it changes or stops when the player pauses, retries, or moves to another scene. Set its level beside ambience, effects, and speech. If the music gets in the way of a line or a cue the player needs to act on, decide where to lower it or leave it out. Link the track and editable source and record who made it, what lets you ship it, and what credit to give.


### Build the sound effects

Start with a small set for one playable encounter. Record Foley, make the sound with synthesis, or find a recording you can use. For a fish landing, try a small splash and a wet slap as separate recordings. Listen to them with the landing animation. Keep the part of each recording that sells the motion, and trim the lead-in so the splash starts when the fish hits the ice. If a sound repeats often, try a few takes and compare them in a run with rapid input.

For ambience, record or assemble enough material to carry the scene. Edit the loop join and play several cycles of the actual export. Listen for clicks, gaps, or a sound that calls attention to itself every time the loop starts over.

### Where to find free sound effects

Start with the sound you need to hear. Search for “wooden door latch” for a podcast scene, “soft confirmation chime” for an app, or “small water splash” for a video or game. These libraries let you browse or download recordings for film, podcasts, videos, presentations, websites, apps, and games. Check the terms for the file and how you plan to publish it.

- **Freesound** is a good first stop for everyday sounds, Foley, and field recordings. Each upload shows its license. Sign in to download the original. Try the short CC0 splash to see what a sound page gives you. [Browse Freesound](https://freesound.org/) · [Downloadable splash by qubodup](https://freesound.org/people/qubodup/sounds/737234/) · [Freesound license guide](https://freesound.org/help/faq/#what-do-i-need-to-do-to-legally-use-the-files-on-freesound)
- **Pixabay** has a searchable library for effects such as chimes, ambience, and transitions. Its content license allows free use and editing without required credit, subject to its restrictions. It limits standalone distribution of substantially unchanged files. [Browse Pixabay Sound Effects](https://pixabay.com/sound-effects/) · [Pixabay Content License](https://pixabay.com/service/license-summary/)
- **Mixkit** is useful for quick edits, with effects for doors, footsteps, impacts, and transitions. Its sound-effects library offers free downloads for personal and commercial projects without required credit. Check the sound-effects terms for your use. [Browse Mixkit Sound Effects](https://mixkit.co/free-sound-effects/) · [Door recordings](https://mixkit.co/free-sound-effects/doors/) · [Mixkit licenses](https://mixkit.co/license/)
- **Sonniss** offers free bundles of recorded and designed effects. The bundle terms cover effects incorporated into personal and commercial projects, including films, podcasts, apps, and games, without required credit. Use the license in effect when you downloaded. Share the source link when someone needs their own copies. [Download the Sonniss bundles](https://sonniss.com/gameaudiogdc/) · [Sonniss bundle license](https://sonniss.com/gdc-bundle-license/)

**Start with CC0** if you expect to reuse a sound across projects or share the original file. For CC BY, include the creator, source, license link, and any changes in your credits. Reserve CC BY-NC sounds for projects that meet the license’s noncommercial terms. Check distribution terms separately if you're shipping a template, open repository, or sample pack. Save the sound's page, creator, license or version, and download date with the project. [CC0](https://creativecommons.org/publicdomain/zero/1.0/) · [CC BY](https://creativecommons.org/licenses/by/4.0/) · [CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/)

### Write and record dialogue

Write the line where it belongs in the scene. Give it an ID, the speaker, the exact words, the trigger, and any delivery notes. Read it aloud against the action. A line like “Now, set the hook!” has to fit the moment when the player can act. A sharp cue can mark the opening while a longer line prepares the player before the bite. Write the caption or on-screen prompt with the line.

Get the performer's permission for the planned use. Record a few takes with consistent mic distance and enough headroom for a louder read. Mark the take that fits the character and timing. Edit distracting noise, trim the start and end, and listen again beside the effects. For a line that can repeat, decide when it may play again and what happens if another line starts, the player skips it, or the scene ends.

### Generate spoken dialogue locally

Use text-to-speech (TTS) to turn a script into audio. For new English dialogue, start with **Kokoro-82M through Kokoro ONNX**. It runs on the CPU and writes a WAV you can edit. The quantized model and voice file together are about 121 MB. After setup, the script and synthesis stay on your machine. Try **Piper** when you already have a voice that works for the character or need a smaller model. [Kokoro model card and Apache 2.0 license](https://huggingface.co/hexgrad/Kokoro-82M) · [Kokoro ONNX](https://github.com/thewh1teagle/kokoro-onnx) · [Piper](https://github.com/OHF-Voice/piper1-gpl)

#### Render a line to WAV

From a folder for your dialogue work, install the renderer in a Python 3.12 virtual environment and download the model and voices once. This setup was checked on an Apple silicon Mac. [Model and voice downloads](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.0)

```sh
python3.12 -m venv .venv
.venv/bin/python -m pip install kokoro-onnx==0.6.1 soundfile==0.13.1
base=https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0
curl -fL "$base/kokoro-v1.0.int8.onnx" -o kokoro-v1.0.int8.onnx
curl -fL "$base/voices-v1.0.bin" -o voices-v1.0.bin
```

```sh
.venv/bin/python - <<'PY'
import soundfile as sf
from kokoro_onnx import Kokoro

tts = Kokoro("kokoro-v1.0.int8.onnx", "voices-v1.0.bin")
line = "Try the lower boardwalk."
audio, rate = tts.create(line, voice="af_heart", speed=0.95, lang="en-us")
sf.write("mina-soaked.wav", audio, rate, subtype="PCM_16")
PY
```

Try two voices on the same line at similar volume. Listen for unclear consonants, names, pacing, and whether you can understand the words over the effects. Start with `af_heart` and compare `af_sarah`. Adjust punctuation or speed for another take, then listen in the scene before choosing. A transcript can flag a hard-to-hear word. Check it by ear on the speaker your audience will use.

For each chosen take, keep the line ID, exact text, voice ID, model version, speed, WAV, and caption with the project. Check the voice and model terms for your release. Get permission before imitating an identifiable person's voice.

### Prepare the files for the game

Keep the original recordings and editable masters. Name the exports by cue or line ID so someone can replace a take without guessing which file the game uses. Link the source, take, and build file in the cue list. Record the creator or performer, permission or license, and any credit that ships with the game. Mark temporary audio so it is easy to find before release.

Export in formats your targets play. Check timing and loop joins after encoding. Load short timing cues before the player needs them. Check the size and startup cost of longer ambience, music, and dialogue on the devices you plan to support.

### Wire and mix the scene

Play effects when the game accepts an action or changes state. For a timed prompt, use the same rule that turns on the visible prompt. Give loops and dialogue an owner that can stop them when you pause, retry, leave, or switch scenes. Set how loud the cues, ambience, music, and voice should be relative to each other, using the layers the scene needs. Listen to overlapping sounds, limit repeated effects, and leave room for the loudest moment. If the wind covers a line, lower it while the character speaks and listen to the return to normal. Add mute and any volume controls the release needs, and decide how those settings carry between sessions.

#### Make dialogue sound like it belongs in the scene

Start with what you would hear in that place between lines. Keep this background on its own track so it carries across lines and you can turn it down if it competes with speech. If the voice still sounds close to the microphone, turn it down a little and try a gentle cut to the highest frequencies. A nearby wall or deck can give you a short, faint reflection. Save longer reverb for places with a tail you would hear, such as a hall. Compare the processed line with the original at about the same loudness while the scene plays. Listen for the first and last words on the speaker your audience will use.

On the web, test a fresh launch and start audio from a player gesture. Keep play working if the browser blocks audio or a file fails to load. In Phaser projects, check the installed version's Sound Manager and who owns each loop across scene changes. [Phaser sound source](https://github.com/phaserjs/phaser/tree/v4.2.1/src/sound) · [Browser autoplay behavior](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay)

### Listen on the target

Use a named, resettable case from the [Development Sandbox](../#development-sandbox). Listen through a normal run, a failure, and a retry on the devices people will use. Check the phone speaker and headphones if both are in scope. Try rapid input, pause and resume, leaving the scene, and a muted run. For web builds, also check switching away and returning. Record the build, device, what you heard, and what still needs another listen. An automated check can count playback requests. Listen to the actual mix to judge timing and balance.

#### Listen to the scene, then isolate one sound

Play the whole encounter once. Pick a moment that affects what the player hears or does, such as a hook prompt that might disappear under wind or a word lost under music. Reset to the same moment and compare two versions with one change. To find out whether wind covers the hook cue, lower the wind and leave the cue, the phone and its volume alone. If you're comparing two edits of a spoken line, play them at about the same loudness so the louder take doesn't get an easy advantage.

Ask the listener what they heard before you tell them what changed. Then play the whole scene again. Keep the change if the cue reads more clearly and the background still feels like it belongs. Record the moment, the change, what the listener heard and what you kept. This is a game audio exercise based on [Jason Corey’s technical ear training](https://sites.google.com/a/umich.edu/jason-corey/technical-ear-training).

### Complete when

The release has a music plan, including a decision to go without music if that suits the experience. The cue list links game events to the sounds the build plays, with source and credit information. We can replay a representative encounter on the intended targets, hear the cues at the right moments, read any essential dialogue, and finish with sound off. Mute works, loops and lines stop where they should, and we have a listening record for the build. If the release calls for silence, record that decision and check the player can follow the workflow through its other feedback.


## Development Sandbox

### Work mode instructions

- **Explore** · List assumptions and edge cases. Pick the smallest resettable experiment that could change what you build.
- **Grilling** · Decide which mechanics, failures, and recovery paths you need to try before assembling the player scenes.
- **Plan** · List named starting states, how to enter and reset each case, what to do, and what should happen. Link each case to its rule and required assets.
- **Concept Generation** · Show the intended developer scene or test workspace and the controls for setting up, running and resetting representative cases. [Chapter concept board](concept-boards.md)
- **Build** · Build the developer entry point and exercise the cases through the same rules and inputs used in play. Link the runnable case and its evidence.
- **Testing** · Repeat the cases on the candidate build. Check reset, interruption, and repeated actions. Save results and any gap that still blocks a scene.
- **Maintenance** · Add a resettable case for a reported regression and keep development cases usable as the game and its assets change.

### What to carry forward

1. Bring in the actual rules, runtime art, controls, and sound for the playable scope.
2. Make named, resettable cases that let a contributor exercise these pieces with normal game input. Include failure and recovery wherever the rules allow them.
3. Record the observed result at play size with the build, target, and captures. Send passing case links to Scene Scripts & Playtests. Return a failed case to the chapter that owns the rule, asset, cue, or control.

While I'm preparing the release, I build one dedicated scene for development before I start assembling the scenes a player will go through. That's the sandbox. I want the mechanics, assets, controls, objects, and outcomes for this release within reach in that one scene. If I'm changing the way a wet parcel looks, I want to get straight to the puddle. The same goes for a menu, a piece of dialogue, or an object the player can use. I or an agent can try it, change something, and try it again.

Make it a playable simulation for developers. I want to move through the sandbox, walk up to an object or control, and use it to trigger the game's behavior so I can see what a player would see. In a game with HP, I could walk up to a “Die” button and activate it. The game rules take my HP to zero and I see the actual death scene.

I also want to use the sandbox to take screenshots for the wiki and to check the behavior we’ll showcase in the demo. If we can pull up a particular item, character, menu, or scene on its own, we can show what it looks like in the game without playing through a level to get there.

### Launch link or command

Give developers a direct way into the sandbox. It could have its own development entry point or open from a developer shortcut in a test build. Run the same game code the player scenes will use. Give cases named starting states so I can get to the right spot with the right items. Give me a Reset so I can go back to that same state and play the case again. Keep the launch and reset instructions where contributors already go to start the game.

### Scenario and expected behavior

Describe a case so another person can repeat it. Give them a starting state, an action, and something they can see or hear when it works.

For interactive scenery, start with the character and separate objects in a small test area. Use the same assets, scale, and interaction code the player scene will use. Walk around the object to check collision and what appears in front. Approach it with the normal controls, use it, and check the pose throughout its animation. Exit to a walkable spot, then reset and repeat. Move or hide the object in the sandbox to check that its use point and collision belong to the object and that the background contains no duplicate. Capture the approach and active pose at game size. Record a failed fit here and fix it in Engine & Assets before using that object in another scene.

### NPC roster and dialogue

If the game has non-player characters (NPCs), put a roster picker in the sandbox with every NPC in the release. I want to pick someone, walk up to them, and talk to them using the game's dialogue controls. Give me starting states for anything that changes the conversation, like what I'm carrying, what I've already said, or whether I finished a quest. Use those states and Reset to play every branch of each NPC's dialogue tree. Check what the character says, which choices appear, and what changes in the game after I choose one.

### Mechanics and other checks

Give every game mechanic in the release a playable case. Start with what should happen when I use it as intended, then try where the rule changes, what happens when it fails, and how I get another try. Test mechanics together when one changes the other. A parcel crossing a puddle is one case. Crossing it after wrapping the parcel shows whether wrapping changes the outcome.

Look at what the release asks the player to do and add cases for the parts they depend on. Use this list to decide what needs a check.

- **Controls and access.** Try the required actions on each supported control scheme and check any accessibility settings the game offers.
- **Menus and feedback.** Open and close menus. Exercise each required control and frame state. Check that the artwork, labels, animation, and sound give the right cues when the game state changes.
- **Objects and rewards.** Pick up, use, or spend an item. Try interacting again to see whether the game applies a one-time reward twice.
- **Transitions and recovery.** Check pause, resume, retry, and any handoff that depends on game state. After a retry, look at what resets and what the player keeps.
- **Progress and saves.** If the game saves progress, save from a known state and reload. Check what the game restores and what the player can do next.

### Build, platform, result, and evidence

Keep the build or revision, the device and controls you used, what you expected, and what happened. A screenshot can show a changed icon. A short recording makes more sense if you're trying to show that a menu opens and closes at the right times. Link the evidence where the person picking up the scene will look for it.

### Open failures and next checks

When something fails, write down the case and which scene or release work depends on it. If Retry puts the player back with the same wet parcel, the Dock still needs a way for the player to recover. After the fix, start from that same failed delivery and see what Retry does before updating the result.

### Complete when

A contributor can open the dedicated sandbox, play every release mechanic and each applicable check through the game's controls or sandbox objects, and reset each case to its starting state. If the game has NPCs, the roster picker gives them a way to play every branch of each release NPC's dialogue tree. Record passing results before assembling the player scenes, with enough detail for someone else to repeat the checks.

## Scene Scripts & Playtests

### Work mode instructions

- **Explore** · Explore alternate scene orders or prompts. Name what each might teach and where a playtest could distinguish them.
- **Grilling** · Walk through each scene with the creator. Agree on what the person comes in knowing, what they do, and what should carry into the next scene.
- **Plan** · Write each scene’s entry, actions, dialogue, outcome, and exits. Link the sandbox cases it needs and write the observations to collect in the playtest.
- **Concept Generation** · Storyboard the main scene or walkthrough. Show the setup, choices, expected outcome and what the observer records. [Chapter concept board](concept-boards.md)
- **Build** · Assemble scenes from verified pieces. Exercise each handoff through the normal player path and record the candidate and the playtest instructions.
- **Testing** · Give the intended audience a task and watch what happens. Record where they hesitate, what they learn, and which fixes need a repeat playtest.
- **Maintenance** · Update scene scripts and replay the changed journey after a fix or content update. Link the result and any new question to the chapter that owns it.

### What to carry forward

1. Take the passing sandbox cases and the intended scene order from Design Document.
2. Assemble one scene using those same pieces. Include its script, entry, consequences, recovery, and exit.
3. Play the full scene, then give an intended player a neutral task and record what they do. Send the playable scene and findings to Build & Play the Game. Reproduce a failing component in the Sandbox before revising it.

Once I've tried the pieces in the sandbox, I want to put them together and play one whole scene. The sandbox can show me the Retry button works. The scene tells me whether the player sees it when they're thinking about the delivery they just lost. That's why I like to finish a scene and watch someone play it before I build the next one.

### Scene script

Write the scene in the order the player experiences it. Where do they come in? What are they trying to do? Put the dialogue, prompts, and changes on screen where they happen. Follow the scene through each outcome and describe where the player goes when they finish, leave, or want another try.

### Mechanics and assets used

Link the scene to its rules in the Design Document and to the art, sound, objects, and interface it uses. Pull up their sandbox cases before assembly. Then play the scene with those same pieces in place and use the UI & UX Design checks for its main workflow. I might see the wet icon in the sandbox and miss it in the scene because it sits too close to the dialogue. That's something I can only check with the pieces together.

### Playtest criteria, observations, fixes, and result

Bring the player prediction from Vision & Scope and any early test from Design Document. Give an intended player a neutral task and let them try it before you explain the controls or the route. Note the build, device and input, what they did or said, and any help you gave. Then write down what you think explains the observation and what you'd keep, change, or test next. If they skip a branch, leave that observation open or run a separate check from that state.

Once you change the scene, ask someone who hasn't seen it to try that part on the intended controls when first impressions matter. They can show whether the change helped without remembering where you told the last player to look. Use [Game Quality Control](game-quality-control.md#set-the-bar) for the test criteria and [Engagement & Feedback](#what-people-said-or-did) for the observation record.

### Complete when

A player can go from the start of the scene to an outcome, recover where they need to, and continue or leave. Keep the observations and the result of the last check with the scene so the next person can see how it played.

## Build & Play the Game

### Work mode instructions

- **Explore** · Compare ways to open, install, and return to the project. Try the one most likely to reveal first-run friction.
- **Grilling** · Agree on how the intended audience will open, install, or return to the game and on what the launch must make available.
- **Plan** · Use [Auto Plan](auto-plan/SKILL.md) to map the launch decisions to chapter tasks for the current release stage. Draft the launch, packaging, and versioning steps. List supported targets, controls, and the first-run, continue, and update paths that apply.
- **Concept Generation** · Show the normal launch or install path and the scene or screen that proves the built product works. Visualize the other target or recovery states when they affect the handoff. [Chapter concept board](concept-boards.md)
- **Build** · Produce a versioned candidate with the pieces it needs to run. Save the build, source revision, and launch or install instructions.
- **Testing** · Open the exact candidate from a fresh browser profile or clean install. Complete the main journey and check saved progress and recovery where supported.
- **Maintenance** · Rebuild and package updates with their version and source revision. Keep launch instructions current and check the upgrade path from the builds players have.

### What to carry forward

1. Take the assembled scenes, applicable playtest fixes, and supported targets.
2. Produce a versioned package or staged browser build and steps to get from a clean checkout to that build.
3. Launch the exact candidate on each target and play the core route through its outcome. Link the build and results to Demo, Manual & Wiki. Send regressions back to the owning scene or component.

Once I can play the scenes on their own, I want a build I can hand to somebody. I should be able to open it the way they will and get all the way through what we're releasing. It's easy to miss a map that never made it into the export when the engine has been loading it from your project folder the whole time.

### Build targets and steps

Write down the startup scene, the platforms you're building for, the source revision, and the tool version. Keep the build command or export settings with the setup instructions. If somebody finds a problem, I want us to be able to open the same version and see it before we try to fix it.

### Package and launch

For an installable game, package the assets and dependencies with it and try the actual app or installer on a clean target. For a browser game, serve the production build at a test URL and open it in a fresh browser profile. The point is to start with what a player gets and see whether it has everything they need.

### Playthrough and evidence

Start a new game and use the controls you expect players to use. Finish a full turn, follow the scene transitions, and try getting back on track after a failure. If there's a save, quit and reopen the game to see if it picks up where you left off. Keep the build ID, package or URL, target, and what you saw. If you fix something, make a new build and repeat the affected parts of the playthrough.

### Complete when

I can repeat the build, open or install it on each target we're shipping, and play through the core loop. I have a record of the build that passed and can use it for the manual and screenshots.

## Demo, Manual & Wiki

### Work mode instructions

- **Explore** · Try several ways to help a newcomer reach one result. Look for where each example or hint helps.
- **Grilling** · Choose one task a first-time player can try and decide what help they should be able to find if they get stuck.
- **Plan** · Outline the demo entry and reset, the help topics, and what to capture. Link the scenes and sandbox cases that supply the real controls.
- **Concept Generation** · Mock up the demo entry and the reading or video format. Show what the user tries, how they get help, and what they should see when they finish. [Chapter concept board](concept-boards.md)
- **Build** · Build or publish the demo using the verified interaction. Write the help and capture the walkthrough or screenshots from the playable build.
- **Testing** · Have someone open the demo, try the task, find the relevant help, and return to the task. Check that the images and instructions match the build.
- **Maintenance** · Update the demo, captures, and help with gameplay changes. Repeat the path from a help page back to the playable task.

### What to carry forward

1. Take the verified build and passing cases that show the player promise.
2. Ship a small playable demo with help for completing, retrying, and leaving it. Capture the demonstrated build for the public walkthrough.
3. Watch a new user follow the help and complete the demo. Send verified links and captures to Release, Pricing & Marketing. Fix an unclear cue in UI & UX Design or the scene when it affects the game too.

Every project needs a demo people can try. Pick one useful thing someone can do from start to finish and use the controls, visuals, and rules they’ll meet in the project. I want someone to see what makes the project useful or fun and have a go at it themselves. That could mean delivering a parcel in a game, moving a card to Done on a sample task board, or finding and opening a resource on a website.

### Build the demo from the sandbox

Start with the cases you’ve tested in the development sandbox. Pick a workflow that shows what the project can do, and link to the passing checks for its main action, visible result, and likely recovery. Keep the build and target with those results. If you want to show something the team hasn’t checked, add a sandbox case and run it first.

Use the real controls, visuals, and behavior from those cases to put together a short, guided workflow. Give the visitor a starting point with what they need already in reach, such as a fresh parcel or a sample board. Let them act and see the result for themselves. Give them a way to retry, replay the demo, and continue into the project. Open the demo from the same link or menu a visitor will use and try the whole flow on the release candidate.

### Connect the demo, manual, and wiki

Walk through the task from start to finish in the manual or in-app help. Show the controls, what success looks like, and how to recover from a likely mistake. Link to the demo so someone can follow along.

Give an item, control, or rule its own wiki page when someone is likely to look it up. A page can teach one small action with an example, a screenshot, and a link to the relevant place to practice. Use the same names, icons, and examples across the three. If someone opens help mid-task, take them to the relevant step or topic and give them a way back to their work.

### Capture the demo for a trailer or walkthrough

Choose a few moments that show what someone does and what happens because of it. Capture them from the verified demo build. A trailer can show the action and payoff in a few shots. A walkthrough can stay with the task long enough for someone to follow the steps. Use the public demo link wherever you share the footage so viewers can try what they saw.

### Reusable demo template

Copy the [Demo, Manual & Wiki template](game-bible-template.md#demo-manual-and-wiki) for each workflow you want to showcase. Fill it in with a task, its passing sandbox cases, the public demo entry, the matching help, and the moments you’d capture.

### Grilling questions

1. **Audience and purpose.** Who will try this first? What task would help them understand what the project can do?
2. **Sandbox evidence.** Which checks show the action, result, and recovery working? What still needs a run before we show it?
3. **Hands-on practice.** What should someone do themselves? How will they tell it worked? How do they get another try?
4. **Help and handoffs.** What will they look up halfway through? Where does the practice link land, and how do they return to their task?
5. **Capture.** Which moments show the action and result? Can a viewer follow the link and do what they just saw?
6. **Proof.** What should a first-time user be able to do unaided? Which changes would send us back to the sandbox, the help, or the footage?

### Complete when

Record the passing sandbox cases and the release build, then watch a first-time user open the demo, complete the task, find the relevant help, and return to the task. Check that they can recover from a likely mistake and do the same kind of task unaided. Verify that you can capture the demo for a trailer or walkthrough and that viewers have a working link to try it. When a rule, label, or screen changes, check the affected sandbox cases and update the demo, instructions, screenshots, and footage that use it.

## Release, Pricing & Marketing

### Work mode instructions

- **Explore** · Compare plausible audiences, storefronts or distribution routes. Choose a small test for the biggest unknown.
- **Grilling** · Decide who the release is for, what they get, where they get it, and whether and how they pay.
- **Plan** · List the release checks, delivery steps, store or landing page assets, and who handles each step. Record the price, platform, and access decisions.
- **Concept Generation** · Show the proposed package, listing or landing page in context. Include the visuals for install, access, supported targets and the first release walkthrough. [Chapter concept board](concept-boards.md)
- **Build** · Prepare the release candidate, copy, screenshots, and delivery links. Set up price, access, or payment in the release channel when applicable.
- **Testing** · Verify the exact release link and what a person receives after opening, signing up, or paying. Check the published description against the candidate before shipping.
- **Maintenance** · Check the shipped links and access when the platform, price, or offer changes. Keep public copy and screenshots in step with the current release.

### What to carry forward

1. Take the candidate, supported targets, verified demo, and help links.
2. Prepare the delivery path, listing, and price or distribution decision for that candidate.
3. Use the intended delivery path as a fresh player, including payment if required. Record candidate ID and observed results. Give Contributor Training the shipped setup and send build or access failures to their owners.

I think about where a game might go and how people might pay for it while I'm working out the design. When it's time to release, I want those choices to match what we're actually ready to put in someone's hands. The page that gets them interested should give them a good idea of what they'll do after they click Play.

### Release scope, platform, price, and payment

Write down what people get, where they'll get it, and what it costs. A free Dock preview and a paid game with several routes give players different things to expect. If you're charging, try the purchase path and make sure the buyer can get to the game afterward. Keep the scope and the price with the release decision so the store page and the team describe the same offer.

### Readiness checks and release evidence

Save the build ID for the version you intend to ship. Start with a fresh player state at the intended delivery path and follow it through to a full turn in the game. Check the devices, controls, and access you're promising. I want the evidence tied to the build people will receive, since a new export can change what ends up in the package.

### Store copy, screenshots, pitch, and links

Describe something the player can picture themselves doing. Use screenshots or footage from the verified demo, write a short pitch someone else can explain in their own words, and check the links for trying the demo, purchasing when applicable, and finding help. After launch, open the public page and take the same path a new player would.

### Complete when

The release candidate passes on the targets and access conditions we promised. A player can get to it from the public page and find the help they need.

## Contributor Training

### Work mode instructions

- **Explore** · Explore ways a new contributor could finish one useful change. Find where the current handoff gets in their way.
- **Grilling** · Decide who will work on the project and what they should be able to change and verify on their first day. When several contributors need a say, use [questionnaire rounds](#coordinate-contributors-in-rounds) to work through shared decisions.
- **Plan** · Choose one real first task. List the access, setup, files, and checks a contributor needs to finish it.
- **Concept Generation** · Show how a new contributor finds the required files and opens a runnable case. Use the panels to illustrate setup, the first task and the evidence or review they return. [Chapter concept board](concept-boards.md)
- **Build** · Write the quickstart and walk the task from a fresh checkout. Link the runnable build, evidence, and the decisions needed for the work.
- **Testing** · Have a contributor follow the quickstart and complete the task. Fix the steps where they needed outside help and record the result.
- **Maintenance** · Keep the quickstart, access steps, and first task current. Repeat the exercise when setup, engine version, or contributor responsibilities change.

### What to carry forward

1. Take the shipped setup and the chapter links for a real small change.
2. Provide the setup instructions, a first task, and its sandbox and evidence links.
3. Have someone start from a clean checkout, make the change, and repeat its check. Revise the instruction at the step where they get stuck. Use the verified path for multiplayer or update work.

When I bring somebody into a project, I want to give them a real piece of the game to work on. I want the same thing when I'm handing it to an agent. If they can start the game, change something small, and show me what happened, I can see whether the project is set up for someone else to work in.

### Coordinate contributors in rounds

Use short, individual questionnaires when several contributors need to weigh in on the same decisions and you need to hear from each person before choosing what to do. Use the [Builder questionnaire style](#style-project-bible-questionnaires) when building the form.

1. **Set up the round.** Name the coordinator and who can make decisions. Agree on the channel contributors should use. If an agent coordinates an authorized exchange, have it introduce itself as an agent and use the agreed channel and scope. Give each contributor a form with the shared questions and any questions their role calls for. Send one round at a time.
2. **Give everyone enough context to answer.** In each form, include a factual update on what the coordinator is doing and a brief account of what each contributor is working on. If a role or next step is still open, say so. Label peer summaries as shared project context and explain that they show what teammates are working on and how their work relates to the round. Share the approved context with everyone involved, with detail suited to each role. Distinguish reported progress, proposals, open questions, and confirmed decisions.
3. **Save the exact round in the owning project.** Before sending, save the round as shown, including the exact question text, choices, note prompts, explanations, and recipient variants. Link it from the relevant chapter. Keep individual access links and submissions in the authorized private records. Give contributors a way to revisit their own answers, and give the coordinator one authorized place to see replies, pending responses, summaries, and decisions.
4. **Carry the answers forward.** As replies come in, enter confirmed decisions in the relevant project chapters and record who owns each open follow-up. Ask the next round about what is still open. If everyone agrees to try a practice handoff but gives different times, keep the handoff in the recap and ask which time works and who can run it. Share the updated, approved context with the group and keep earlier answers available to their authors. Agree on a first task and the evidence the contributor will bring back.

<a id="style-project-bible-questionnaires"></a>

### Style Builder questionnaires

Use the [questionnaire layout reference](questionnaire-layout.md) for the round picker, conversation, and bottom action on desktop and phone.

Match the Builder reader on every web questionnaire for the project. Use dark masthead chrome, a lavender title band, pale paper, dark ink, purple primary actions, and gold selected states. Keep Instrument Serif for display titles and DM Sans for controls and form text. Carry the style through the introduction, questions, review before sending, submitted answers and history, and coordinator review.

- Make the recipient’s name the strongest label on their form. Put the project and round below it, with a realistic time estimate that includes reading the context, answering, and reviewing before sending. Time a walkthrough of the actual round and allow for the choices and notes it asks people to consider.
- Put the question and choices ahead of supporting controls. Keep a short **Why we’re asking** note beneath each question, with its choices and optional note prompt. Explain what the answer will help the team decide or do. For example: “We’re deciding where to put the intake line so people waiting for repairs don’t block the work tables.”
- Give shared project context its own heading and a short caption. When a prior-round peer summary is available, use a distinct callout with the peer’s name and round in the title. Keep the recipient’s name more prominent, and make the callout usable by touch and keyboard.
- Move round or history selectors and tighten padding and gaps before reducing body text. Let long choices wrap and let the page scroll. Keep touch targets easy to tap.
- At 100% zoom, walk the real respondent and coordinator flows on desktop and on a short phone viewport. Confirm that the recipient is clear at a glance and check the context label, estimated time, and explanation beneath each question. Record which task elements fit before scrolling. Check long labels, touch targets, keyboard focus, and reflow at increased zoom.

### Setup, first task, and verification

Show the contributor how to launch the game and the sandbox from a clean checkout. Give them one task with an outcome they can demonstrate. If the task changes a scene, have them play the affected path and run the sandbox cases it relies on. Point them to where we keep the results so the next person can find what they tried.

### Decisions and references

Link the rules, scenes, assets, and checks that matter for the task. Include the reason behind a decision the contributor might encounter, such as making touch controls work differently so a finger leaves more of the map visible. A short explanation can save them from having to work out why the game behaves that way.

### Complete when

A new contributor can follow the guide, make a small change from a clean starting point, and show how they checked it. When the team uses questionnaire rounds, the coordinator can open the exact round from its chapter, show what context the contributors received, and point to recorded decisions and owners for open follow-ups.

## Multiplayer & Multi-user Support

### Work mode instructions

- **Explore** · Compare single-user and shared workflows against the need. Identify the simplest experiment that tests shared state.
- **Grilling** · Decide whether the release supports shared play or multiple users. If it is single-player, record the scope and mark the chapter N/A.
- **Plan** · For shared play, define what each person controls, who owns shared state, and what happens when someone leaves or disconnects. Plan one two-client case and the hosting checks.
- **Concept Generation** · Show the shared moment for each role, how they join, and how loss of connection or access appears and resolves. [Chapter concept board](concept-boards.md)
- **Build** · Build the smallest shared encounter and write how to start, join, and recover the service. Prove the encounter in the sandbox before assembling multiplayer scenes.
- **Testing** · Have two clients join, act together, disconnect, and return on the intended network. Verify shared outcomes and retained progress, and record any measured capacity.
- **Maintenance** · Check joins and recovery after changes to hosting or shared rules. Maintain the runbook and record incidents and fixes.

### What to carry forward

1. Take the shared activity and player count from Vision & Scope and the state and transition rules from Design Document. Work the small proof early when the release needs multiplayer.
2. Build the shared encounter and the hosting and recovery runbook for the current release, or record why it is out of scope.
3. Have two clients join, act, observe the same outcome, and reconnect on the intended network. Link results to the release and Updates & DLC. Return state bugs to Design Document and reproduce them in the Sandbox.

I want two people to be able to get into the same game, understand what they can do together, and finish something worth playing. That might mean sharing a screen on the couch, competing from separate computers, or meeting in a world that keeps running when they leave. Choose the experience first, then build the smallest version that proves it.

### Carry multiplayer through the earlier chapters

This chapter sits after Contributor Training and before Updates & DLC. If multiplayer belongs to the vision, work its requirements into the earlier chapters and prove one two-player encounter in the Development Sandbox before assembling the full game. Finish the hosting and operating work here, and repeat the release checks before publishing multiplayer. A game whose main promise depends on other players needs that evidence before its first release.

In Vision & Scope, choose player count, local or online play, cooperation or competition, and whether progress persists. In Design Document, name who owns shared rules, player identity, world state, and rewards. In UI & UX Design, sketch joining, player-specific controls and cameras, leaving, and reconnecting. In Engine & Assets, keep input, game rules, networking, and rendering separate enough to run the same encounter with two players. In the Sandbox, try simultaneous actions and a dropped connection. Keep each decision and result in its owning chapter, linked from here.

For a single-player release, record that choice and mark this chapter N/A. Possible future multiplayer is a reason to keep the rules understandable; it does not require building unused server infrastructure.

### Choose the mode and prove one encounter

| Mode | First thing to build | Evidence to keep |
| --- | --- | --- |
| Shared screen or split screen | Two input assignments, one simulation, shared or separate cameras and HUDs | Both players can join, act independently, finish, and restart without controlling each other |
| Online co-op / PvE | A room with two players and one shared objective or server-controlled opponent | Both clients see the same outcome, including when actions arrive together |
| Online PvP | A room with server-validated movement, hits, scoring, and round reset | Both clients agree on the winner; forged or repeated requests cannot create extra rewards |
| Persistent shared world | A small zone, accounts, saved progress, and a safe zone transition | Players leave and return with correct state; a server restart and restore preserve promised progress |

Build only the modes in scope. A two-player room is a useful starting point for a shared world, but it does not establish MMO capacity. Measure the population, update rate, and world size the release promises before advertising them.

### Keep the shared game on the server

For an online action game, clients send intentions such as moving left or attempting an interaction. The server checks them against the game rules and owns the resulting coordinates, health, inventory, scores, and shared outcomes. Give each player and object a stable ID. Keep connection IDs separate from persistent account IDs. Let clients draw the latest authorized state, smoothing remote movement where needed. If local movement is predicted, reconcile it against server results.

Write down world units, coordinate origin, map or zone ID, collision rules, simulation rate, and which information each client receives. Keep private information private. Save durable progress at defined boundaries; live coordinates can stay in memory between saves. A dropped connection should stop stale movement, release or reserve the player slot according to the reconnect rule, and never award a transaction twice.

For a browser game using TypeScript, I recommend evaluating an established authoritative room server before writing a custom protocol. [Colyseus's Phaser walkthrough](https://docs.colyseus.io/learn/tutorial/phaser/basic-player-movement) is one starting point. Pin compatible engine, server, and client SDK versions in the project and check their current APIs before copying examples. Local split screen can use the same game rules without a network service.

### Host locally, then move the same encounter online

Follow the [multiplayer hosting walkthrough](multiplayer-hosting.md). First prove two clients on one computer, then two real devices on the local network. For invited remote players, reuse the project's existing private VPN when available and verify the join path from outside the host's network. Document who starts the server, what address players use, what happens when the host sleeps or quits, and how access is removed.

When the game needs an always-on public host, choose a region, capacity, budget, and operator. Deploy the same tested server version, configure encrypted connections and persistent storage where needed, then connect the game to its new endpoint. Keep the setup, health check, logs, restart, backup, restore, update, and shutdown steps in a project runbook. Verify a real remote join before saying hosting works.

### Test the game people will share

Give the Sandbox named cases for independent controls, simultaneous actions, joining late, full rooms, leaving, reconnecting, server restart, and latency. Check the actual player count and devices promised. For split screen, check each camera and HUD at the smallest supported size, controller disconnects, and pause behavior. For online games, verify invalid movement, duplicate requests, unauthorized room access, and incompatible client versions. Persistent worlds also need a save-and-restore rehearsal, zone handoff, and load evidence. Public chat or player-created content needs reporting and moderation appropriate to that feature.

Keep a record with client and server revisions, devices, network conditions, participants, expected and observed outcomes, and remaining failures. Two tabs help debug; they do not replace a separate-device test. Give a newcomer the joining instructions and observe them joining, completing the encounter, leaving, and returning without coaching.

### Complete when

Every multiplayer mode promised for the release is playable from joining through a complete encounter and recovery on the intended devices and network. The recorded checks pass for shared outcomes, access, disconnects, and any persistent progress. Another person can follow the hosting runbook, check the service, and recover it. Claims about cloud hosting, player capacity, and persistence each have their own evidence. Otherwise keep the failed or unverified check open, or record N/A with the single-player scope decision.

## Updates & DLC

### Work mode instructions

- **Explore** · Explore what players might need next and how each change affects existing saves, support and updates.
- **Grilling** · Decide what sort of follow-up work belongs here and what promises earlier players keep when you change the game.
- **Plan** · Choose the affected release, changes, and compatibility checks. Identify the previous build and save or account state to use for comparison.
- **Concept Generation** · Show the normal update or content entry and the decisions users face before installation. Include compatibility, success, interruption and rollback or restore when they apply. [Chapter concept board](concept-boards.md)
- **Build** · Build the update and prepare the release notes. Add any migration or recovery the update needs and link the checks it must pass.
- **Testing** · Try the previous and new builds from a known starting state. Verify existing progress, new content, and recovery where applicable before shipping the update.
- **Maintenance** · Record the shipped version, what changed, and how you checked it. Use the same phases again when a larger update needs its own release.

### What to carry forward

1. Take a shipped revision, existing player state, and an agreed change.
2. Build or rehearse a small update against the prior release. Prepare its delivery, recovery path, compatibility check, and release notes.
3. Restart from an existing install or save and try the affected behavior and recovery. Link the verified change to Engagement & Feedback. Reopen the affected sandbox or release check when something regresses.

After a release, I want room to build more of the game. It could be a fix for people who already play or downloadable content (DLC) that gives them another part of it to explore. I work through the parts of the release process that the change touches, including what happens when somebody opens the new version with a game already in progress.

### Proposed changes, affected players, and release approach

Write down what changes, who gets it, and how they'll receive it. A fix to Retry might go to everyone with the base game. A new route might have its own access. If we're rehearsing the process, say what the rehearsal needs to prove. If we're shipping, say where a player will get the update and what they'll have when it finishes.

### Sandbox, scene, and compatibility checks

Start with the rules that changed and give them repeatable sandbox cases. Then play the scenes that use them. When the update touches saves, progress, or access, open the new build with data from the current release and see what a returning player can still reach. Write down which earlier checks you repeated and what made them relevant to this change.

### Manual, wiki, and release notes

Tell players what they'll see and what they need to do to use it. If you've moved Retry, check the demo and replace any pictures, directions, or footage that show the old location. If you've added a route, explain where to find it and who can access it. Open the help from the released build and check it against what a player gets.

### Complete when

The update or rehearsal passes the checks it affects, including the relevant paths for existing players. The manual, wiki, and release notes describe what players get in that version.

## Engagement & Feedback

### Work mode instructions

- **Explore** · Try different ways to ask for and observe feedback. Choose one that helps you understand what actually happened.
- **Grilling** · Decide whose experience you need to learn from, when you’ll talk to them, and what you want to find out.
- **Plan** · Choose the feedback channel, who reads and follows up, and where to keep the timestamped Feedback and Changelog files.
- **Concept Generation** · Show how people reach the feedback path and what the maintainer does with a report. Illustrate intake, evidence, resolution and follow-up. [Chapter concept board](concept-boards.md)
- **Build** · Set up the feedback path and records. Prepare the questions or observation prompts and run one rehearsal before inviting people.
- **Testing** · Try giving feedback through the real path. Check that the right person receives it, can trace it to the build, and knows who will follow up.
- **Maintenance** · Record conversations and follow through on the agreed changes. Link feedback to the decision or fix and carry an unresolved finding into the next release brief.

### What to carry forward

1. Start with what shipped, who it serves, and what people can do with it now.
2. Make a plan for who will talk with people, why, and what those conversations will look like.
3. Try one conversation and follow-up. Bring what you learn back to Vision & Scope when it informs the next release.

### Part 1 · Engagement

Once we've built the thing, I want to decide how I'll talk with the people who use it. I might check in with someone who just started, show a regular user something they can do with an update, or hear how people are making it part of what they already do. This chapter is about those ongoing conversations. Sales and marketing have their own chapter.

### Who I want to talk with and why

Name who I'm talking with and what makes the conversation worth having for both of us. Decide what I'll share, what I'd like to hear, and what I'd do with what I learn. For example, after someone tries the game on their phone, I might ask what they were trying to do when they stopped and show them where to pick up again.

### Where and how I'll talk with people

Pick a place they already use or can easily reach. Decide whether it makes sense to talk one-on-one, in a group, or in a public thread, and what I'll use to help the conversation along, such as a screenshot, a demo, or a few questions. Give people a way to reach me too.

### When I'll reach out and how often

Decide what starts the conversation, such as a first session, a shipped update, or a question somebody sends in. Set a frequency and amount of time I can keep up with. Name who reads replies, when they check, and who follows up. If someone else needs to help, keep track of who will get back to the person.

### Sharing moments people want to talk about

Think of a moment someone would want to show a friend, and give them a way to share it while it’s still fresh. In Bryan’s fishing game, a player could see **Share Catch** in their catch results. When they land a trophy fish, let the result pop and point to that same button while keeping **Continue** easy to reach.

Start the post with the fish, its size, and a picture from the game. Give the player space to change the caption or add what happened, and give their friends a link back to the game. Mock up both the draft the player edits and what their friends would see on X, Facebook, or Instagram. Try a Story with a link sticker on Instagram so someone who sees the catch can get to the game. Check what each platform lets you carry into its composer and make the copy or save step clear where the player needs it. The player reviews the draft and chooses when to post.

If the game is showing a YouTube video about the catch, offer a comment for that video. A draft might start with “I caught a 28-inch trophy walleye in the game!” Leave room underneath for the player to say how they did it or ask Bryan a question. Try **Copy comment and open YouTube** so they can paste it under the right video and post when they’re ready. YouTube’s API requires the player’s authorization to post a comment from the game. [YouTube comment API](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/insert)

In the prototype, give someone a regular catch and a trophy catch. See if they find sharing when they want it, can add their own words and can get back to fishing. Then have someone else open the game from the shared preview. Check that the YouTube draft leads to the video that was showing when the player chose to comment. Record where the player hesitates or loses the draft so you know what to change before building the feature.

### Part 2 · Feedback

Keep a Feedback Markdown file with the project. Use it for what people and agents say during development and after launch, including feedback that comes in outside the engagement plan. Append every item in entry order. Record the date and time it was entered with a time zone offset, the source, and the part of the project they were responding to. Quote their words when available or mark a summary as a paraphrase. Link any follow-up or decision to the entry so we can see what we heard and what we did about it.

Use [Feedback](feedback.md) beside Joe’s Notes in Tutorial for feedback about this shared projects. Link each project’s Feedback and Changelog files from its project. Add a timestamped changelog entry when you finish a meaningful change and link the feedback that prompted it.

### What people said or did

Write down the report or observation with the date, build, device, and the circumstances that matter. I want to be able to tell the difference between a player tapping the parcel icon three times and my guess about why they tapped it. Keeping their words or the actual action makes it easier to revisit the problem when we have another report.

### Patterns, urgent issues, and open questions

Look for problems that keep showing up and for a report that needs a quick response, like someone paying and being unable to open the game. If the reason is unclear, ask a follow-up or set up another playtest. Two people can say they couldn't retry and have gotten stuck in different places.

### What returns to Chapter 1

Bring a finding back to Vision & Scope with the evidence behind it. Write down what you want to change, why it fits the next release, and how you'll see if it helped. If you decide to keep the scope where it is, record the reason so you can come back to that decision as you learn more.

### Complete when

The engagement plan names who talks with whom, why, about what, through which channels and formats, and when and how often. The owner has tried a conversation and follow-up, or rehearsed them if nobody is using the release yet. Link the project's Feedback file and record what the feedback suggests for the project, the development process, or the next scope decision.

## Scaling

You've shipped something that works. Now you want more people to use it, more people to help run it, or more room to build on it. Before you decide what to add, pick one outcome you want to deliver more often and follow it from beginning to end. A shop needs to get the right order to the customer on time. An app needs to get someone through a real task. A game needs to give the player the experience you promised. If you know what a good result looks like at today's size, you have something to compare with as you grow.

### Work mode instructions

- **Explore** · Find the first constraint growth would expose. Compare fixes and choose a small trial with a stop condition.
- **Grilling** · Decide what to grow, for whom, and what people should still be able to count on. Ask what evidence would make it worth doing.
- **Plan** · Record the baseline and likely constraint. Pick one increment, a budget and quality floor, and an owner who can stop the pilot.
- **Concept Generation** · Show the smallest next trial, its operator path and the setup, checks and stop conditions needed to see whether it works. [Chapter concept board](concept-boards.md)
- **Build** · Make the smallest change that raises the limit. Give the operator the instructions and controls to run and stop the pilot.
- **Testing** · Run the pilot under representative conditions. Compare the outcome, workload, and cost with the baseline and rehearse recovery.
- **Maintenance** · Record whether to expand, hold, or back out. Check where work now piles up before choosing the next increment.

### What to carry forward

1. Bring the shipped version or operating process, the promise from Vision & Scope, and evidence from Engagement & Feedback. If you have interest but no evidence the intended people can get the outcome, test that first.
2. Keep the plan and result for each round in [Scale trial record](game-bible-template.md#scaling "Copy this record for each increment.") in the project overview. Put the next open check in the Task List.
3. Carry a changed promise into Vision & Scope. For the next round, start from the size and process you kept. Save failed trials as evidence of what happened.

### Run one scale trial

1. **Pick what will grow.** Name the change in units you can count: orders per week, simultaneous sessions, levels you can ship per month, or sites another team can operate. Choose one main axis for this round. Write down why the next group needs it and what actual use, repeat orders, playtests, or other observations support that judgment. For a new audience or location, name what makes the outcome work today, what can change locally, and what a new operator needs to deliver it. Test assumptions that may change there. [WHO and ExpandNet's scaling guide](https://www.who.int/publications/i/item/9789241500319) starts with evidence that a pilot works and asks what changes in the new setting.
2. **Measure the whole path.** Trace one unit from arrival to a usable result, including support, repairs, and returns when they apply. Record current demand, completed outcomes, wait time, defects, and the money or staff time each result takes. Use the same measures for the baseline and trial. Include busy periods and slower cases instead of relying on a daily average.

   For a paid product, compare revenue and variable cost per unit, then ask whether the extra sales cover added fixed costs. [SBA break-even guide](https://legacy.sba.gov/business-guide/plan-your-business/calculate-your-startup-costs/break-even-point) Check cash timing separately so you can pay bills before payments arrive. For a free project, agree on who funds the extra work and the time or money they can spend.
3. **Change what limits the result.** Find where work waits, fails, or needs the same person to step in. A line of work waiting is a clue. Try relieving the suspected constraint for one controlled batch and check whether more good work gets done or people wait less, including any new queue that shows up later. Start with the simplest change: remove a step, clarify a handoff, or give the limiting step more capacity. If too few people are coming, test how they find you before expanding delivery.

   If the work can run in parallel, write down what each copy needs, what it produces, and who handles exceptions. Ask someone else to run it. Keep shared dependencies in view: another packing bench still needs inventory; another game room still needs the login service. [Toyota's production system](https://global.toyota/en/company/vision-and-philosophy/production-system/) gives examples of following flow between steps and stopping when a defect would pass downstream.
4. **Try the next size with a way back.** Choose a batch or audience you can support. Give the trial enough time or volume to see the conditions your decision depends on, and decide what counts as enough improvement. Set a floor for the outcome and ceilings for cost, errors, and operator workload that matter to the project. Try ordinary work, a peak, and a likely failure.

   Name who will watch the results during the trial, which signal tells them to act, and how they’ll pause intake, turn off the change, or fall back to the previous process. Rehearse how they’ll take care of orders, saves, or other work already in progress. Use a comparable baseline or an unchanged group where practical. [Google SRE's canary guide](https://sre.google/workbook/canarying-releases/) shows how to limit exposure, compare results, and stop a software rollout.
5. **Decide and repeat.** Expand by another increment when the outcome and the limits hold and you have enough evidence for that next step. Record the highest volume you tested and the conditions you tested it under. Hold when you need more evidence or a different fix. Pause or back out when a stop condition trips, then take care of the people and work affected. Record what changed, what you measured, who reviewed it, and what now limits the result. The next constraint may be somewhere else.

### What this looks like

- **Business:** Suppose a shop wants to go from 40 to 60 weekly orders. Packing is already waiting on the owner to approve every label. Give a second packer the label checklist and the exception rule, then try one week at the higher cap. The second packer checks each label before dispatch and reports mismatches to the owner. If the stop rule is two address mismatches and the second turns up on Thursday, close new slots at the higher cap, correct the labels, and finish accepted orders using the previous check. Record where the handoff failed before trying again.
- **Software:** An appointment app wants to go from 20 to 40 concurrent bookings. Check the full journey through confirmation, including the case where two people pick the last slot. If the appointment store is the limit, adding web workers may leave the wait where it was. Test one change with realistic peak traffic and keep a way to slow new arrivals while preserving confirmed bookings.
- **Game:** To make more levels, time one all the way from design to an uncoached playtest. If the designer spends most of the week fixing unclear art handoffs, test an asset kit and a placement check on one more level before committing to ten. If the goal is bigger fights instead, try one larger wave of enemies and measure whether players can still move and react as intended. [Riot's Swarm engineering write-up](https://www.riotgames.com/en/news/the-tech-behind-swarm) shows how its team tested larger encounters and went back to the bottleneck as load increased.

### Complete when

When you run a trial, the project overview links the baseline and pilot evidence, records the target and actual result against the agreed limits, and names the owner and the expand, hold, or back-out decision. The operator can show how to stop the trial and recover affected work. Leave any claim beyond the trial conditions unverified. If you choose to stay at the current size, record the reason and what evidence would reopen the decision.

For the sources behind the trial and more examples, see [Scaling research notes](scaling-research.md "Primary sources and examples from business, software, and games.").
