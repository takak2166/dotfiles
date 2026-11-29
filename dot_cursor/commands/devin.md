---
description: Delegate a prompt to Devin CLI (SWE-2 Flash Medium) in non-interactive mode
---

# Devin CLI delegation

Run the Devin CLI agent non-interactively (`-p`) with the **swe-2-flash-medium** model (Free-tier default), and report its output back to the user.

## Instructions

1. Take the text the user typed after this command as ARGS.
   - If ARGS begins with `-c` or `--continue`, continue mode is ON; strip that token.
   - Everything else in ARGS is the PROMPT.
   - If the PROMPT is empty, ask the user what to send to Devin. Do not run the command with an empty prompt.

2. Run exactly one of the following in the terminal, from the current working directory:

   - New session: `devin -p "PROMPT" --model swe-2-flash-medium`
   - Continue the most recent Devin session: `devin -c -p "PROMPT" --model swe-2-flash-medium`

   Pass PROMPT as a single shell argument. Escape embedded quotes/backslashes/dollar signs so it survives shell quoting. Do not add other flags unless the user asks for them.

3. The command may run for a long time. Use a generous timeout (or run it in the background and poll). When it finishes, relay Devin's response to the user — verbatim if short, summarized if very long. If it exits non-zero, show the error output.

## Notes

- If the run fails with a workspace-trust error, retry once with `--respect-workspace-trust false` appended.
- `devin -c` resumes the most recent Devin session for the current directory, so run it in the same directory the original session was started in.
- Never use interactive mode (bare `devin`); always pass `-p` so the command exits on its own.