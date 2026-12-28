# PMS Bases

Manage projects on top of the core Obsidian **Bases** plugin: kanban helpers, Gantt, calendar, project views, task cards, plan files and an optional AI chat.

Tasks are plain Markdown notes. Your data stays in your vault.

## Board

![Kanban board with status colors, due badges and grouped subtasks](docs/phases.png)

- Status colors and icons, late counter, WIP warning
- Due badges, priority and dependency markers
- Progress strip, collapsible DONE column
- Parent headers that group subtasks

## Gantt

![Gantt chart with dependencies and late tasks](docs/gantt.png)

- Dependencies, groups with percent done, late indicators
- Drag a bar to change dates; `start` and `due` are written only after you confirm
- Zoom, fold and export

## Calendar

![Calendar with tasks on their due dates](docs/calendar.png)

## Projects and tasks

- The plugin creates `All Projects.base` in the vault root (one row per project in the projects folder). Open it from the file list. If you delete it, it is created again when Obsidian starts or when you open **Projects and tasks**; turn this off in **Settings > Features > Keep All Projects.base**. It keeps the folder that was set when it was created
- Projects view, with cards to create a new project or a new task
- A project can be driven by its task cards or by a plan file (changes are previewed before they are applied)
- Each project has a project note with `pms_project: true`

## AI chat (optional)

- Uses your own API key: Claude, Gemini, OpenAI, OpenRouter, or another OpenAI-compatible service, including a local one
- Default and reserve connection, filter for free models
- Proposed changes are applied only after you press **Apply**

### Privacy and network

The plugin uses the network only for the AI chat and its setup (such as listing models). A question is sent **together with project files** to the provider you choose. Check that provider's terms before using it with sensitive data. API keys are kept in Obsidian's secret storage, not in your notes.

To find project folders, the plugin lists the Markdown files of your vault. This happens on your device.

### Desktop Agent

Off by default (**Settings > Features**). It writes requests as notes to be answered by a service running on your computer. That service is **not** part of this plugin.

## Requirements

- Obsidian 1.14.0 or later, with the core **Bases** plugin enabled
- The plugin relies on internal class names of Bases, so an Obsidian update may break parts of it

## Manual installation

Copy `main.js`, `manifest.json` and `styles.css` to `<vault>/.obsidian/plugins/pms-bases/`, then enable **PMS Bases** in **Settings > Community plugins**.

## License

[MIT](LICENSE). Author: Hugo Zanqueta.

Screenshots show sample data.
