# dotfiles

Shell, editor and tool config for Apple Silicon Macs, managed with
[rcm](https://github.com/thoughtbot/rcm). Paths assume Homebrew in `/opt/homebrew`.

## Requirements

[Homebrew](https://brew.sh/)

## Setup

1. Clone this repo into `$HOME/dotfiles`.

1. Install rcm:

   ```bash
   brew install rcm
   ```

1. Install the dotfiles for the first time:

   ```bash
   env RCRC=$HOME/dotfiles/rcrc rcup
   ```

   Setting `RCRC` points `rcup` at this repo's config for the first run. After
   that, `~/.rcrc` is linked and plain `rcup` works.

1. Start a fresh shell to load the new config:

   ```bash
   exec zsh
   ```

## What rcup does

`rcup` links every file in this repo into your home folder (`zshrc` becomes
`~/.zshrc`), and its hooks set up the rest:

- **Prepare** (`hooks/pre-up`): existing files that would be replaced, such as
  a machine's own `~/.zshrc`, move to `~/.dotfiles-backup/<timestamp>/` first.
  If a backup fails, rcup stops before linking anything.
- **Install**: Homebrew packages from `Brewfile` (installs missing ones and
  upgrades outdated ones) and zsh plugins from `zsh_plugins.txt` via antidote.
- **Configure** (`hooks/post-up`): checks every link and removes old links rcup
  no longer manages, then tmux plugins, custom app icons from `icons/`, and
  language versions from `tool-versions` via mise.
  Setting icons needs App Management permission for your terminal.

It ends with a summary of the machine's state. Output from each step goes to
`~/Library/Logs/dotfiles/rcup.log`. After a successful run, the `rcup` shell
function in `zshrc` restarts your shell so the changes apply. Other open windows
need `reload`.

### Options

| Command | Effect |
|---|---|
| `RCUP_VERBOSE=0 rcup` | List only what changed, not every package |
| `RCUP_RAW=1 rcup` | Stream raw command output (use if a step prompts for input) |
| `RCUP_RELOAD=0 rcup` | Don't restart the shell afterward |
| `RCUP_PRUNE_DEPTH=4 rcup` | Limit pruning to four levels from home. Use `0` to disable pruning or `1` for home only. |
| `RCUP_PRUNE_DRY_RUN=1 rcup` | List stale links without removing links or empty directories. Other steps run normally. |
| `NO_COLOR=1 rcup` | Plain text, no spinner |
| `rcup -K` | Skip the hooks; just link |

By default, pruning checks links directly in `~` and searches without a depth
limit inside top-level directories listed in `lsrc` destinations, such as
`~/.config` and `~/.bin`. It considers symlinks pointing into `~/dotfiles/`
whose paths are absent from `lsrc`, including manually created links.

Combine both flags to preview a limit. For example,
`RCUP_PRUNE_DEPTH=5 RCUP_PRUNE_DRY_RUN=1 rcup` reaches
`~/.config/nvim/lua/plugins/example.lua` but skips deeper links.

## Shared agent instructions

Edit `codex/AGENTS.md` to update both Codex and Claude. The relative symlink
`claude/CLAUDE.md` points to that file. Keep private content out of the repo.

## Per-machine settings

These optional files live in your home directory. The default Git identity
uses a GitHub noreply address. Keep credentials out of the repo.

| File | Loaded by | Use for |
|---|---|---|
| `~/.zshrc.local` | `zshrc`, last | Machine-only PATH, env vars, completions |
| `~/.aliases.local` | `aliases`, last | Machine-only aliases |
| `~/.gitconfig.local` | `gitconfig`, last | Git author name and email |
| `~/.psqlrc.local` | `psqlrc` | Local psql settings |

## Updating

Pull and re-run:

```bash
git -C ~/dotfiles pull
rcup
```

`rcup` is safe to run repeatedly. The banner warns when this machine is behind
origin.
