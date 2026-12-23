---
name: macaw-protect
description: Turn on MACAW blocking for Codex - install the binary, create a workspace, route approvals to it. Use when asked to enforce policy, block risky calls, require approvals, or move from tracking to protecting.
---

# Turn on blocking

Right now MACAW tracks. This turns on the part that can stop things. Four
steps, and stop between them.

**1 — is it already here?**

```bash
if command -v macaw-sidecar >/dev/null; then macaw-sidecar status --json; else echo '{"installed": false}'; fi
```

- **`"running": true`** - it is already protecting. Say so and stop.
- **`"running": false`** - installed but not running. Say `macaw-sidecar start`
  and stop.
- **`"installed": false`** - nothing here. Go on.
- **Not JSON** (help text) - an older version is installed. Go on; the install
  updates it.

Note whether `"config"` names a file: that is an existing MACAW workspace, and
step 3 depends on it.

**2 — say what will happen, then ask**

Print exactly this and wait for an answer. Do not run anything yet.

```
Right now MACAW tracks. This lets it stop things.

Policies decide what needs approval. Those calls wait, and you
approve them in the MACAW console - not in the terminal, where
your agent could reach them.

Free. The first install creates your workspace: a link appears
here, you click it, that's the account.

Where?
  G) every directory, for you - the sidecar starts at login (default)
  L) this project only
```

If step 1 found a workspace, add: "Your existing workspace is reused - no sign-in
link this time."

**3 — start it, and relay the link**

Only after they answer. `G` or an empty answer is `--global`; `L` is `--local`.
Add `--activate` **only if step 1 found no workspace**: it creates a new one,
ignoring any key already there.

```bash
npm install -g @macaw-ai/coding-agents >/dev/null 2>&1
mkdir -p ~/.macaw && macaw-sidecar install <SCOPE> [--activate] > ~/.macaw/install.log 2>&1 &
```

`<SCOPE>` is `--global` or `--local`, from their answer. For example, `G` with
no workspace found runs `macaw-sidecar install --global --activate`; `L` with
one found runs `macaw-sidecar install --local`, from this project.

It runs detached so its output can be read while it waits. With `--activate`,
read `~/.macaw/install.log` every few seconds until a line with a URL appears,
for up to a minute, then relay that URL and the code beside it plainly and say
you are waiting.

Do not open the URL, fetch it, or try to approve it yourself. Approval
happening somewhere this session cannot reach is the whole point of it.

**4 — wait for it to finish**

Keep reading the log until it says `Installed` or prints a failure, checking
every ten seconds or so for up to ten minutes. With a sign-in link it sits on
`Waiting for approval...` until they have clicked through; that is expected.

When it finishes, report the workspace name it printed, then:

- **`--global`** - nothing else to do: run `codex` as usual, in any directory.
  The model relay is in the user-level config.
- **`--local`** - start Codex with `secCodex` in this directory. It carries the
  model relay, which Codex only reads from a user-level config, and starts the
  sidecar if it is not running.

This plugin can stay on: it only records. To stop the duplicate local record,
remove it - Codex has no disable: `codex plugin remove macaw-cx@macaw`.

If it fails, show the error as it came out. Do not retry with different
arguments and do not work around it.
