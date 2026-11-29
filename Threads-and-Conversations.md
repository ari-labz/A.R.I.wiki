# Threads and Conversations

A **thread** is one conversation with ARI. Everything in a chat window, a Discord DM, or a spoken exchange happens inside a thread.

## What a thread keeps

- The messages you sent and the replies you got.
- A short running summary of what is being discussed, kept up to date after every exchange.
- A short title (three or four words), written from that summary.
- Any files you attached.
- The project it is attached to, if there is one. See [Projects](Projects).

A thread belongs to the person who started it. You only see your own threads. Admins can see everyone's.

## A thread's life

A thread moves through a few states depending on whether anyone is talking:

| State | What it means |
|---|---|
| **Streaming** | ARI is replying right now. |
| **Active** | A reply just finished. ARI waits to see whether you answer. |
| **Inactive** | You went quiet. |
| **Dormant** | Quiet for a while. This is when memory is written. |
| **Deleted** | The thread is cleared away. |
| **Unread** | ARI started the conversation herself and you haven't replied yet. |

The timings:

- **Active to inactive:** after a window based on how quickly you usually reply in that thread, plus five minutes. It is never shorter than five minutes.
- **Inactive to dormant:** five minutes.
- **Dormant to deleted:** one hour.
- **Unread to dormant:** three hours without a reply.

Any message from you before deletion brings the thread straight back to active.

### Nothing is deleted before it is remembered

A thread can only be deleted once [Engram](Engram-and-Memory) has gone through it. If Engram hasn't finished when the hour is up, deletion waits and checks again every 30 seconds. After two hours of waiting, it deletes anyway so a stuck process can't hold a thread open forever.

Closing a thread yourself works the same way: Engram runs first, then the thread goes.

If you want expired conversations kept so you can reopen them, see [Persistent Threads](Persistent-Threads).

## Sending messages while ARI is replying

You can act while ARI is still writing a reply. There are three different things you can do, and they behave differently.

| | What happens to the reply | How you do it in the app |
|---|---|---|
| **Interject** | It carries on. Your message is added to what she is working on. | Type a message and send it as normal. |
| **Interrupt** | It stops, and what was already written stays on screen. She then waits for you. | Press **Esc**, or send just `stop`, `wait` or `escape`. |
| **Replace** | It stops, and your message gets a brand new reply. | Discord and the API (see below). |

### Interject: "also, read this"

Use it to add a detail or change direction without losing the work in progress.

You type and send as usual while the reply is still being written. Your message appears in the chat straight away. This works from the moment she starts on your earlier message, including while she is still recalling memory or reading the conversation. ARI picks it up at her next chance, either while she is thinking or between steps when she is using tools, and carries on with the new information in mind instead of starting over. If she had already written part of the reply, the chat may show it as two parts with your message between them.

If the reply finishes before your message gets in, it is simply sent as an ordinary new message.

### Interrupt: "stop"

Use it when she is going the wrong way and you want to take over.

Press **Esc** while she is replying, or send `stop`, `wait` or `escape` as a message. The reply stops where it is. Everything she had written or thought so far stays visible, and nothing is lost. Your next message starts a new turn.

### Replace: "forget that, answer this"

On Discord, and for anything that talks to the API directly, there is no separate button. If a new message arrives while a reply is still being written, the unfinished reply is stopped, keeping what was written, and the new message gets its own fresh reply. The web app never does this by itself: a message you send there during a reply is always an interject.

## How much of the conversation ARI sees

ARI doesn't re-read an entire long thread every time. Once the conversation gets long, the oldest whole exchanges are dropped from what the model sees, and the window then stays put for several turns. Keeping the start of the window stable matters because it lets the model server reuse work it has already done instead of reprocessing the whole conversation each time.

What falls out of view is not forgotten. The running summary carries the gist forward, and [Engram](Engram-and-Memory) stores what mattered in the brain.

## Where threads live

Threads only exist in memory while they are active. They are not saved to disk by default. The permanent record is the memory in the brain, plus the logs described in [Logs](Logs).
