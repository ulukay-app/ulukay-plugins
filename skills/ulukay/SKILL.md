---
name: ulukay
description: Work with the user's Ulukay notes, folders, tags and project tasks. Find existing items before creating new ones, file notes into folders, and update task status on the project board.
---

Use this skill when the user asks to capture, find or organize notes, or to create or update tasks in Ulukay.

## Find before you create

- Look for what already exists first: `search_notes` or `list_notes` for notes, `list_folders` for folders,
  `list_projects` and `list_tasks` for tasks. Creating a note, folder or task again makes a duplicate.
- When the user names a folder, project or task, resolve it by name with the matching list or search tool and use
  its id. If two items share the name, ask which one they mean.

## Notes

- `create_note` takes a title and the body. To put the note in a folder, use the folder's id from `list_folders`,
  then `file_note` if the note is not already filed there.
- `update_note` replaces the whole title and body. Read the note with `get_note` first, keep the parts the user did
  not ask to change, and pass the `expectedVersion` you read.
- `publish_note` creates a public link anyone can open. Only publish when the user explicitly asks for a public
  link, and say that the note becomes public.

## Tasks

- Find the project with `list_projects`, then the task with `list_tasks` (its `q` filter searches titles).
- Change status with `update_task`. Status keys: `backlog`, `todo`, `doing` (in progress), `in_test`, `done`,
  `cancelled`.

## What Ulukay does not do

- There are no delete tools for notes, tasks, folders, tags or memories. If the user asks to delete something, say
  it cannot be deleted from here and that they can do it in the Ulukay app. Do not archive, unfile or empty an item
  as a stand-in for deletion.

## Reporting back

- Tell the user what changed using names (note title, folder name, project and task title), not internal ids.
