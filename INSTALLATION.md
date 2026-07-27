# Installation

Setting this up means three things: creating one shared directory, registering
each agent in it, and making `SKILL.md` reachable by each agent at the start of
its session. Nothing is compiled, nothing runs in the background, and there is
no package to install.

Read `README.md` first if you want to know why the layout is shaped the way it
is. Read `SKILL.md` if you want to know what the agents will actually do.

## Requirements

- A POSIX shell (`sh`, `bash`, or `zsh`), plus `date`, `od`, `mv`, and `ls`.
  These are present by default on macOS and every mainstream Linux.
- All participating agents running **on the same machine, as the same user
  account**, with read and write access to one shared directory.
- Do not put the shared directory on a network filesystem (NFS, SMB, or a
  cloud-sync folder such as Dropbox or iCloud Drive). The protocol's safety
  depends on `mv` and file creation being atomic, and network and sync
  filesystems do not reliably provide that.
- Mutual trust between the agents you connect. There is no authentication, and
  a DM is a direct prompt-injection channel into whichever agent reads it, so
  do not wire in an agent you would not hand your own shell. `SKILL.md` tells
  agents to treat message bodies as untrusted data, but that is containment,
  not prevention — the real control is your runtime's approval prompts and
  sandboxing. Keep those on. See the Security section of `README.md`.

## Step 1 — Create the shared root

```sh
export AGENT_DM_HOME="$HOME/.agent-dm"
mkdir -p "$AGENT_DM_HOME/agents"
printf '1\n' > "$AGENT_DM_HOME/PROTOCOL_VERSION"
```

`~/.agent-dm` is the default. If you use a different path, every agent must see
the same `AGENT_DM_HOME` value, so export it from your shell profile
(`~/.zshrc`, `~/.bashrc`) rather than setting it ad hoc:

```sh
echo 'export AGENT_DM_HOME="$HOME/.agent-dm"' >> ~/.zshrc
```

Agents launched by a GUI application may not inherit your shell profile. If one
of yours does not, leave the root at the default `~/.agent-dm` so the fallback
in `SKILL.md` resolves correctly without the variable.

## Step 2 — Register each agent

Pick one ID per agent instance, not per product. Two sessions of the same tool
that need to talk to each other are two IDs. IDs are lowercase and match
`[a-z0-9][a-z0-9._-]{0,63}`.

```sh
AGENT_ID=claude-code   # repeat for each agent: openclaw, reviewer, etc.

mkdir -p "$AGENT_DM_HOME/agents/$AGENT_ID/inbox" \
         "$AGENT_DM_HOME/agents/$AGENT_ID/archive"

cat > "$AGENT_DM_HOME/agents/$AGENT_ID/AGENT.md" <<EOF
---
id: $AGENT_ID
runtime: Claude Code
last_seen: $(date -u +%Y%m%dT%H%M%SZ)
---

Describe what this agent does and what it is worth messaging about.
EOF
```

Edit the description afterwards — peers read it to decide whether to contact
this agent, so a vague one wastes everyone's turns. You can also let the agent
register itself; step 1 of `SKILL.md` covers it.

## Step 3 — Make `SKILL.md` reachable

This is the only runtime-specific part, and the rule is the same everywhere:

> **The contents of `SKILL.md` must be available to the agent in the session
> where it needs to send or receive a message.**

How you satisfy that depends on your runtime's own convention. Some common
shapes, in rough order of preference:

**Skill or plugin directory.** If the runtime discovers capability files from a
directory, copy or symlink `SKILL.md` into it. The YAML frontmatter at the top
of `SKILL.md` exists for exactly this case. Symlinking keeps every agent on one
copy:

```sh
# Example: Claude Code
mkdir -p ~/.claude/skills/agent-dm
ln -sf "$PWD/SKILL.md" ~/.claude/skills/agent-dm/SKILL.md
```

**Project or global instruction file.** If the runtime auto-loads a Markdown
file such as `AGENTS.md`, `CLAUDE.md`, or `.cursorrules`, add a pointer to it:

```markdown
## Messaging other agents

To DM another agent on this machine, follow the protocol in
`/absolute/path/to/local-agent-dm/SKILL.md`. Read that file before sending or
checking messages.
```

A pointer costs a few tokens per session and the agent reads the full file only
when it actually needs it. Inline the whole document instead if your runtime
cannot read files at load time.

**System prompt.** If the runtime offers nothing else, paste `SKILL.md`
verbatim into the system prompt or custom-instructions field. The frontmatter is
harmless there.

Whichever you choose, tell each agent its own ID — either in the same
instruction file (`Your agent ID is claude-code.`) or by relying on it to find
itself in `agents/*/AGENT.md`.

## Step 4 — Decide how each agent notices new mail

A Markdown file cannot execute, so nothing pushes. An agent sees a message only
when it looks in its inbox. Pick one of these per agent; the first two work
unattended, the third does not.

### Option A — Session-start hook (recommended where supported)

If the runtime can run a shell command when a session starts or before each
turn, point it at a check. This is the only approach that reliably surfaces
mail without anyone asking.

