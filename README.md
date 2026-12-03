# Rhythm

**See what runs in the background on your Mac and what needs your attention.**

Rhythm is a Mac app and command-line tool for scheduled scripts, checks, and
agent routines. Open the app to see what’s scheduled and what happened last.
macOS’s built-in scheduler, launchd, runs your routines.

- **See what’s already there.** The app lists scheduled launchd jobs and
  readable cron entries on your Mac.
- **Find out why a routine failed.** For routines you create or adopt with
  Rhythm, you get a history of when each run happened, how it ended, and what
  it printed. Rhythm sends a desktop notification when a routine starts failing
  or recovers.
- **Follow work handed to agents.** When a routine launches an agent through
  Rhythm, its run links to the session and shows any reported outcome or pull
  requests.

![Rhythm’s Mac app showing sample routines, a refresh, and the upgrade flow](docs/rhythm-macos-demo.gif)

## Install

Rhythm releases support Apple silicon Macs running macOS 13 or later.
Download `install.sh` from the latest release under **Releases** on GitHub.
If your browser saved it to Downloads, run this in Terminal.

```sh
sh ~/Downloads/install.sh
```

The installer verifies the signed release, installs the CLI and the Mac app,
and opens Rhythm. To reopen it, find **Rhythm** in `~/Applications` or run
`rhythm ui`. If Terminal can’t find `rhythm`, follow the installer’s instruction
to add `~/.local/bin` to your `PATH`.
See the [installation and update guide](docs/distribution.md) for more options.

## Run your first routine

Start with `rhythm demo` for a terminal tour using temporary sample jobs, or
schedule a small example yourself. This routine prints a message each morning.
You can run it right away and see what Rhythm recorded.

```sh
rhythm add hello --daily 09:00 -- /bin/echo "Hello from Rhythm"
rhythm kick hello --wait
rhythm history hello
rhythm logs hello
```

Run `rhythm remove hello` when you’re done with the sample. For an existing
user launchd job, `rhythm adopt LABEL` starts recording its future runs.
Adoption reloads a loaded job. [Create or adopt a routine](docs/authoring.md).

Open the app for an overview or run `rhythm attention` to see which jobs need a
look. `rhythm status` lists your user launchd jobs in the terminal.

## Work with your coding agent

Run `rhythm skill setup` to teach Claude Code, Codex, and OpenCode how to use
Rhythm. Claude Code and Codex can also surface new job failures at the start of
a session. In Codex, trust the new hook with `/hooks`. [Agent setup](docs/agents.md).

Ask your agent in plain language.

> Set up my check script as a daily Rhythm routine. Ask me which script and time
> to use, then run it once and show me the result and where to find its logs.

For routines that launch agents in fresh worktrees, see [agent sessions](docs/sessions.md).
