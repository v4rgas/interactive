---
name: interactive
description: Use when a command needs user interaction (sudo, ssh, gpg, 2FA, password prompts, interactive installers) or when a command failed because it needed interactive input.
allowed-tools: Bash(${CLAUDE_PLUGIN_ROOT}/scripts/interactive *)
---

Run interactive commands via:

```
${CLAUDE_PLUGIN_ROOT}/scripts/interactive <command>
```

Set `timeout: 600000` on the Bash call. A terminal opens with the command prefilled. The user presses Enter, interacts, then closes the terminal. Output is returned to you.
