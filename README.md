# i4ops public

A runbook for finding out whether sensitive data is being sent from a Linux system to frontier AI services (ChatGPT, Claude, Gemini, Copilot and others). From [i4ops.ai](https://i4ops.ai).

No code runs on your system. The runbook is a set of shell blocks you paste into a terminal and prompts you paste into Claude Code. The hunt uses a fixed list of shell tools, never uses sudo and installs nothing.

## Files

| File | What it is |
| ---- | ---------- |
| [`runbook-linux.md`](runbook-linux.md) | The runbook (Markdown). Two sections: Setup and Run-report |
| [`runbook-linux-v2.html`](https://i4ops.github.io/public/runbook-linux-v2.html) | The same runbook as one HTML page, with Copy buttons on the code blocks |
| [`runbook-mac.md`](runbook-mac.md), [`runbook-mac.html`](https://i4ops.github.io/public/runbook-mac.html) | The macOS runbook, adapted from `runbook-linux-v2.html` (not yet tested on a Mac). It uses the same `SKILL.md` and `destinations.txt` |
| [`runbook-pc.md`](runbook-pc.md), [`runbook-pc.html`](https://i4ops.github.io/public/runbook-pc.html) | The Windows runbook, adapted from `runbook-linux-v2.html` (Git Bash plus PowerShell for the event-log export; not yet tested on a PC) |
| `SKILL.md` | The hunt steps and report format that Claude follows |
| `destinations.txt` | The watchlist of AI providers and their hosts. Last checked 2026-11-26 |
| `fixtures/` | Nine synthetic HAR files and `expected.csv` for the Step 4-a detector self-test. Fabricated test data, not real captures |

## Use

1. Read [`runbook-linux.md`](runbook-linux.md), or [open the HTML version as a page](https://i4ops.github.io/public/runbook-linux-v2.html).
2. Setup: Step 1 downloads `SKILL.md`, `destinations.txt` and the test fixtures from this repo into `~/i4departure/` and checks their SHA-256 hashes, then Step 2 checks the setup and security in Claude Code.
3. Run-report: follow Step 3 to consolidate your logs and produce `report.md`, `findings.csv` and `identity-key.csv`. Step 4 tests the detector: 4-a is a self-test with synthetic HAR files (no browser or network), 4-b and 4-c are an optional live test with a real ChatGPT upload, and 4-d checks what the host's own logs can see.

`SKILL.md`, `destinations.txt` and the fixtures are checked by SHA-256 in Step 1 (a file that does not match is not installed):

- `SKILL.md`: `182f8d39bb395ed5e394c3150fc1c954016cc0100f63047d7d8098de16b31ec4`
- `destinations.txt`: `fbdd315f7969908fa0c9c4dfec604f0ae604b2a67d9c90d532b009b0b3080437`
- The fixtures: listed in the runbook, Step 1-a

## Privacy

Command output and any file content Claude reads go to the Claude model service. Run the hunt only on data you are allowed to send there. Reports use pseudonyms by default.

## License

[MIT](LICENSE)
