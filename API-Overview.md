# API Overview

ARI's web server exposes the same HTTP API that the web interface and ARI Desktop use. This section documents it for people building their own client.

This reference is separate from the rest of the wiki. To learn how ARI works, start at [How ARI Works](How-ARI-Works).

## Pages

| Page | Covers |
|---|---|
| [Authentication](API-Authentication) | Signing in, tokens, sessions, your own account, managing accounts |
| [Threads](API-Threads) | Creating, listing, reading and closing conversations |
| [Messages and Streaming](API-Messages-and-Streaming) | Sending a message, reading the streamed reply, files, live status |
| [Projects](API-Projects) | Projects, their files, and sync |
| [Setup](API-Setup) | The first-run endpoints |
| [Admin](API-Admin) | Control panel endpoints |
| [WebSockets](API-WebSockets) | The Desktop and microphone connections |

The server also describes itself. `GET /api/v1/openapi.json` returns an OpenAPI 3 document listing every route: its verb, address, the parts of the address and query it takes, the shape of its body, and whether it is admin only. It is built from the code, so it is always current. You need to be signed in to read it.

## Basics

**Base URL.** `http://<host>:5074/api/v1`, where the port is set in `AriConfig.json`. Every address on these pages is relative to `/api/v1`: when a page says `GET /threads`, the full address is `GET http://<host>:5074/api/v1/threads`.

**Format.** Requests and responses are JSON, except where a page says otherwise (file uploads are `multipart/form-data`, streamed replies are server-sent events, downloads are raw files). Property names are camelCase, and so are the words in addresses.

**One verb per job.**

| Verb | Use |
|---|---|
| `GET` | Read. Never changes anything. |
| `POST` | Create something, or make something happen (start a server, send a message). |
| `PATCH` | Change part of something. Send only the fields that change; the rest stay as they were. |
| `PUT` | Replace the whole of something. Only used where the thing has no fields to leave out (the theme, a list of allowed commands, a logo). |
| `DELETE` | Remove it. |

**Ids.** The part of an address that says *which one* is `{id}` everywhere: a thread's key, a project's id, a server's id, an agent's name, a model's name. When an address has two such parts, the second is named for what it is (`{approvalId}`, `{attachmentId}`).

**Who can call what.** Every route needs a signed-in person, apart from:

- `POST /auth/login`
- `GET /setup/status` and `POST /setup/account`
- `GET /theme` and `GET /branding`
- `GET /health`
- the web interface's own static files

An account is either **Admin** or **Guest**. The rule is simple: **everything under `/admin/` is for admins only, and a Guest gets 403 from all of it.** Everything else is open to anyone signed in, and a route that holds one person's data (a thread, a project) checks that it is theirs. A Guest can only see and use their own threads and projects.

There are no API keys yet. The credential is the token returned by `POST /auth/login`. See [Authentication](API-Authentication).

**Answers.** One shape, always.

| Outcome | Body |
|---|---|
| Success with something to hand back | The thing itself. |
| Success with nothing to hand back | `{ "ok": true }` |
| Any failure (status 400 or more) | `{ "error": "what went wrong" }`, sometimes with extra fields |

| Status | Meaning |
|---|---|
| 400 | Bad request. |
| 401 | No token, an invalid token, or the session has ended. |
| 403 | You aren't allowed. Also returned to a locked-out IP address (with no body). |
| 404 | Not found. An address that does not exist under `/api/` is a 404 too, never the web page. |
| 409 | Conflict, such as interjecting into a thread that isn't generating, or a username that is taken. |
| 415 | A file type that can't be attached. |
| 503 | ARI isn't ready yet, or a module that this route needs isn't running. |

**Long lists.** Any list can be taken in slices: add `?limit=50&offset=100`. With neither, you get the whole list. The size of the whole list is always in the `X-Total-Count` response header. Lists that support this: threads, a thread's messages, projects, accounts, sessions and the feedback list.

**Thread keys.** A thread is identified by a string key. Threads made by the web interface look like `web-<32 hex characters>`, Desktop's like `client-<...>`, and Discord conversations like `dm:<id>` and `guild:<id>`. Treat the key as opaque.

**Streaming.** Replies stream as server-sent events. Newlines inside an event are escaped as the two characters `\n`. See [Messages and Streaming](API-Messages-and-Streaming).

**Health.** `GET /health` answers `{ "status": "ok" }` with no sign-in, for Docker, a reverse proxy or a monitor.

## Run a task from a script

`scripts/ari-task/ari-task.mjs` in the server repository gives ARI one task and prints her final reply, with no chat window open. It needs Node 18 or later and a personal token, and runs with that person's permissions.

```bash
ARI_URL=http://localhost:5074 ARI_TOKEN=<personal token> node scripts/ari-task/ari-task.mjs "summarise what changed in the project this week" --project <id>
```

It uses the calls on this page: `POST /threads` (with `projectId`), then `POST /threads/{id}/messages?format=v2` until `message.done`, then closes the conversation (`--keep` leaves it open). A cron job or a phone shortcut can call it the same way. Commands that need approval still ask in the app, so with nobody there the task waits until that request times out.

The same folder has `action.yml`, a GitHub Action that wraps it. It must run on a self-hosted runner that can reach your ARI: GitHub's own runners have no GPU and none of your models.

## A complete first conversation

```bash
# 1. Sign in
TOKEN=$(curl -s -X POST http://localhost:5074/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"alex","password":"..."}' | jq -r .token)

# 2. Start a thread
KEY=$(curl -s -X POST http://localhost:5074/api/v1/threads \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{}' | jq -r .key)

# 3. Send a message and watch the reply stream in
curl -N -X POST http://localhost:5074/api/v1/threads/$KEY/messages \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Hello"}'
```
