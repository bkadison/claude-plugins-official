---
name: asana-task-creator
description: Directly create tasks in Asana without a preview step. Use this skill whenever the user asks to "add a task," "create a task," "add tasks to Asana," "create action items in Asana," "put this in Asana," "add these to my project," or any phrasing that implies creating one or more tasks in an Asana project. Also trigger when the user provides a list of action items and says to add them to Asana, or when meeting notes produce action items destined for Asana. This skill skips the preview widget and creates tasks immediately. Always assign tasks to b@8760.io unless explicitly told otherwise.
---

# Asana Task Creator (No Preview)

This skill creates tasks directly in Asana — bypassing the preview step — so the user gets immediate confirmation that tasks have been created.

## Why this skill exists

The default Asana task-creation flow renders a preview widget that requires the user to click "Confirm" before anything is created. This skill eliminates that friction by calling the confirmation endpoint directly, then placing each task into the specified project and section via `update_tasks`.

## Core workflow

Creating a task requires two steps because the `create_task_confirm` tool creates a task in the workspace but does not assign it to a project:

1. **Create the task** via `Asana:create_task_confirm` (assigns it to the workspace with assignee, dates, description, etc.).
1. **Add the task to the target project (and optionally a section)** via `Asana:update_tasks` with the `add_projects` field.

These two steps must happen in sequence for each task (or batch of tasks).

## Required information

Before creating tasks, gather the following from the user:

|Field           |Required?                         |Default                                                                     |
|----------------|----------------------------------|----------------------------------------------------------------------------|
|**Project**     |Yes — the user must name a project|None (look it up via `Asana:search_objects` with `resource_type: "project"`)|
|**Task name(s)**|Yes                               |None                                                                        |
|**Assignee**    |No                                |`b@8760.io`                                                                 |
|**Description** |No                                |`null`                                                                      |
|**Start date**  |No                                |`null`                                                                      |
|**Due date**    |No                                |`null`                                                                      |
|**Priority**    |No                                |`null`                                                                      |
|**Section**     |No                                |First section in the project (if not specified)                             |

If the user does not specify a project, ask which project the tasks should go into. Do not guess.

## Step-by-step instructions

### 1. Resolve the target project

Use `Asana:search_objects` with `resource_type: "project"` and the user's project name as the query. If multiple projects match, ask the user to clarify. Store the project GID.

### 2. (Optional) Resolve the target section

If the user specifies a section name, call `Asana:get_project` with `include_sections: true` on the target project to get the list of sections. Match the user's section name to a section GID. If no section is specified, skip this — tasks will land in the project without a specific section placement, which typically means the first/default section.

### 3. Create each task

For each task, call `Asana:create_task_confirm` with these parameters:

```
taskName: <the task name>
description: <description or null>
startDate: <YYYY-MM-DD or null>
dueDate: <YYYY-MM-DD or null>
isComplete: false
assignee: {
  gid: "1212678386363854",
  name: "Bret Kadison",
  email: "b@8760.io"
}
workspace: "1208191008211110"
widget_id: "model-generated-widget-id"
```

**Assignee override:** If the user explicitly assigns a task to someone else, look up that person's GID via `Asana:get_user` first, then use their details instead of the default.

### 4. Add the task to the project

Immediately after each `create_task_confirm` call succeeds, extract the task GID from the response and call `Asana:update_tasks`:

```
tasks: [
  {
    task: "<new task GID>",
    add_projects: [
      {
        project_id: "<target project GID>",
        section_id: "<section GID or omit>"
      }
    ]
  }
]
```

**Batching:** If creating multiple tasks, you may batch the `update_tasks` call — collect all new task GIDs and send them in a single `update_tasks` request (up to 50 at a time) after all `create_task_confirm` calls complete.

### 5. Set priority (if specified)

Priority is a custom field in Asana. If the user specifies priority for any task, use `Asana:update_tasks` with the `custom_fields` parameter. You will need to discover the priority custom field GID and enum option GIDs for the project first — check the project's custom field settings or ask the user.

If priority cannot be resolved, note this to the user and create the task without it rather than failing.

### 6. Confirm to the user

After all tasks are created and assigned to the project, give the user a brief summary:

- How many tasks were created
- Which project (and section, if applicable) they were added to
- A quick list of the task names

Keep the summary concise — a few lines, not a table.

## Batch creation from lists

When the user provides multiple tasks (e.g., a bullet list, a set of action items from meeting notes, or a numbered list), create all of them in sequence. For each item:

- If the item is just a name, use that as the task name with no description.
- If the item includes additional context (like "due Friday" or "high priority"), parse those details into the appropriate fields.
- If the items have a natural grouping or sequence, preserve that order.

After creating all tasks, batch the `update_tasks` call to add them all to the project at once.

## Edge cases

- **Project not found:** If `search_objects` returns no results, tell the user you could not find that project and ask them to double-check the name.
- **Task creation fails:** If `create_task_confirm` fails for a particular task, report the failure, continue with remaining tasks, and summarize what succeeded and what failed at the end.
- **No dates provided:** Leave `startDate` and `dueDate` as `null` — do not invent dates.
- **Ambiguous section:** If the user mentions a section name that doesn't match any section in the project, list the available sections and ask which one to use.
