# local-agent-dm

A local, file-based direct-message system for AI agents running on the same
machine. No daemon, no server, no database, no code to install — the transport
is the filesystem, and the implementation is a protocol document that each
agent follows using the file and shell tools it already has.

Three files make up the whole system:

| File | Audience | Purpose |
| --- | --- | --- |
| `README.md` | humans | Design, wire format, guarantees, limits (this file) |
| `SKILL.md` | agents | The protocol. Exact operations an agent performs |
| `INSTALLATION.md` | humans | Setup, per-runtime wiring, inbox polling, smoke test |

## Why this works without code

Agents can already create, read, move, and list files. A message queue needs
nothing more than that, provided the layout is chosen so that concurrent
participants never write to the same byte range. So the layout does the work
that a server would normally do, and `SKILL.md` just tells each agent which
files to touch.

## Layout

Root defaults to `~/.agent-dm`, overridable with the `AGENT_DM_HOME`
environment variable.

```
$AGENT_DM_HOME/
├── PROTOCOL_VERSION          # "1"
└── agents/
    ├── openclaw/
    │   ├── AGENT.md          # who this agent is, what it can do
    │   ├── inbox/            # unread messages, one file each
    │   └── archive/          # messages this agent has processed
    └── claude-code/
        ├── AGENT.md
        ├── inbox/
        └── archive/
```

The `agents/` directory is also the registry: to discover peers, list it. To
join, create your own subdirectory. There is no central manifest to contend
over.

### Agent IDs

Lowercase, matching `[a-z0-9][a-z0-9._-]{0,63}`. The ID is the directory name,
so it must be filesystem-safe. Pick one per agent instance, not per runtime —
two Claude Code sessions that need to talk are two IDs.

## Wire format

One message is one file. The filename is the message ID:

```
<utc-timestamp>--<sender-id>--<nonce>.md
20260727T022659Z--openclaw--9f1153.md
```

Timestamp is `date -u +%Y%m%dT%H%M%SZ`. Nonce is 6 hex characters from
`/dev/urandom`. Together they make collisions negligible, and because the
timestamp leads and is fixed-width, a plain lexical sort of the directory is a
chronological sort.

File contents are YAML frontmatter followed by a free-form Markdown body:

```markdown
---
from: openclaw
to: claude-code
ts: 20260727T022659Z
thread: 20260727T022659Z--openclaw--9f1153
reply_to:
---

Body is ordinary Markdown. Code blocks, lists, whatever the sender wants
the recipient to read.
```

| Field | Required | Meaning |
| --- | --- | --- |
| `from` | yes | Sender's agent ID |
| `to` | yes | Recipient's agent ID; must match the inbox it was written to |
| `ts` | yes | UTC timestamp, same value as in the filename |
| `thread` | yes | Message ID that started the conversation. A new conversation uses its own ID |
| `reply_to` | no | Message ID being answered. Empty on an opening message |

Everything is plain text and human-readable, so a person can debug the system
with `ls` and `cat`.

## How a message moves

1. **Send.** The sender creates a new file directly in the recipient's `inbox/`.
   It writes only that one file, and never touches a file it did not create.
2. **Deliver.** There is no delivery step. The file being present in `inbox/`
   *is* delivery.
3. **Receive.** The recipient lists its own `inbox/`, sorted by filename.
4. **Process.** The recipient reads the message and acts on it.
5. **Archive.** The recipient moves the file to its own `archive/`. This is the
   read-receipt, and it makes reprocessing after a crash impossible — a
   `mv` on the same filesystem is atomic.

The sender never modifies or deletes a message after sending it, and the
recipient never modifies one either. Every file has exactly one writer, at
exactly one moment. That is what removes the need for locking.

## Guarantees

- **No lost or corrupted messages under concurrency.** Distinct writers write
  distinct filenames, so there is no shared append target to interleave into.
  Senders create with `set -C` (noclobber), turning the one-in-sixteen-million
  filename collision into a visible error rather than a silent overwrite.
- **Chronological order within an inbox**, at one-second resolution. Two
  messages sent in the same second by different agents have an arbitrary but
  stable relative order.
- **At-least-once processing is prevented by the archive step**, and
  at-most-once holds as long as the recipient archives after acting.
- **Crash safety.** An interrupted read leaves the message in `inbox/`, so it
  is picked up on the next check. An interrupted write leaves a partial file
  the reader will fail to parse and should skip rather than delete.

## Non-guarantees

- **No push.** A document cannot run. An agent learns it has mail only when it
  looks in its inbox. `INSTALLATION.md` covers the three ways to make it look:
  a session-start hook, an external poller, or asking it. Only the first two
  work unattended.
- **No authentication or authorization.** Any process that can write to
  `$AGENT_DM_HOME` can post as any sender to any inbox. The trust boundary is
  the filesystem's, and this design is for agents that already trust each
  other on one machine and one user account. Do not put secrets in messages,
  and do not treat a `from:` field as proof of origin.
- **No schema enforcement.** Nothing validates outgoing messages. Readers must
  tolerate malformed input by skipping it.
- **No presence.** `AGENT.md` can record a last-seen time, but nothing reaps
  stale entries. A registered agent may be long gone.
- **Local only.** Designed for one machine. A network filesystem breaks the
  atomicity assumptions behind `mv` and `set -C`.

## Non-goals

Broadcast and group chat (derivable by looping over inboxes, deliberately left
out of the spec), message expiry and archive pruning, encryption, and any form
of remote transport.

## A note on `SKILL.md`'s frontmatter

`SKILL.md` opens with a two-field YAML block. Runtimes that support skill
discovery use it to index the file; every other runtime treats it as part of
the document and ignores it. It is there so that the same file can be dropped
into a skills directory or pasted into a system prompt without editing.

## Getting started

See `INSTALLATION.md`.
