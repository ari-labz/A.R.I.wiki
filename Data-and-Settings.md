# Data and Settings

## Where ARI keeps things

Everything that is yours lives in one **data folder** (`~/ARI` on macOS and Linux, `%APPDATA%\ARI` on Windows, `/data` in Docker), apart from the program, so updating or reinstalling never touches it.

- [Folder Structure](Folder-Structure): where every folder is on each system, and how to move them.
- [App Data Files](App-Data-Files): what every file in the data folder does, and what each backup contains.

This page covers the main settings file and the control panel.

## AriConfig.json

Each module has a block with an `Enabled` switch:

| Module | On by default |
|---|---|
| API (the web interface), port 5074 | Yes |
| LLM | **No**. The setup tour turns it on. |
| Brain | No |
| Discord | No |
| Voice, VoiceSynthesis, Listener | No |
| Calendar | No |
| ImageGen | No |

Most of these can also be switched from the Modules page of the control panel. The LLM and API modules need a restart to stop.

Other settings in the file:

- **DevMode.** When on, Engram never writes to the brain, so test runs can't change real memory. The `ARI_DEVMODE` environment variable has the same effect.
- **Recording.** Controls the detailed session records. See [Logs](Logs).
- **PersistedThreads.** The [Persistent Threads](Persistent-Threads) switch.

## The control panel

Admins use the control panel to change settings without editing files. It has pages for:

- **Modules:** turn modules on and off, and choose whether voice and image generation load when first needed or stay loaded.
- **Servers, Models, Agents, Pipelines:** the model setup. See [Servers, Slots and Agents](Module-LLM).
- **Brain:** backups, and how often Engram saves during a long conversation.
- **Persona, Conventions, Customisation:** ARI's personality, coding rules, logo and colours.
- **Dreaming, Calendar, Discord, GitHub, Image generation, Voice:** the matching features.
- **Users:** create accounts, reset passwords, end sessions, and see blocked IP addresses.
- **Settings:** Persistent Threads, dreaming, logging, automatic updates, and the settings backup.
- **Feedback, Debug:** ratings, and a view into what ARI is doing.
- **MCP servers:** tool servers that other AI apps share. Each one listed is started by ARI, and its tools become Ari's (for you only). Buttons add a ready entry for **Google Calendar**, **Gmail**, **CalDAV calendar** (iCloud, Fastmail, Nextcloud) or **IMAP/SMTP email**. Each is pinned to a checked version so an update can't change what runs. Adding one only fills the box: put in your own details (use an app-specific password, never your main one), then press **Save**. Once connected, Ari can use them in any of your conversations, including reminders and wake-ups.

## See also
- [Getting Started](Getting-Started)
- [Folder Structure](Folder-Structure)
- [App Data Files](App-Data-Files)
