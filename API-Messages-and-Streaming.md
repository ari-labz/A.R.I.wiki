# API: Messages and Streaming

Addresses are relative to `/api/v1`, and `{id}` is the thread's key.

## Send a message

`POST /threads/{id}/messages`

```json
{ "prompt": "How do I add a user?", "localPath": null, "safeMode": false }
```

| Field | Meaning |
|---|---|
| `prompt` | Your message. |
| `localPath` | Used by ARI Desktop: the project's folder on the user's machine. |
| `safeMode` | `true` blocks every file-changing tool for this thread. Send it on every message to keep it on. |

The response is a stream of server-sent events (`Content-Type: text/event-stream`). Keep the connection open until you see `[DONE]`.

If the thread is still answering an earlier message, the new message stops that reply (keeping what was written so far) and starts a fresh one. To add to the current reply instead, use [an interjection](#stopping-and-steering).

To read the conversation back, use `GET /threads/{id}/messages` (see [Threads](API-Threads#a-threads-messages)).

### Reading the stream

Every event is a single `data:` line followed by a blank line.

```
data: Hello

data: Hello! How can I help

data: Hello! How can I help you today?

data: [DONE]
```

Three things to know:

1. **Each event contains the whole reply so far, not just the new words.** Replace what you're showing with each event instead of appending.
2. **Newlines are written as the two characters `\n`.** Turn them back into line breaks.
3. **The text is the rendered reply, which includes markers** for things that aren't prose, such as `<!--ari-tool-start:read_file:…-->` when a tool starts. To show clean text, don't render the stream as it is. Treat it as a "something is happening" signal, then fetch [the messages](API-Threads#a-threads-messages) after `[DONE]` and join the `text` blocks of the last reply.

The control lines:

| Event | Meaning |
|---|---|
| `[DONE]` | The reply is finished. |
| `[CANCELLED]` | The reply was cancelled before it finished. |
| `[ERROR] <message>` | Something went wrong. The message is readable text. Sometimes followed by `[DONE]` and sometimes not, so treat the end of the stream as the end of the reply too. |
| `[SPLIT]…` | You interjected and the reply has been split into two parts. The text after the tag has three fields separated by the character U+0001: `before` or `split`, your name, and your message. |

Lines starting with `:` are comments (`: keepalive`, every 15 seconds). Ignore them.

**Not errors, but worth handling.** These come back as ordinary text events with HTTP 200:

- If no model server is running at all: `[ERROR] No model server is running. Open the control panel…`, then `[DONE]`.
- If a server is still starting, the request waits up to four minutes, then fails with `[ERROR] ARI's model server has not come online…`.
- A prompt that is far too large for the context window gets a normal-looking reply asking you to attach it as a file.
- An empty prompt with nothing attached returns `[DONE]` straight away.

Disconnecting does **not** stop ARI. The reply finishes anyway and is saved in the thread. To stop it, see below.

### Example

```bash
curl -N -X POST http://localhost:5074/api/v1/threads/$KEY/messages \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"How do I add a user?"}'
```

## Stopping and steering

| Call | Effect |
|---|---|
| `POST /threads/{id}/interrupt` | Stops the reply but keeps what was written so far. Your next message starts a new turn. |
| `POST /threads/{id}/interjections` with `{ "text": "…" }` | Adds your message to the reply in progress. It is accepted as soon as the thread is busy with a message, including while ARI is still recalling memory or reading the conversation; she reads it at her next step. A message she never got to is kept in the conversation for the next reply. **409** `Thread is not streaming.` when the thread isn't busy at all, so send a normal message instead. |
| `POST /threads/{id}/edits/revert` | Undoes ARI's file changes from her last reply that changed files: files she changed are put back and files she created are removed. `?replies=N` goes back N such replies. Returns `{ "summary": "…" }`. While a reply is running, that reply's own changes are left alone. |
| `POST /threads/{id}/typing` | Tell ARI you're composing a message. This keeps the thread alive and restarts its inactivity timer. Call it every few seconds while typing. |

## Files and attachments

There are two kinds, and they are kept apart.

### Files for the next message: `/messageAttachments`

`POST /threads/{id}/messageAttachments` as `multipart/form-data` with a `file` field.

Images and plain text only. Other types get **415**. The file is held until your next message (or interjection) and sent with it.

```json
{ "id": "…", "name": "notes.txt", "isImage": false, "mimeType": "text/plain", "content": "…", "promoted": false }
```

Text longer than 10,000 characters isn't attached to the message. It is saved in the thread's scratchpad for ARI to read, and the response has `"promoted": true`.

| Call | Effect |
|---|---|
| `GET /threads/{id}/messageAttachments` | List what's waiting. |
| `DELETE /threads/{id}/messageAttachments/{attachmentId}` | Remove one that is waiting. |
| `GET /threads/{id}/messageAttachments/{attachmentId}` | Download an attachment that was sent in an earlier message. |

### The thread's files: `/files`

The thread's working folder: its project folder if it has one, otherwise its scratchpad. Files ARI writes or delivers end up here too.

| Call | Effect |
|---|---|
| `POST /threads/{id}/files` | Upload a file (`multipart/form-data`, a `file` field). A `.zip` is unpacked. → `{ "name": "…" }`, or for a zip `{ "zip", "extracted", "skipped" }`. Binary types get **415**. |
| `GET /threads/{id}/files` | List the files: `[{ "name", "url", "isImage" }]`. `url` is a ready-to-use address for the file's content. |
| `GET /threads/{id}/files/content?path={relative path}` | Fetch one file. Pictures and video come back as themselves so they can be shown in a page; anything else comes back as a download. A path that leaves the folder is refused. |
| `DELETE /threads/{id}/files?path={relative path}` | Delete one. |

## Live status

Two streams let a client show what's happening without polling. A browser's `EventSource` signs in with the `ari_session` cookie; other clients send the `Authorization` header.

### One thread

`GET /threads/{id}/watch` (server-sent events). Sends the current state immediately and again each time it changes.

```json
{ "status": "thinking", "isCodeMode": false, "approval": null }
```

`status` is `idle`, `prefilling`, `thinking`, `typing`, `researching`, `generating`, `waiting`, `working`, or `remembering` (memory is being written). `approval` is set while ARI is waiting for permission:

```json
{ "id": "…", "title": "…", "command": "git push --force" }
```

Answer it with `POST /admin/threads/{id}/approvals/{approvalId}` and `{ "allow": true }` (Admin only). If it isn't answered within five minutes it counts as a no. When the thread is deleted you get `{ "deleted": true }` and the stream ends.

### Everything

`GET /events` (server-sent events). One connection for all your threads.

```json
{ "type": "streamingFinished", "threadKey": "web-3f2a…", "text": null }
```

`type` is `newThread`, `streaming`, `streamingFinished`, `threadDeleted`, `threadExpired`, `threadUpdated`, `threadBound`, `projectsChanged` or `imageReady`. Guests only receive events for their own threads.

Both streams send `: ping` comments every 20 seconds.

## Putting it together

1. `POST /threads`, then `POST /threads/{id}/messages`.
2. Read events until `[DONE]`.
3. `GET /threads/{id}/messages`, and join the `text` blocks of the last `ariResponse`.
4. Send the next message to the same key. ARI remembers the conversation.
