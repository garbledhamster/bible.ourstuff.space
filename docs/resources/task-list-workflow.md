# Work through the Builder project Task List

Open **Tasks** in the project footer to see work across chapters. Use **Ready to work** to find open or ready tasks with an empty Blockers field. Use the chapter and assignee filters to narrow the list. Each private reader with task editing enabled saves this view to its project's `task-list.md`.

## Plan chapter work

Use [Auto Plan](auto-plan/SKILL.md) to add or update tasks for the project’s current lifecycle level and stage. Keep the source decision, desired chapter output, assignee, blockers, and completion check together. A chapter task can ask for a launch brief or a concept board before there is a development ticket to implement it. Keep an existing ticket link when it helps someone follow the work.

## Turn an agreed plan into work

1. Use `to-spec` to write the player or user problem, the agreed solution, the implementation decisions, and what proves the result. Save the spec in the project overview and link it from the owning chapter.
2. Use `to-tickets` for each independently verifiable implementation slice. Save each through Builder MCP and use its saved ID in any authorized tracker. Follow [chapter task and implementation ticket rules](project-bible/SKILL.md#distinguish-chapter-tasks-from-implementation-tickets) and link the records in both directions.
3. Write what the next agent should build, what they should read or look at, what truly blocks them, and how to verify the result. Put concrete steps in subtasks. Mark independent work as Ready and name the dependency for blocked work.
4. For a small side project, start with a slice that works from setup through result. Add the next slices through the same flow. Use references and prototypes to explain the work, and keep the project current when the plan changes.

## Pick up, update, and finish a task

Open a task and use **Add subtask** for each build instruction or check. Edit or check the steps and choose **Save task**. The parent task stays open until you verify the whole slice.

1. Read the project’s Task List and owning project chapter. Pick a task you can act on. If it has a blocker, check whether the named task, decision, or evidence has landed before clearing the blocker. Leave someone else’s in-progress work with them unless you are assigned to collaborate.
2. Set the task to **In progress** and add your name to **Assignees**. Keep the other assignees. Use the description and next action to record what you did, what you checked, and what someone can pick up next.
3. If work stops on a dependency, use **Blocked** and record the missing task, decision, or evidence in **Blockers**. Link the dependency if possible and say who can clear it when known. Use **Hold** for work paused by choice and **Cancelled** for work the project has dropped.
4. Use **Complete** after you verify the result. Keep the task in the list and link its evidence. For a meaningful project change, add a dated entry to the project’s `changelog.md` with what changed, how you checked it, and a link to the task or its evidence. Link the entry back from the task when it helps someone follow the change.

## Use Builder MCP for agent work

Read the project’s live tasks with `list_tasks`. Use `create_task` and `update_task` with the current revision and a unique operation ID. Use the existing ticket ID and keep the saved subtasks and assignees. Use `update_roster` for authorized roster changes. After a conflict, read the current Tasks before retrying. If MCP is unavailable, reconnect before making changes to project records. Follow the [standing instructions](project-bible/SKILL.md#standing-instructions-for-builder-agents) whenever you start, resume, or hand off work.

## Task List Markdown reference

These examples describe the stored format. Agents use the Builder MCP tools above for project edits.

```markdown
## Audio Engineering

- [ ] Check the mix on a phone speaker.

  **Blocked** · Compare the current Dock mix with music off and on.
  **Blockers:** [Package the phone build](release-checks.md).
  <!-- assignees: ["Joe","Kal"] -->
```

In a four-column task table, **Status** and **Next action** hold progress and the next step. The `<!-- task:… -->` marker stores the ID, kind, and completion flag. The flag is `1` for complete and `0` for open, held, blocked, or cancelled work.

```markdown
| Asset | Task | Status | Next action |
| --- | --- | --- | --- |
| | Check the mix on a phone speaker. | Blocked | Compare the mix. · **Blockers:** [Package the phone build](release-checks.md). <!-- assignees: ["Joe","Kal"] --> |
```

Use the assignees comment on a task for one or more names. Keep them in a JSON array. Use an empty array to clear assignments. To maintain the project roster, keep one name per line under `## Members`. If you rename or remove a name, update both the roster and every task that uses it. You can make the same changes in one save from the member picker.

```markdown
## Members

- Joe
- Kal
```
