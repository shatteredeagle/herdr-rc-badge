# Herdr RC badge

The standard Herdr window with one addition: agents whose Claude Code session has `/remote-control` on carry a small 📡 next to their name.

![Herdr RC badge](preview.png)

## What you see

Exactly Herdr's `main` layout. The only difference is in the sidebar's Agents list: a 📡 (11 px) sits right of the title/detail text and left of the age ("2m") and status mark. In the collapsed icon rail the 📡 (9 px) sits between the agent icon and the status mark. Hovering the list badge shows "Remote control on". Agents without remote control look unchanged.

## How it behaves

- The badge is independent of status: working, blocked, done and idle agents all show it when RC is on.
- Updates within ~8 seconds of toggling `/remote-control`; no click behavior of its own.
- Only local terminals can be badged.

## Built from

- Layout `main-rc`: `herdr-app do layout.clone '{"name":"main","as":"main-rc"}'`, then every `"mod": "sheet-side"` replaced by `"mod": "sheet-side-rc"` (4 places).
- Mod `sheet-side-rc`: `herdr-app do mod.clone '{"name":"sheet-side","as":"sheet-side-rc"}'`, then edit `agents.js`:
  1. import `exec` and `appHome` from `"herdr"`;
  2. in the `AgentList` constructor create `this.rc = new Set()`, and a `pollRc(cx)` that runs `exec("bash", [appHome() + "/mods/sheet-side-rc/rc-terminals"], {timeout: 5000})`, splits stdout on newlines into a Set, and calls `cx.notify()` only when it changed; call it once and then on `cx.timer.every(8000, ...)` while `window()?.visible`;
  3. in `row(...)`, before the machine label, `.when(this.rc.has(a.address), el => el.child(div().flex_none().text_size(11).tooltip("Remote control on").child("📡")))`;
  4. in the rail branch of `rows(...)`, before `mark(...)`, the same with `text_size(9)` and no tooltip.
- `rc-terminals` (bash, executable not required): collect `pid` from every `~/.claude/sessions/*.json` that has `bridgeSessionId` (`jq`); for each live terminal from `hc ls --json` with `agent == "claude-code"`, take `.foreground.pid` from `hc get <addr> --json`; print the address if that pid is in the set; always exit 0.
- Reaches: runs programs (`exec`, `hc`), reads `~/.claude/sessions` outside the mod folder. No network.
