# App Data Files

Every file and folder in ARI's data folder and what it is for. Where the data folder is, and how it fits with the other folders, is on [Folder Structure](Folder-Structure).

**Before you edit anything by hand:** stop ARI first. Most of these files are read once at startup, and several are rewritten while she runs, so an edit made while she is running can be lost or ignored. The control panel changes almost all of them for you.

**Missing files are fine.** The first time ARI starts, she fills in anything missing from built-in defaults, and many files only appear the first time the feature that uses them is used. After that your copy is never overwritten.

Throughout, *Settings backup* means the item is included in **Settings → Settings backup**; see [What's in a backup](#whats-in-a-backup).

---

## Server: settings

| File | What it does |
|---|---|
| `AriConfig.json` | The main settings: which modules are on and their options (ports, voice engine, idle times), Dev Mode, logging, Persistent Threads. See [Data and Settings](Data-and-Settings#ariconfigjson). |
| `secrets.env` | Values that `AriConfig.json` refers to by name, such as `${DISCORD_TOKEN}`, so secrets stay out of the main file. Left out of the settings backup unless you tick **Include keys and tokens**. |
| `Servers.json` | Your model servers: address, port, which model, context size, KV cache precision, slots and sampler settings. See [Running More Than One Server](Multiple-Servers). |
| `Models.json` | The models ARI knows about: their files (relative to the [models folder](Folder-Structure#the-models-folder)), download links, vision part, chat template. |
| `Agents.json` | Each agent (Dialogue, Engram, Coder and the rest): which server and slot it runs on, its prompt and its limits. See [How ARI Works](How-ARI-Works). |
| `Pipelines.json` | Custom pipelines built in the control panel. See [Pipelines](Pipelines). |
| `SamplerProfiles.json` | Named sets of sampler values you can apply to any server. |
| `llamacpp.json` | Where [llama.cpp](Folder-Structure#llamacpp) is installed, its version, and whether ARI manages it. |
| `Setup.json` | First-run state: whether the setup wizard and the tour are finished, and the one-time Setup Token. |
| `AutoUpdate.json` | The **Update automatically** switch and what the last automatic update did. |
| `reasoning-effort.txt` | The reasoning-effort dial. See [Reasoning Effort](Reasoning-Effort). |
| `tool_settings.json` | Each tool's switches from the control panel's Tools page: on or off, and whether it runs in the background. See [Tools](Tools). |
| `sandbox_settings.json` | The shell sandbox on a Mac: `enabled` (default on) and `network` (default on; off blocks everything except this machine). See [Tools](Tools#asking-before-dangerous-actions). Only there once you create it. |
| `prompt_budgets.json` | Optional. How big each agent's fixed prompt (instructions plus tool list) may get, in tokens, e.g. `{"Dialogue": 12000}`. Going over writes a warning to the log. |
| `command_allowlist.json` | Commands you chose to "allow every time" when Ari asked to run them. Shared by every project and conversation. |
| `plugin_catalogs.json` | The plugin catalogs offered in the plugin store: the default one, then any you added. |
| `Voice.json` | The default voice model for each voice engine, as chosen in the Voice tab. |
| `Dreaming.json` | Dream settings: on or off, and when. See [Dreaming](Dreaming). |
| `LookAhead.json` | The calendar's daily look at the week ahead: on or off, and which events it has already mentioned. |
| `GitHub.json` | The GitHub connection made from the control panel, and how Ari signs her commits. Holds a token, so it is readable by your user only. |
| `Discord.json` | The Discord connection. Holds the bot token, readable by your user only. See [Discord](Module-Discord). |
| `AssistantName.json` | What she is called, written and spoken (the spoken form is her wake word). Set under Customisation. |
| `username.txt` | Your display name. |

## Server: who she is

| File | What it does |
|---|---|
| `Persona.md` | Her personality: the default persona. See [Personality](Personality). |
| `Personas/` and `Personas.json` | Extra personas, one Markdown file each, and the index of which ones exist. *Settings backup.* |
| `SystemPrompt.md` | The functional half of her instructions: how she behaves, refers to herself and handles honesty. Separate from the persona so changing personality never breaks behaviour. |
| `Capabilities.md` | Anything you want to add by hand to what she is told about herself. What she can actually do is worked out each conversation from the tools that are really on, so you don't list it here. |
| `PrivacyPolicy.md` | How she reasons about what is private and how she says no. See [Privacy and Guests](Privacy-and-Guests). |
| `coding_conventions.md` | Your coding rules, read by the Coder at the start of every coding conversation. Edited under Conventions. |
| `AnimationRules.md` | The rulebook she checks animations against: the classic principles, plus what you teach her. |

## Server: accounts and keys

| File | What it does |
|---|---|
| `users.db` | Accounts, passwords (hashed) and sign-in sessions. `users.db-shm` and `users.db-wal` beside it are the database's working files; leave them alone. |
| `Keys/` | The key that signs sign-ins, and other keys ARI generates. Deleting it signs everyone out. Left out of the settings backup unless you tick **Include keys and tokens**. |
| `Push/` | Notification subscriptions for phones and browsers (`PushSubscriptions.json`) and the keys that send them (`VapidKeys.json`). *Settings backup.* |

## Server: memory

| Item | What it does |
|---|---|
| `Brain/` | Her long-term memory: Markdown notes, in folders by kind (people, places, events, projects, conversations…). Engram writes it; you can browse it in the Brain tab. See [Engram and Memory](Engram-and-Memory). |
| `Backups/` | Brain backups, one zip each, made from the Brain tab (and automatically before the brain is purged). The newest five are kept. |
| `MemoryQueue/` | Conversations waiting for Engram to save them. Empties itself as Engram catches up. |
| `BrainProposals.json` | The brain curator's suggestions (merges, types, links, corrections) waiting for you in the Brain tab. |
| `Reflections.jsonl` | A log of each correction the Reflector made to a reply. |
| `ReflectionProposals.json` | The Reflector's suggestions waiting for you: phrases to stop using, notes. See [Personality](Personality). |
| `ReflectionsAnalysed.txt` | How far the Reflector has read through `Reflections.jsonl`, so it never suggests the same thing twice. |
| `WakeHistory.json` | What recent dreams have already woken you about, so a dream doesn't raise the same thing twice in a week. |

## Server: conversations and work

| Item | What it does |
|---|---|
| `ChatHistory/` | A plain-text copy of each conversation, rewritten after every exchange. Zip it for a bug report. *Settings backup.* |
| `PersistedThreads/` | Saved copies of conversations that would otherwise expire, so they can be reopened. Only written while [Persistent Threads](Persistent-Threads) is on. *Settings backup.* |
| `HiddenThreads/` | Which threads each user has hidden from their list, one file per user. *Settings backup.* |
| `EditHistory/` | Copies of files from before ARI changed them, grouped by reply, so a reply's changes can be undone. One folder per conversation, deleted with it. See [Tools](Tools#undo-a-replys-file-changes). |
| `Worktrees/` | Copies of a project that isolated subagents work in, each on its own git branch, until the work is merged or thrown away. See [Tools](Tools#working-in-its-own-copy). |
| `Scratchpad/` | A temporary folder for each conversation, for files Ari makes while working. Deleted with the conversation. |
| `Projects/` | Projects whose files live on this server. Projects on your own computer stay there and are reached through [ARI Desktop](Installing-ARI-Desktop). See [Projects](Projects). |
| `Feedback/` | Replies you rated up or down, with your note and the turns that led to them. *Settings backup.* |
| `Calendar.db` | Events and reminders. See [Calendar](Module-Calendar). |

## Server: extending her

| Item | What it does |
|---|---|
| `CustomTools/` | Tools you or Ari wrote, and forked copies of built-in tools. See [Tools](Tools). *Settings backup.* |
| `Plugins/` | Installed plugins, one folder each. See [Plugin SDK](Plugin-SDK). *Settings backup.* |
| `Skills/` | How-to notes Ari writes for herself when she works out how to do something, so she can do it again: a `.md` file each, or a folder with `SKILL.md` and its files (how imported skills arrive). See [Tools](Tools#skills). *Settings backup.* |
| `Templates/` | Chat templates (`.jinja`) that a model in `Models.json` can use instead of the one built into the model file. *Settings backup.* |
| `Graphify/` | Data for the Graphify plugin, if it is installed. |
| `Plugins/websearch/searxng/` | Settings for the SearXNG container the Web Search plugin runs in Docker. |

## Server: look and setup history

| Item | What it does |
|---|---|
| `Branding/` | Logos uploaded under Customisation. Each replaces one built-in image everywhere, including the sign-in page. *Settings backup.* |
| `LLMConfigs/` | Saved snapshots of your setup (servers, models, agents, main settings, persona, conventions, calendar…), made and restored from the control panel. *Settings backup.* |
| `PromptBackups/` | Earlier versions of prompts you edited, so an edit can be undone. *Settings backup.* |

## Server: voice

| Item | What it does |
|---|---|
| `Voices/` | Voice models, one folder per engine (`KokoroRVC`, `StyleTTS2`, `IndexTTS`, `Orpheus`), with a folder per voice inside. Large. |
| `VoiceModules/` | The voice engines themselves. Each has its own Python environment and downloaded weights, set up by ARI the first time it is used. Large; deleting one makes ARI set it up again. |
| `External/` | Working files for StyleTTS2 training and for the Listener. |

## Server: logs and downloaded tools

| Item | What it does |
|---|---|
| `Logs/` | Every log: `SystemLogs`, `ChatLogs`, `DTILogs`, `DreamLogs`, plus one log per model server (`llama-<server>.log`). See [Logs](Logs). |
| `tools/` | Tools ARI downloads for herself inside `Server`; today that is the GitHub command-line tool (`gh`), with its own sign-in under `gh/config`. |

## Dev Mode copies

`Brain.devrun`, `MemoryQueue.devrun`, `BrainProposals.devrun.json` and `PersistedThreads.devrun` are what a [Dev Mode](Folder-Structure#dev-mode-copies) run writes instead of the real ones. Throwaway; safe to delete.

## Left over from older versions

Older versions of ARI kept some things here that nothing uses any more. If you see them, they are safe to leave or delete:

- `PersistentData/` (an empty folder)
- `Scripts/`
- `PersonaProposals.json` (persona edit suggestions are now kept in memory until you approve them in chat)
- `wwwroot/` inside `Server` (the web interface now ships in the install folder)
- `searxng/` inside `Server` (SearXNG's settings now live with the Web Search plugin)
- `tools/llama.cpp` inside `Server` (llama.cpp now has [its own place](Folder-Structure#llamacpp))

---

## Next to Server

| Item | What it does |
|---|---|
| `Models/` | Model files. See [Folder Structure](Folder-Structure#the-models-folder). |
| `Client/Projects.json` | The projects this machine knows about and where their files are. |
| `Browser/` | Ari's own Chromium for the browser tool (about 150 MB), downloaded on first use. `Browser/profile` is the one profile every conversation shares, so a site you sign her into stays signed in. |
| `tools/python/` | Ari's own copies of Python, downloaded when something first needs them, so nothing depends on the Python (if any) installed on the machine. |
| `tools/espeak-ng/` | The speech library some voice engines use, downloaded on first use. |
| `venvs/` | Python environments: `listener` (speech recognition), `voicesynth` (voice training), `documents` (Word, PowerPoint and chart tools), plus any a plugin makes. Deleting one makes ARI set it up again next time it is needed. |

---

## What's in a backup

| Backup | What it has | Where |
|---|---|---|
| **Brain backup** | The `Brain` folder | Zips in `Server/Backups`, made from the Brain tab; the newest five are kept |
| **Settings backup** | The settings files at the top of `Server` (including `users.db` and `Calendar.db`) and the folders marked *Settings backup* on this page. Not the Brain, logs, downloaded tools, voices, projects or scratchpads. `Keys/` and `secrets.env` only if you tick **Include keys and tokens**. | Downloaded from **Settings → Settings backup**; restored from the same place |
| **Everything** | The whole data folder | Stop ARI and copy it yourself |

Restoring a settings backup on a fresh install brings ARI back as she was, apart from her memory (restore a brain backup for that), and voices and models, which download again.

## See also
- [Folder Structure](Folder-Structure)
- [Data and Settings](Data-and-Settings)
- [Logs](Logs)
- [Getting Started](Getting-Started)
