# claude-resume

**Smart session manager for Claude Code (macOS)** - Quickly resume named sessions with fuzzy matching.

Claude Code's native resume picker shows auto-generated summaries that are hard to navigate when you have many sessions. `claude-resume` lets you give sessions memorable names and resume them instantly.

> **Note:** This tool is designed for macOS and uses AppleScript to open sessions in your preferred terminal app.

## Features

- 🏷️ **Name your sessions** - Use `/rename` inside Claude Code to give sessions memorable names
- 🔍 **Fuzzy matching** - Type `cr Gabe Call` instead of selecting from a list
- 📋 **Numbered list** - Run `cr` without arguments to see all named sessions
- ⚡ **Fast** - No dependencies, pure bash + Python3 (already on macOS)

## Installation

### 1. Clone or download this repo

```bash
git clone https://github.com/camobrien/claude-resume.git
cd claude-resume
```

### 2. Create `~/bin` directory (if it doesn't exist)

```bash
mkdir -p ~/bin
```

### 3. Symlink the script

```bash
ln -s "$(pwd)/claude-resume" ~/bin/claude-resume
```

### 4. Add `~/bin` to your PATH (if not already)

Add this to your `~/.zshrc` or `~/.bashrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

### 5. Add the `cr` alias (optional but recommended)

Add this to your `~/.zshrc` or `~/.bashrc`:

```bash
alias cr='claude-resume'
```

### 6. Reload your shell

```bash
source ~/.zshrc  # or source ~/.bashrc
```

## Usage

### Name a session

Inside any Claude Code session, use the `/rename` slash command:

```
/rename
```

Claude will ask: "What would you like to name this session?"

Type a memorable name like "Gabe Call Prep" or "Dashboard Bug Fix".

### Resume with fuzzy match

```bash
cr Gabe Call
# Finds and resumes the session named "Gabe Call Prep"

cr dashboard
# Finds and resumes "Dashboard Bug Fix"
```

Matching is **case-insensitive** and **partial** - it searches anywhere in the session name.

### Resume from numbered list

Run `cr` without arguments to see all named sessions:

```bash
cr
```

Output:

```
Named Sessions:

1. Gabe Call Prep
   UUID: bb18d743...
   Created: 2025-12-05 13:43:00
   Project: ~/Documents/GitHub

2. Dashboard Bug Fix
   UUID: a0771803...
   Created: 2025-12-06 12:34:00
   Project: ~/Documents/GitHub

Select session (1-2) or Ctrl+C to cancel:
```

Type `1` or `2` to resume that session.

## How It Works

1. **`/rename`** stores custom names in `~/.claude/session-names.json`
2. **`claude-resume`** reads that file and shows named sessions
3. When you select/match a session, it runs `claude --resume <uuid>` to resume

## Configuring Your Terminal App

By default, `claude-resume` opens sessions in **iTerm2**. You can customize this to use your preferred terminal.

### Option 1: Edit the script directly

Open the `claude-resume` script and change line 13:

```bash
# Options: "iTerm", "Terminal", or leave empty for default behavior
TERMINAL_APP="${CLAUDE_RESUME_TERMINAL:-iTerm}"
```

Change `iTerm` to:
- `"Terminal"` - for macOS Terminal.app
- `""` - for default behavior (no specific terminal)

### Option 2: Set environment variable

Add this to your `~/.zshrc` or `~/.bashrc`:

```bash
# Use Terminal.app instead of iTerm
export CLAUDE_RESUME_TERMINAL="Terminal"

# Or use default behavior
export CLAUDE_RESUME_TERMINAL=""
```

Then reload your shell: `source ~/.zshrc`

## Requirements

- **macOS** (uses AppleScript for terminal integration)
- **Claude Code** CLI installed (`/opt/homebrew/bin/claude`)
- **Python 3** (pre-installed on macOS)
- **Bash** (pre-installed on macOS)
- **iTerm2** or **Terminal.app** (depending on your preference)

## Files

- `claude-resume` - Main bash script (symlinked to `~/bin/`)
- `~/.claude/session-names.json` - Session names database (auto-created by `/rename`)
- `~/.claude/commands/rename.md` - Slash command for naming sessions

## Troubleshooting

### "No named sessions found"

You haven't named any sessions yet. Open Claude Code and use `/rename` to name the current session.

### "command not found: claude-resume"

Make sure:
1. You created the symlink: `ls -l ~/bin/claude-resume`
2. `~/bin` is in your PATH: `echo $PATH | grep ~/bin`
3. You reloaded your shell: `source ~/.zshrc`

### Fuzzy match finds wrong session

Use more specific search terms, or use numbered list mode (`cr` without arguments).

## License

MIT - See [LICENSE](LICENSE)

## Contributing

This is a personal tool built for my workflow, but PRs welcome if you find bugs or have improvements!

## Related

Inspired by [Clotilde](https://github.com/fgrehm/clotilde) - A session manager for Claude Desktop.
