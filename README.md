# Claude Summary Bar

A Claude Code plugin that shows the goal and current step of each chat above the prompt. It updates after each reply and remembers the summary when you reopen the chat.

<img width="824" height="161" alt="Screenshot 2026-11-30 at 2 26 06 PM" src="https://github.com/user-attachments/assets/c166fcd4-bdf0-46c6-9e16-c67f5e248622" />

| Control | Does |
|---|---|
| ✎ | Edit the summary. Your words stay until you clear the field or refresh. |
| ↻ | Write a fresh summary. |
| – | Hide the bar. |
| `/summary` | Show or hide the bar. Also `/summary show` and `/summary hide`. |

## Install

From this checkout, run the following command and open a new Claude Code session.

```sh
claude plugin install summary-bar --marketplace "$PWD"
```

If you used the bar bundled with Clarity 0.1.0, update Clarity to the skills-only release before enabling this plugin. Both versions register `/summary`. The standalone plugin starts its own saved summaries. Previously pinned text stays in the old Clarity store.

## Test

Run `claude plugin test .` from this directory.