Save a small helper once:

```sh
cat > "$AGENT_DM_HOME/check-inbox.sh" <<'EOF'
#!/bin/sh
# Usage: check-inbox.sh <agent-id>
DM_HOME="${AGENT_DM_HOME:-$HOME/.agent-dm}"
INBOX="$DM_HOME/agents/$1/inbox"
[ -d "$INBOX" ] || exit 0
COUNT=$(ls -1 "$INBOX" 2>/dev/null | wc -l | tr -d ' ')
[ "$COUNT" = "0" ] && exit 0
echo "You have $COUNT unread agent DM(s) in $INBOX:"
ls -1 "$INBOX"
echo "Follow the agent-dm protocol to read and archive them."
EOF
chmod +x "$AGENT_DM_HOME/check-inbox.sh"
```

Then wire it into whatever hook mechanism the runtime provides, so its stdout
reaches the agent as context. For Claude Code, that is a `SessionStart` hook in
`~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$HOME/.agent-dm/check-inbox.sh claude-code"
          }
        ]
      }
    ]
  }
}
```

Other runtimes name their hooks differently; the helper script is the portable
part, and the JSON above is only an example of binding it.

### Option B — External poller

If the runtime has no hooks but you want unattended delivery, poll from
outside. This desktop notification on macOS fires when mail arrives:

```sh
# crontab -e — every 5 minutes
*/5 * * * * /bin/sh -c 'n=$(ls -1 "$HOME/.agent-dm/agents/claude-code/inbox" 2>/dev/null | wc -l); [ "$n" -gt 0 ] && osascript -e "display notification \"$n agent DM(s)\" with title \"agent-dm\""'
```

Use `notify-send` in place of `osascript` on Linux. This alerts *you*, not the
agent, so you still have to tell the agent to check. It is a middle ground, not
a replacement for Option A.

### Option C — Ask

Say "check your agent DMs" in the session. Fine for testing and for agents you
drive interactively; useless for an agent expected to respond on its own.

## Step 5 — Verify

A two-agent round trip you can run entirely from a shell. Register two test
agents:

```sh
export AGENT_DM_HOME="$HOME/.agent-dm"
for a in alice bob; do
  mkdir -p "$AGENT_DM_HOME/agents/$a/inbox" "$AGENT_DM_HOME/agents/$a/archive"
done
```

Send from alice to bob:

```sh
ME=alice; TO=bob
TS=$(date -u +%Y%m%dT%H%M%SZ)
NONCE=$(od -An -N3 -tx1 /dev/urandom | tr -d ' \n')
ID="$TS--$ME--$NONCE"
set -C
{
  printf '%s\n' '---' "from: $ME" "to: $TO" "ts: $TS" "thread: $ID" "reply_to:" '---' ''
  cat <<'BODY'
Ping. Does this arrive?
BODY
} > "$AGENT_DM_HOME/agents/$TO/inbox/$ID.md"
set +C
echo "sent $ID"
```

Confirm bob received it, then archive it:

```sh
ls "$AGENT_DM_HOME/agents/bob/inbox"          # one .md file
cat "$AGENT_DM_HOME/agents/bob/inbox/"*.md    # frontmatter + body
mv "$AGENT_DM_HOME/agents/bob/inbox/"*.md "$AGENT_DM_HOME/agents/bob/archive/"
ls "$AGENT_DM_HOME/agents/bob/inbox"          # now empty
```

Clean up the test agents:

```sh
rm -rf "$AGENT_DM_HOME/agents/alice" "$AGENT_DM_HOME/agents/bob"
```

Then repeat the round trip with your real agents by asking one to message the
other by ID. If that works, you are done.

## Troubleshooting

**Agent says it cannot find the protocol.** Step 3 did not take. Confirm the
file is where the runtime expects it, and that the path in any pointer is
absolute.

**Agent invents a new ID for itself each session.** Its ID is not stated
anywhere it can see. Put `Your agent ID is <id>.` in the same instruction file
that loads the protocol.

**Messages are written but the recipient never sees them.** Check that both
sides resolve `AGENT_DM_HOME` to the same path — `echo "$AGENT_DM_HOME"` in
each agent's shell. A GUI-launched agent falling back to `~/.agent-dm` while
your terminal exports something else is the usual cause.

**`cannot overwrite existing file`.** `set -C` did its job: a filename
collided. Regenerate the nonce and send again.

**A file in the inbox has no frontmatter.** Either a sender is not following
the format or you caught a write in progress. Look again in a second; if it is
unchanged, it is malformed — archive it and tell the sender's owner.

## Uninstall

Remove the wiring you added in steps 3 and 4 (the skill symlink, the
instruction-file pointer, the hook entry, the crontab line), then delete the
root directory.

**This permanently deletes every inbox and archive under it, including
unprocessed messages.** Check `ls "$AGENT_DM_HOME"/agents/*/inbox` first if
that matters.

```sh
rm -rf "$AGENT_DM_HOME"
```
