# Thread lifecycle

How a conversation is born, lives and ends inside ARI: for contributors and plugin authors. The user-facing summary is in [Threads and Conversations](Threads-and-Conversations); this page is the full path, with where each step lives in the code (`ARI.LLM/LLMModule.cs` and `ARI.LLM/Scripts/Thread.cs` unless stated).

## 1. Where threads come from

Every thread has a **key**, and the key's prefix says where it lives:

| Key | Created by |
|---|---|
| `web-<id>` | the web app / desktop app, when you start a chat (`POST /api/v1/threads`) |
| `client-<id>` | a client connected over the WebSocket (the desktop app's own connection) |
| `dm:<personId>` / `dm:<personId>:<time>` | a direct message on a chat service such as Discord, or a conversation Ari opened with someone |
| `guild:<conversationId>` | a channel on a chat service shared with other people |
| `dream-<time>` | a dream (internal; never shown in the sidebar) |
| `__…` (e.g. `__reflect_…`, `__compact_…`) | short-lived internal threads for one model call (the Reflector, compaction summaries). Never stored |

A thread is created in one place, `GetOrCreateThread`, the first time something needs it. On creation it:
- takes the **context** the first message carries (the bound project and its folder overview). This is kept for the rest of the thread so the start of the system prompt never changes and the model's prompt cache keeps working;
- takes the persona picked in the app before the conversation existed;
- registers the tools that are always present (`list_tools`/`request_tools`, the "remember this" reflex, `propose_persona_edit` in chat apps, image tools when ready, `spawn_agent` for voice, `switch_pipeline`), plus the owner's pinned tools;
- belongs to the person who started it (`OwnerId`); only they and admins see it.

## 2. Which agent answers: pipelines

Each thread runs on one **pipeline**: Dialogue (chat), Code (the Coder), Speech (voice), Dream, or a custom graph pipeline.
- An explicit pin wins: picking Code in the app, or a thread bound to a repository project.
- Otherwise a thread keeps the pipeline it already has; a new one is Dialogue.
- Chat-service threads (`dm:`, `guild:`) are always Dialogue.
- **Voice and typing share a thread:** a spoken turn goes to the Speech pipeline and a typed one to Dialogue, in the same conversation.

Changing pipeline calls `Recategorise`: the thread is rebuilt on the new pipeline with its history, context and project carried over. Nothing is lost.

## 3. A turn

1. The message arrives (app, WebSocket, chat-service plugin through `Channels`).
2. Anything already running on the thread is cancelled; a running dream is interrupted so the live message comes first.
3. Recall gathers memories; the pipeline's agent runs its steps (model calls and tools).
4. **Messages sent while she's replying** are not lost: they wait in `Interjections` and are folded into the reply at the next step (and recorded in the chat log as sent "while ARI was replying"). They are accepted from the moment the thread is busy with a message, not only once she is writing, so a message sent while Recall runs or the prompt is still being read is queued too. If no agent picks it up before the reply ends, the pipeline adds it to the history, so the next reply reads it.
5. When the reply ends, `ExchangeCompleted` fires: the running summary and title update, the chat log line is written, and with Persistent Threads on the thread is saved.
6. Long turns are compacted: old tool output is shortened once the context fills (dreams instead replace their history with their own summary).

## 4. States and timings

`ThreadState`: **Unread, Active, Streaming, Inactive, Dormant, Deleted**.

| From → to | When | Constant |
|---|---|---|
| any → Streaming | a reply starts | |
| Streaming → Active | the reply ends | |
| Active → Inactive | no message for the person's usual reply time + 5 min (never under 5 min) | `RESPONSE_WINDOW_FLOOR_MIN`, `RESPONSE_WINDOW_BUFFER_MIN` |
| Inactive → Dormant | 5 min later | `INACTIVE_TO_DORMANT_MIN` |
| Unread → Dormant | a conversation Ari started gets no reply for 3 h | `UNREAD_GRACE_HOURS` |
| Dormant → Deleted | 60 min later | `DORMANT_TO_DELETE_MIN` |

Any message before deletion brings the thread straight back to Active.

## 5. Memory: nothing is deleted before it is remembered

- **Interval sweeps:** every few exchanges (the `TurnsBeforeSweep` setting) an active thread gets an Engram sweep without waiting to go quiet.
- **Dormant gate:** entering Dormant fires `BecameDormant`, which takes a snapshot of what Engram hasn't seen and queues it. A thread with nothing to save is marked processed straight away.
- **Delete gate:** at deletion time, if Engram hasn't finished, deletion waits and re-checks every 30 s (`DELETE_RETRY_SEC`); after 2 h (`DELETE_GATE_MAX_MIN`) it deletes anyway so a stuck process can't hold a thread forever.
- **Closing a thread yourself** (the close button): it disappears from the sidebar at once, a "closed" snapshot is queued for Engram, then it is deleted.

Sweeps run from a queue while Ari is idle, so they never hold up a reply.

## 6. The end

- **Deleted:** removed from the registry, its scratchpad freed, and a `threadDeleted` event sent to the apps.
- **Persistent Threads on:** an expiring conversation is saved one last time (`PersistedThreads`) and sent as `threadExpired`; the sidebar keeps it greyed and it can be reopened exactly as it was.
- **Hidden / renamed:** hiding is per person (`HiddenThreads`); a custom title stops automatic renaming.
- **Dreams:** a dream thread is deleted when the dream ends (it woke someone, ran out of subjects or slept); its record stays in the dream logs.
- **DevMode:** threads are kept in a throwaway folder emptied at every start.

## 7. For plugins

Plugins don't reach into threads directly. Through the SDK they get `Ari.Threads` (open, find, send, report, history) and hooks such as `OnUserMessage`, `OnReply`, `OnThreadOpened` / `OnThreadClosed` and `OnEngramSweep`. See [Plugin SDK](Plugin-SDK).

*Keep this page in step with `Thread.cs` and `LLMModule.cs`: a change to the states, timings, keys or sweep rules updates it in the same change.*
