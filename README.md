# i4ops public

A runbook for finding out whether sensitive data is being sent from a Linux system to frontier AI services (ChatGPT, Claude, Gemini, Copilot and others). From [i4ops.ai](https://i4ops.ai).

No code runs on your system. The runbook is a set of shell blocks you paste into a terminal and prompts you paste into Claude Code. The hunt uses a fixed list of shell tools, never uses sudo and installs nothing.

## Files

| File | What it is |
| ---- | ---------- |
| [`runbook3.md`](runbook3.md) | The runbook (Markdown). Two sections: Setup and Run-report |
| [`runbook3.html`](runbook3.html) | The same runbook as one HTML page, with Copy buttons on the code blocks |
| `SKILL.md` | The hunt steps and report format that Claude follows |
| `destinations.txt` | The watchlist of AI providers and their hosts. Last checked 2026-11-26 |

## Use

1. Read [`runbook3.md`](runbook3.md), or [view the HTML version rendered](https://htmlpreview.github.io/?https://github.com/i4ops/public/blob/main/runbook3.html). GitHub shows `runbook3.html` as source; to open it as a page, download it or use the rendered link.
2. Setup: step 1 downloads `SKILL.md` and `destinations.txt` from this repo into `~/i4departure2/` and checks their SHA-256 hashes, then step 2 checks the setup and security in Claude Code.
3. Run-report: follow step 3 to consolidate your logs and produce `report.md`, `findings.csv` and `identity-key.csv`. Step 4 is an optional test with a harmless file.

`SKILL.md` and `destinations.txt` are checked by SHA-256 in step 1 (a file that does not match is not installed):

- `SKILL.md`: `b5fd24bca17fd1f845e13b273c5b610affdbbc15f5ba92098b7ae6e2a57cf3e9`
- `destinations.txt`: `73b2c72f4237391412b14a6b59535aa97503eb93c7c296b86c076e85cb30394f`

## Privacy

Command output and any file content Claude reads go to the Claude model service. Run the hunt only on data you are allowed to send there. Reports use pseudonyms by default.

## License

[MIT](LICENSE)
