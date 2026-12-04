# Herdr RC badge

![Herdr RC badge](preview.png)

A 📡 badge on every [Herdr](https://herdr.dev) agent whose Claude Code session has `/remote-control` turned on,
so you can see at a glance which agents you can reach from your phone or the web. It shows in the sidebar's
agent list and in the collapsed icon rail.

This is a **layout** (`main-rc`, a copy of Herdr's `main`) plus the **mod** it uses (`sheet-side-rc`, a copy of
Herdr's `sheet-side` sidebar with the badge added).

## Install

Ask your agent: "add the layout from github.com/shatteredeagle/herdr-rc-badge", or by hand:

```sh
git clone https://github.com/shatteredeagle/herdr-rc-badge
cp -n herdr-rc-badge/layouts/main-rc.json ~/.config/herdr-app/layouts/
cp -rn herdr-rc-badge/mods/sheet-side-rc ~/.config/herdr-app/mods/
herdr-app check ~/.config/herdr-app/mods/sheet-side-rc
herdr-app do layout.switch '{"name":"main-rc"}'
```

`ctrl-shift-l` cycles layouts; delete the two copied items to remove it. Needs `bash`, `jq` and `hc` on the machine.

## What it runs (read before installing)

The mod calls `exec` every 8 seconds to run the bundled `mods/sheet-side-rc/rc-terminals` (bash). It reads
`~/.claude/sessions/*.json` (outside the mod's folder) and runs `hc ls` / `hc get`. It never touches the network.

## How it works

Claude Code writes `~/.claude/sessions/<pid>.json` per session, with `bridgeSessionId` only while remote control
is on. `rc-terminals` matches those pids to the foreground process of each `claude-code` terminal and prints the
terminal addresses; the sidebar draws 📡 on matching rows.

## Limits

- Local terminals only; agents on other machines get no badge.
- Cloned from Herdr 0.1.20's `main` and `sheet-side`; clones don't follow Herdr updates. `RECIPE.md` explains how to
  rebuild on a newer version.
- Reads an undocumented Claude Code field; an update could rename it.

## Optional: Claude Code status line

In a status-line script that has Claude's JSON in `$in`:

```bash
sid=$(jq -r '.session_id // empty' <<<"$in")
jq -e --arg s "$sid" 'select(.sessionId == $s and .bridgeSessionId)' ~/.claude/sessions/*.json >/dev/null 2>&1 && printf ' · 📡 RC'
```

## License

MIT (this repo's additions). The copied sidebar and layout come from Herdr.
