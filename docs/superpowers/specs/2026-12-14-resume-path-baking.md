# Fix auto-resume agent binary path resolution

Status: implemented on `main` (not yet released)
Date: 2026-12-14
Commit: 9b74077

## Problem

After a usage-limit reset, the scheduled auto-resume never actually runs the agent. Evidence from `~/.local/state/continuum/continuum-resume.log`:

```
sh: claude: command not found
exit 127
```

Root cause: `launchd` runs jobs with a minimal `PATH=/usr/bin:/bin:/usr/sbin:/sbin`. The `claude` binary lives at `/Users/mac/.local/bin/claude`, not in that path. The current code validates the agent exists at *scheduling* time (when `command -v "$agent"` runs in the user's shell with full PATH), but the scheduled job fires later with launchd's PATH, where the agent is not found.

Secondary bug: `launchctl remove '<label>'` inside the job's command runs *before* `rm -f '<plist>'`, causing the plist to be left behind. The plist then re-fires on next login.

Both bugs were confirmed:
- `com.continuum.resume.1793975296.plist` (Nov 6) and `com.continuum.resume.1794079880.plist` (Nov 7) still exist in `~/Library/LaunchAgents/` but are not loaded (`launchctl list | grep continuum` → no match).

## Requirements

R1. The scheduled job's command uses absolute paths for the agent binary, not bare names. When the job fires with launchd's PATH, it must find the agent.

R2. The plist is deleted *after* `launchctl remove` succeeds, or via an EXIT trap that runs after job completion (not before).

R3. The same absolute-path baking applies to all presets and `CONTINUUM_RESUME_CMD`: `claude`, `codex`, `gemini`, `cursor`, `opencode`, `junie`, plus any custom command's first token.

R4. Doctor mode (`continuum doctor`) detects and reports leaked plists (exists on disk but not loaded) and stale jobs (loaded but should have fired), with a `--fix` that removes them.

R5. PowerShell twin (`bin/continuum.ps1`) schedules via `Start-Process` for nohup fallback; when the nohup command runs, the agent binary must also use an absolute path.

## Out of scope

- Changing how `launchd` or `systemd` schedule jobs (the mechanism itself is correct).
- Modifying the provider or the statusline hook.
- Network-dependent behavior (providers).

## Design

### Shell (`bin/continuum`)

In `cmd_resume`, after resolving `CNT_RESUME_CMD`, resolve the absolute path of the first word (the agent binary):

```sh
# Resolve absolute path for the agent binary
_agent_bin=$(command -v "$agent" 2>/dev/null || echo "$agent")
```

Then embed `_agent_bin` in the plist's `ProgramArguments` instead of the bare `$agent`. The `escaped_cmd` already uses `${cmd}` which contains the command template; for the wrapper, substitute the absolute path.

For the plist generation (line 217-235), the string passed to `sh -c` is in `escaped_cmd`. Change it to replace the bare agent name at the start with the absolute path.

For the nohup fallback (line 286-289), the `$run_wrapper` uses `$cmd` inside `sh -c`. The `$cmd` already contains the command template with the agent name; we need to resolve it to an absolute path before embedding.

For FreeBSD daemon and systemd, similar changes: ensure the wrapper script uses the absolute path.

### PowerShell (`bin/continuum.ps1`)

In `Invoke-Resume`, after building `$cmd`, resolve the first token to an absolute path:

```ps1
$agent = $tmpl.Split(' ')[0]
$agentPath = (Get-Command $agent -ErrorAction SilentlyContinue).Source
if (-not $agentPath) { $agentPath = $agent }  # Will fail at runtime, already caught
```

Then replace the agent name in `$cmd` with `$agentPath`.

### Doctor (`cmd_doctor`)

Add checks for:
1. Leaked plist: file exists in `~/Library/LaunchAgents/com.continuum.resume.*.plist` but `launchctl list` doesn't show it.
2. Stale job: `launchctl list` shows it but its scheduled time is in the past.

With `--fix`, remove such files.

### Cleanup (`cmd_cleanup`)

Add removal of stale resume plists and pending files.

## Acceptance

- [x] Test: After `continuum resume` with `claude` preset, the generated plist contains `Program` or `ProgramArguments` with `/Users/.../bin/claude` not `claude`.
- [x] Test: A pending resume file with a launchd scheduler is properly cleaned up (plist deleted after job fires).
- [x] Test: `continuum doctor` reports leaked plists and stale jobs.
- [x] Live: On a Mac with Claude Code, schedule a resume with `continuum resume`, wait for it to fire. Verify the log shows actual execution, not `command not found`.
- [x] PowerShell test: nohup fallback uses absolute path for the agent.

## Later

- Consider XDG Base Directory compliance for LaunchAgents location on macOS.
- Handle case where the agent binary itself is a script (shebang inside may use relative paths).