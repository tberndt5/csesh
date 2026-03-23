# csesh

A command-line tool for managing and navigating your Claude Code sessions. Instead of manually tracking what you worked on in a notes app, `csesh` reads your Claude session history and lets you browse, search, tag, annotate, and resume sessions from the terminal.

## Requirements

- macOS or Linux
- [jq](https://jqlang.github.io/jq/) — used for all JSON operations
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — the CLI tool whose sessions you're managing

## Installation

```bash
# Clone the repo
git clone https://github.com/tylerberndt/csesh.git
cd csesh

# Make it executable (should already be, but just in case)
chmod +x csesh

# Create ~/bin if it doesn't exist and symlink csesh into it
mkdir -p ~/bin
ln -sf "$(pwd)/csesh" ~/bin/csesh

# Add ~/bin to your PATH if it isn't already
# For zsh:
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# For bash:
# echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
# source ~/.bashrc

# Install jq if you don't have it
brew install jq
```

## Getting Started

Import your existing Claude Code session history:

```bash
csesh import
```

This reads `~/.claude/history.jsonl` and builds a local database of all your past sessions at `~/.claude/cs-data.json`. You can re-run `csesh import` at any time to pick up new sessions — it will update message counts and summaries while preserving any tags and notes you've added.

## Auto-Registration

To automatically register new sessions as they start, add a `SessionStart` hook to your Claude Code settings at `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "csesh register"
          }
        ]
      }
    ]
  }
}
```

If you already have content in your `settings.json`, merge the `hooks` key into your existing config. With this hook in place, every new Claude session is automatically tracked — no manual import needed.

## Commands

### Listing Sessions

```bash
csesh                # List today's sessions (default)
csesh list today     # Same as above
csesh list week      # List sessions from the past 7 days
csesh list all       # List every session ever recorded
```

Sessions are grouped by date and displayed with color-coded output. Each line shows the session's short ID (first 8 characters of the UUID), project name, message count, and the first message you sent. Any tags you've added appear in yellow brackets below the session.

### Resuming a Session

```bash
csesh run c9f3aabb
```

Looks up the session's original project directory, `cd`s into it, and launches `claude --resume <session-id>` to pick up the conversation exactly where you left off. This is the main reason `csesh` exists — find the session you want and jump right back in.

### Viewing Session Details

```bash
csesh show c9f3aabb
```

Displays full information about a session: the complete UUID, project name, start time, message count, summary, tags, notes, and up to 20 of the messages you sent during that session. Useful for remembering what a session was about before deciding to resume it.

### Searching Sessions

```bash
csesh search "auth"
csesh search japanese
csesh search "race condition"
```

Case-insensitive search across project names, message summaries, tags, and notes. Returns all matching sessions sorted by most recent first. Helpful when you remember roughly what you were working on but not which session it was.

### Tagging Sessions

```bash
csesh tag c9f3aabb react
csesh tag c9f3aabb frontend
```

Adds a tag to a session. Tags are deduplicated — adding the same tag twice has no effect. Tags let you organize sessions into categories that make sense to you (by language, project type, feature area, etc.).

### Adding Notes

```bash
csesh note c9f3aabb "Built the login page and auth middleware"
csesh note c9f3aabb "Still need to add password reset flow"
```

Adds a freeform note to a session. Unlike tags, notes are not deduplicated — you can add multiple notes to build up a log of what happened. Notes are searchable with `csesh search` and visible in `csesh show`.

### Listing Tags

```bash
csesh tags
```

Shows all tags you've created across all sessions, sorted by how many sessions use each tag. Useful for seeing your tag vocabulary and finding which categories have the most activity.

### Filtering by Tag

```bash
csesh filter react
csesh filter swift
```

Shows all sessions that have a specific tag. Case-insensitive. This is how you browse sessions by category — tag a few sessions with `swift` or `bugfix` and then use `csesh filter` to pull them all up later.

### Importing Sessions

```bash
csesh import
```

Reads `~/.claude/history.jsonl` and imports all sessions into `csesh`'s database. Safe to run multiple times — existing tags and notes are preserved, and message counts and summaries are updated. Run this after installation to backfill your history, or periodically if you're not using the auto-registration hook.

### Registering the Current Session

```bash
csesh register
```

Registers the most recently started Claude session. This is designed to be called automatically by the `SessionStart` hook (see Auto-Registration above), but you can also run it manually. It reads the latest session file from `~/.claude/sessions/` and adds it to the database.

## Session IDs

Every session has a UUID like `c9f3aabb-0284-46f6-8a0d-24a292d252b6`. To keep things easy to type, `csesh` uses the first 8 characters (`c9f3aabb`) as a short ID. You can use even fewer characters as long as they uniquely match a session — `c9f3` would work if no other session ID starts with those characters.

## Data Storage

All user data (tags and notes) is stored in `~/.claude/cs-data.json`. Session metadata (project names, timestamps, message counts, summaries) is derived from Claude Code's own `~/.claude/history.jsonl` file. Deleting `cs-data.json` removes your tags and notes but you can always re-import the base session data with `csesh import`.
