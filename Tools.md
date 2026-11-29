# Tools

ARI acts through **tools**: small, specific actions such as reading a file, searching the web or adding a calendar reminder.

## Loaded on demand

Having every tool in view at all times would crowd out the conversation, so most tools are grouped and only loaded when they're needed. ARI can list the groups and ask for one. Some agents have the groups they use constantly loaded from the start, so they don't waste a step asking.

A group is only offered when it can work. File tools need a project or scratchpad. Git tools need a folder that contains a repository. GitHub tools need a connected GitHub account.

## The groups

| Group | What it does |
|---|---|
| **Filesystem** | Create a scratchpad, preview, read, list, search, find, edit and write files, and deliver a file to you as a download. |
| **Coding** | Build the current project to check an edit compiles. |
| **Git** | Status, fetch, pull, log, diff, add, commit, push, branch, checkout, stash and restore across a folder's repositories, which are found automatically. Also clone a repository into the project, from any host. |
| **GitHub** | Issues, pull requests, repositories, releases and Actions runs through the connected account. Only available in the admin's own chats in the app. |
| **Memory** | Search the brain, read, create, edit and delete notes, and see a note's connections. Every change is committed. |
| **Vault** | Search a project that is an Obsidian vault. |
| **Projects** | List, create, rename and attach projects, and set a project's folder. |
| **Calendar** | Add events (context ARI is aware of) and reminders (a task for ARI to carry out later), list them, delete them. |
| **Image generation** | Generate an image from text or from a reference image, and show it. Needs [image generation](Module-ImageGen). |
| **Web** | Search the web and read a page. |
| **Discord** | Message anyone and wait for the reply, close such a conversation, find and join voice channels. |
| **Subagents** | Hand a side task to a helper that works in the background. |
| **Persona** | Propose a change to ARI's own personality. See [Personality](Personality). |

Two tools are always present: one lists the groups, and one loads a group. On Dialogue threads outside Discord there is also a tool to hand a coding request over to the Code pipeline. It only works when the thread has a project attached.

## Subagents

For a side task that needs several steps, or to work on two things at once, ARI can start a subagent. It runs in the background with a limited set of tools: by default only ones that look and don't touch. Two can run at once per thread, each for at most ten minutes. ARI can wait for them, and a finished result that nobody waited for is handed back at her next step.

A subagent can never start more subagents or load extra tool groups, so it can't end up with more power than the thread that started it.

### Working in its own copy

When the thread has a git project attached, ARI can start a subagent **isolated**. It gets its own copy of the project (a git worktree on a branch of its own, such as `ari/agent-…-1`), so its edits can't clash with hers or another agent's. It has the file, git and build tools there, but not the shell, which would act on the main folder.

When it finishes, its report says what it changed. Nothing reaches your project until ARI merges it: she asks you first and shows the change, and if you say no nothing changes. If the merge would conflict, it is called off and the project is left as it was. She can also throw the work away, which removes the copy and its branch. The copies live in `Worktrees/` in the [app data folder](App-Data-Files).

## Limits in a single reply

A small model can get stuck calling the same tool over and over. ARI stops this in code, whatever the model does:

- Some tools have a ceiling per reply: one persona proposal, and up to 20 pictures. Asking for 10 pictures is fine.
- The same call with the same details is allowed twice (a retry), and refused the third time. Tools where repeating is normal, such as running a command again after a fix, checking a background job or re-reading a file, aren't affected.

A refused call tells her the limit is reached, and she carries on with the rest of the reply.

## Asking before dangerous actions

Some actions need your OK first.

- **Destructive git and GitHub commands**, such as a hard reset, a force push, deleting a branch, discarding changes, merging a pull request or deleting something on GitHub. A prompt appears with Deny and Allow once. If nobody answers within five minutes, or no one is there to ask (Discord, background work), the answer is no, and ARI gives you the exact command to run yourself.
- **Shell commands and code on the server** (`shell`, `run_code`) ask first too, unless the command is read-only, on your allowed list, or you switched on auto-approve. On a Mac, a command that runs **without you approving it** runs in a sandbox: it may only write in the conversation's project, its scratchpad, temp folders and the usual package caches (npm, pip, NuGet and the like). A command you approve when asked runs outside the sandbox, as before. Switch it off, or block its network access, in `sandbox_settings.json` (see [App Data Files](App-Data-Files)). On Windows and Linux there is no sandbox yet.
- **Shell commands** run on your own machine through [ARI Desktop](Module-Desktop) ask first. You can allow a command every time, except for dangerous forms (hard resets, force pushes, recursive deletes, `sudo` and similar), which are never remembered. The allowed list can be changed in your preferences.

## Editing safely

The file tools have guardrails so edits stay safe:

- A file must be previewed before it is read, and read before it is edited.
- An existing file can't be overwritten wholesale. It has to be edited line by line. ARI may rewrite a file she created herself in the same thread.
- Reading the same lines twice in one turn is short-circuited.
- A file can be reverted to how it was before ARI's edits in the thread.

### Undo a reply's file changes

Before any file tool writes, edits, deletes or moves a file, ARI keeps a copy of how it was, grouped by reply. A reply that changed files has an **Undo file changes** button under it. It puts back every file she changed in her last reply that changed files, and removes files she created. You can also ask her, and she uses `revert_edits` (which can go back several replies). This works in any folder, git repository or not, and survives a restart. Changes made by shell commands aren't covered. The copies are kept in `EditHistory/` in the [app data folder](App-Data-Files) and deleted with the conversation.

### Checking her edits

In a project, after each batch of edits, ARI checks the files she changed: TypeScript with the project's own `tsc`, Python by compiling it, and JSON by reading it. Any errors go straight back to her, so she fixes them before replying. After C# edits she is reminded to build the project, because a full build after every edit would be too slow. Nothing is shown when everything checks out.

## Skills

Skills are how-to notes: what to do and how, for one kind of job. ARI writes her own when she works something out, and reads them the next time. They live in `Skills/`, as a single `.md` file or as a folder holding `SKILL.md` and any scripts or files it uses.

ARI can also import a skill made for another agent, such as Claude Code, OpenClaw or Hermes, which share the `SKILL.md` format. Ask her to import a link to a `SKILL.md`, a `.zip`, a GitHub folder link or a folder on the server. She converts it: the other agent's tool names become hers (`Bash` becomes `shell`, `Read` becomes `read_file` and so on), and a note at the top says where it came from. You then see the converted skill in an approval prompt, and **it is only saved if you allow it**, because it is someone else's text that will go into her prompt. Scripts that come with it are run with the shell, so they ask first or run in the sandbox like any other command.
