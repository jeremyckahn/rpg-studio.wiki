# Projects and Saving

> **Important:** the editor keeps your project **in memory** until you save it. There is **no autosave**, and closing or reloading the tab does **not** warn you about unsaved changes. Save early and often.

A **project** is everything that makes up your game: its settings, database, maps and art and sound files. A project is just a folder of plain files; see [Project File Format](Project-File-Format).

## Ways to keep your work

| Method | Browsers | Use it for |
| --- | --- | --- |
| **File ▸ Save** / **Open folder…** | Chrome, Edge, Brave, Opera (anything with the File System Access API) | Day-to-day work. Edits go straight into a folder you choose, ideal for putting the project under Git. |
| **File ▸ Download project (.zip)** / **Import project (.zip)…** | All browsers | Backups, moving a project between computers, and the only option in Firefox and Safari. |

### Saving to a folder

1. **File ▸ Save** (Ctrl+S). The first time, the browser asks you to choose a folder and to allow access.
2. After that, **Save** writes only the files that changed. If nothing changed it says "Already saved".
3. The project name in the menu bar loses its **•** and shows the folder's name.

**Save to another folder…** makes a copy somewhere else and switches to it.

### Opening a project

**File ▸ Open folder…**, choose a folder containing a `project.json`. If anything inside is invalid (a broken JSON file, a map that points to a missing map, …) nothing is opened and the first few problems are listed, naming the file and field.

### Zip backups

**Download project (.zip)** produces `<project-name>-project.zip` containing the **whole** project including sprite sources. **Import project (.zip)…** loads one back. Zips that try to write outside the project (`../` paths) or expand beyond 512 MB are rejected.

### Starting over

**File ▸ New project** creates a starter project with one 20×15 grass map, a hero, a class, a potion and a skill. It replaces what is open **immediately**, with no confirmation.

## Browser support

| Capability | Chrome / Edge / Brave / Opera | Firefox | Safari / iOS |
| --- | --- | --- | --- |
| Editing, undo, export, sprite editor | Yes | Yes | Yes |
| Open folder / Save to a folder | Yes | No (menu items are greyed out) | No |
| Zip download and import | Yes | Yes | Yes |
| Install as an app (offline) | Yes | Limited | Add to Home Screen |

## What gets saved

Saving writes the project settings, the five database tables, one file per map, and every asset you added (`img/…`, `audio/…`). Deleted maps and removed assets are deleted from the folder too. Files in the folder that the editor does not know about (`README.md`, `.git`, …) are left alone.

Output is deterministic (stable ordering, two-space indentation), so Git diffs show only what you actually changed.
