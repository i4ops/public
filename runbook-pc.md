# Want to KNOW your sensitive data is secure with AI? -- i4ops.ai

Version 1, 2026-12-02. Windows 10 and 11 only. Not yet tested on a PC.

**Why this matters.** Frontier AI (ChatGPT, Claude, Copilot, Gemini etc) trains on your sensitive business data, sacrificing your unique ability to create customer value. This diagnostic tool gives an objective look at a single system without security intrusions. Don't take my word for it: Satya Nadella brief clip - https://www.youtube.com/watch?v=ATZ7B7e92iA

In the likely event you find your data is escaping, consider i4 Zero Exfil to secure your data, and bring the AI to your data.
i4ops.ai uniquely, provably, affordably protects your sensitive business data including valid users and AI agents; while still allowing low friction AI innovation.

**This is a runbook of AI skills/prompts. No code runs on your system.**

Follow the steps of this runbook. It generates a report showing communications from a single system (typically sensitive data) to Frontier AI(s). You need this runbook plus two plain-text files in https://github.com/i4ops/public, `SKILL.md` and `destinations.txt`. Step 1 downloads them.

This runbook has two sections: **Setup** (once per machine) and **Run-report** (each time you want a report).

| Event type | File name  | File type | File size                                      | Destination |
| ---------- | ---------- | --------- | ---------------------------------------------- | ----------- |
| Attachment | testme.txt | text      | 1,572,864 bytes (declared size) | ChatGPT     |

That is the kind of row the report's event table shows. Step 4 produces this one as a test.

## Setup

Check the system, install the hunt files, then check the setup and security. Do this once per machine.

### What you need

| Need | Why | Checked in |
| ---- | --- | ---------- |
| A Windows 10 or 11 PC with [Git for Windows](https://gitforwindows.org) (Git Bash) | Everything runs on this one PC. Paste every terminal block into Git Bash, not PowerShell or Command Prompt. Claude Code on Windows also needs Git Bash | |
| Claude Code, installed and signed in | Runs the steps | Step 1 |
| These tools: jq grep awk sed sort uniq cut tr wc head tail paste join comm split xargs find ls stat date hostname sha256sum openssl uuidgen printf cat mkdir cp mv rm chmod zcat tar unzip | The hunt is allowed to use only these tools | Step 1 |
| `curl` | Step 1 only: downloads the hunt files and the test fixtures. The hunt never uses the network. Step 4-d does one DNS lookup | Step 1 |
| `powershell.exe` (built in) and the DNS Client event log turned on | The default log source in Step 3. PowerShell exports the log and does nothing else. The log is off by default; without it, supply other logs | Step 1 |
| Proxy, DLP, CASB, endpoint or DNS exports (best) | A host journal alone rarely records uploads | Step 3 |
| Chrome, Edge or Brave, and a ChatGPT account | The optional live test (Steps 4-b and 4-c) only | |

The runbook never installs software and never uses sudo. If Step 1 lists a missing tool, install it yourself. For `jq`, run `winget install jqlang.jq` in PowerShell, then open a new Git Bash window. `unzip` and `uuidgen` may not come with Git for Windows; if Step 1-b lists them, install them through MSYS2 (`pacman -S unzip util-linux`) or another source, or stop.

### What Setup creates

| Path | Created in | What it is |
| ---- | ---------- | ---------- |
| `~/i4departure/` | Step 1 | Working folder, mode 700 |
| `~/i4departure/SKILL.md` | Step 1, downloaded | The hunt steps and report format. Claude follows it in Steps 3 and 4 |
| `~/i4departure/destinations.txt` | Step 1, downloaded | The watchlist of AI providers and their hosts |
| `~/i4departure/specs/` | Step 1 | Data folder. Step 3 adds your logs and `manifest.csv` |
| `~/i4departure/report/` | Step 1 | Step 3 writes `report.md`, `findings.csv` and `identity-key.csv` here |
| `~/i4departure/testme/` | Step 1 | Step 4 test files and self-test results |
| `~/i4departure/fixtures/` | Step 1, downloaded | Nine synthetic HAR files and `expected.csv` for the Step 4-a self-test |
| `~/i4departure/output/` | Step 1 | Step 2 writes its results to `output/<date>step1.md` |

Nothing else is created: no symlink, no change to `~/.claude` and no installed software. `SKILL.md` and `destinations.txt` are plain text. Read them at https://github.com/i4ops/public before you download them.

### Security rules

You review and edit human-readable AI prompts, then copy and paste them into Claude Code. Commands run on this one system only: no Python, no other scripting runtimes and no script files. Claude still writes the commands, so these rules depend on your review of each permission request.

Commands run here, but their output, and any file content Claude reads, go to the Claude model service. Run this only on data you are allowed to send there. Step 2 shows where that service is.

### Step 1. Set up this system (terminal)

Paste this one block into a terminal. It is the only block that does not go into Claude Code. It downloads `SKILL.md`, `destinations.txt` and the test fixtures from https://github.com/i4ops/public into `~/i4departure/`, refusing any file whose SHA-256 differs from the hash in this runbook (Step 1-a). Then it checks the tools and the journal (Step 1-b), creates the folders in the table above (Step 1-c), and checks all the files again (Step 1-d). It does not touch your logs. Download the files yourself and read them first if you wish; the block never overwrites a file that already exists.

The block runs in subshells, so a failed check prints a message and does not close your terminal. If a message says MISSING, NO JOURNAL ACCESS or STOP, fix that and run the block again.

```
# Step 1-a. Download SKILL.md, destinations.txt and the test fixtures
(
umask 077
command -v curl >/dev/null 2>&1 || { echo "MISSING TOOL: curl is needed to download the hunt files. Install it, or copy the files into ~/i4departure yourself."; exit 1; }
mkdir -p ~/i4departure/fixtures && cd ~/i4departure || exit 1
base=https://raw.githubusercontent.com/i4ops/public/main
while read -r want f; do
  if [ -e "$f" ]; then
    if [ "$(sha256sum "$f" | cut -d' ' -f1)" = "$want" ]; then echo "$f is already up to date"
    else echo "STOP: $f already exists and differs from this runbook. Rename or remove it, then run this block again."; fi
    continue
  fi
  curl -fsSL --proto '=https' "$base/$f" -o "$f.new" || { rm -f "$f.new"; echo "STOP: could not download $f"; continue; }
  if [ "$(sha256sum "$f.new" | cut -d' ' -f1)" = "$want" ]; then mv "$f.new" "$f" && echo "Downloaded $f"
  else rm -f "$f.new"; echo "STOP: $f from GitHub does not match the SHA-256 in this runbook. Nothing was installed."; fi
done <<'EOF'
182f8d39bb395ed5e394c3150fc1c954016cc0100f63047d7d8098de16b31ec4  SKILL.md
fbdd315f7969908fa0c9c4dfec604f0ae604b2a67d9c90d532b009b0b3080437  destinations.txt
1974ea5c6185975dca8aafaad6433716ad3c96b5f0fdffd8a9c409f9d8c17af1  fixtures/expected.csv
95f9385c7d9c58d94911a77c70142eaeb563e06d149d89442f8a495a44fe3720  fixtures/f01-upload-1.5mb.har
e1c8c47d192d93b03bf2d4800a93a6fd2432013968c0ce569d7b0fad45f7e41f  fixtures/f02-chat-no-attachment.har
99e759d4441c3767d739c062028d90c12d3695613e70ca3993fdf78a4562dc6a  fixtures/f03-lookalike-host.har
0bfae96e4fab98fc8a7b0a35c417c36ab2c9f8c7cd50f672ace3633657fd449b  fixtures/f04-login-presence-only.har
47c538f8c3b742a3eb3616c96b72ef616388b05f6271a54685f229bee17dcda2  fixtures/f05-small-upload-21b.har
3408499aae81fac3e5efee4769f5c508d934ed063a93aa20f25cf237212ebc1c  fixtures/f06-large-upload-xlsx.har
f5029e890ff4c9578b7f58b02f989425bdd0c27eb67b1535711f17a33296556a  fixtures/f07-workspace-header.har
212b327e0796332daf902d74168906e704250de52259a8e04021549461e8e204  fixtures/f08-malformed.har
b12d2f24f966958b7602e1901b9918a9e355429f42f56ace5dd7b2f895441eab  fixtures/f09-contains-cookie.har
EOF
)

# Step 1-b. Check the tools and the log
(
missing=""
for t in claude jq grep awk sed sort uniq cut tr wc head tail paste join comm split xargs find ls stat date hostname sha256sum openssl uuidgen printf cat mkdir cp mv rm chmod zcat tar unzip; do
  command -v "$t" >/dev/null 2>&1 || missing="$missing $t"
done
if [ -z "$missing" ]; then
  echo "OK: all required tools are installed"
else
  echo "MISSING TOOLS:$missing"
  echo "Install them, then open a new Git Bash window and run this block again. For jq, run: winget install jqlang.jq (in PowerShell). Do not go on until nothing is missing."
fi
if ! command -v powershell.exe >/dev/null 2>&1; then
  echo "NO POWERSHELL: powershell.exe is not on this PC's path. Step 3 cannot export the event log; list other log files on its Sources: line."
else
  s=$(powershell.exe -NoProfile -Command "(Get-WinEvent -ListLog 'Microsoft-Windows-DNS-Client/Operational').IsEnabled" 2>/dev/null | tr -d '\r')
  case "$s" in
    True) echo "OK: the DNS Client event log is on" ;;
    False) echo "DNS CLIENT LOG IS OFF: Windows is not recording DNS lookups, so Step 3 would have no host names. Turning it on needs an administrator, and this runbook never does it. List other log files on Step 3's Sources: line." ;;
    *) echo "NO LOG ACCESS: could not read the DNS Client event log. List other log files on Step 3's Sources: line." ;;
  esac
fi
)

# Step 1-c. Create the folders
(
umask 077
mkdir -p ~/i4departure/specs ~/i4departure/report ~/i4departure/testme ~/i4departure/output
chmod 700 ~/i4departure ~/i4departure/specs ~/i4departure/report ~/i4departure/testme ~/i4departure/output
ls -ld ~/i4departure ~/i4departure/specs ~/i4departure/report ~/i4departure/testme ~/i4departure/output
)
# Step 1-d. Check the setup
(
cd ~/i4departure || exit 1
sha256sum -c 2>&1 <<'EOF' | sed 's/: OK$/: matches this runbook/; s/: FAILED open or read$/: MISSING (run Step 1-a again)/; s/: FAILED$/: differs from this runbook (edited, or another version)/'
182f8d39bb395ed5e394c3150fc1c954016cc0100f63047d7d8098de16b31ec4  SKILL.md
fbdd315f7969908fa0c9c4dfec604f0ae604b2a67d9c90d532b009b0b3080437  destinations.txt
1974ea5c6185975dca8aafaad6433716ad3c96b5f0fdffd8a9c409f9d8c17af1  fixtures/expected.csv
95f9385c7d9c58d94911a77c70142eaeb563e06d149d89442f8a495a44fe3720  fixtures/f01-upload-1.5mb.har
e1c8c47d192d93b03bf2d4800a93a6fd2432013968c0ce569d7b0fad45f7e41f  fixtures/f02-chat-no-attachment.har
99e759d4441c3767d739c062028d90c12d3695613e70ca3993fdf78a4562dc6a  fixtures/f03-lookalike-host.har
0bfae96e4fab98fc8a7b0a35c417c36ab2c9f8c7cd50f672ace3633657fd449b  fixtures/f04-login-presence-only.har
47c538f8c3b742a3eb3616c96b72ef616388b05f6271a54685f229bee17dcda2  fixtures/f05-small-upload-21b.har
3408499aae81fac3e5efee4769f5c508d934ed063a93aa20f25cf237212ebc1c  fixtures/f06-large-upload-xlsx.har
f5029e890ff4c9578b7f58b02f989425bdd0c27eb67b1535711f17a33296556a  fixtures/f07-workspace-header.har
212b327e0796332daf902d74168906e704250de52259a8e04021549461e8e204  fixtures/f08-malformed.har
b12d2f24f966958b7602e1901b9918a9e355429f42f56ace5dd7b2f895441eab  fixtures/f09-contains-cookie.har
EOF
stat -c '%a %n' . SKILL.md destinations.txt specs report testme output
)
```

If Step 1-b reports that the DNS Client log is off or unreadable, you can still continue, but Step 3 needs other logs on its `Sources:` line or it stops.


In Step 1-d, expect "matches this runbook" for all 12 files. Windows does not enforce Unix modes, so ignore the modes `stat` prints; your files are protected by the permissions of your user profile folder.

### Step 2. Start Claude Code and check the setup and security (Claude Code)

**Step 2-a. Start Claude Code (terminal)**

```
cd ~/i4departure && claude
```

On first start Claude Code asks whether you trust this folder. Answer yes for this folder only, and sign in if asked.

At the Claude Code prompt, paste the blocks from the next steps:

- Copy one whole block and paste it as one message, then press Enter.
- Wait for the step to finish before pasting the next.
- Review each permission request before you approve it.

`SKILL.md` defines the hunt and the report format: event table first, then executive summary, data queried, watchlist coverage, visibility gaps, usage, findings, actions, queries and the closing call to action.

**Step 2-b and Step 2-c. Check the setup and the security (Claude Code)**

Paste this before Step 3. Paste it again if you start a new session.

```
Setup check and security check. Complete Step 2-b and Step 2-c before any user data is accessed.

Step 2-b. Check the ai-data-departure setup.
1. Confirm ~/i4departure/SKILL.md and ~/i4departure/destinations.txt exist. If either is missing, stop and tell me.
2. Report the owner, permissions and SHA-256 of both files, and the owner and permissions of ~/i4departure and its specs, report, testme and output folders.
3. Check the watchlist, destinations.txt, without editing it. List each provider with its number of host patterns and unconfirmed entries. Give the file SHA-256, the "Last checked" date, whether that date is more than 92 days old, and any host line that does not parse.
4. List the numbered items of the Report section of SKILL.md.
Use shell tools only; do not use Python or other scripting languages.
Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
Do not open any log data.

Step 2-c. Security check. Complete it before any user data is accessed.

Rules:
- Use read-only shell commands. Do not use Python or other scripting languages, run any script, or use the network.
- Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
- In ~/i4departure/specs, read only file names and metadata. Do not open, search or hash those files.
- Never print token, key or password values. For environment variables and settings, show names only, except host names of service endpoints.

Check each item. Mark it PASS, FAIL or CANNOT VERIFY, and show the command used.
1. Host: host name, current user, and whether this session runs on this host or is remote or cloud-hosted. State whether it can be controlled remotely.
2. Storage: confirm ~/i4departure and its specs, report, testme and output folders are on local disks, not network or cloud-synced folders. Show where every symlink leads.
3. Access: owner and permissions of ~/i4departure, its folders, SKILL.md, destinations.txt and the data files. FAIL anything other users can read or write. Windows does not enforce Unix modes, so also state whether these folders are inside the user profile folder (C:\Users\<name>) and mark the check CANNOT VERIFY if you cannot see the Windows permissions with Unix tools.
4. Model endpoint: the service that receives this session's prompts and tool output.
5. Other outbound paths: connected MCP servers, configured hooks, enabled plugins and telemetry settings that could send data off this host.
6. Script directories: find every script in ~/i4departure and ~/.claude (including scripts that hooks or plugins run). A script is a file ending .py, .sh, .bash, .js, .mjs, .ts, .rb, .pl, .awk or .jq, an executable file, or a file starting with #!. Show a table by user directory: full directory path, script names, owner, permissions and last modified time. For third-party folders with more than 20 scripts, show the directory and count.
7. Network use: for each script and hook, count matches for curl, wget, ssh, scp, sftp, rsync, nc, /dev/tcp, http, socket, urllib, requests and smtplib. Report file paths and counts only. Flag every script with a match.

Then state:
- Which scripts, if any, this hunt will run.
- What stays on this host and what leaves it. Commands run here, but command output and any file content you read go to the model endpoint in item 4. Do not state that data stays on this host unless that endpoint is on this host.
- What this check cannot prove.

Finish with an overall result and the items needing my decision. Do not fix or change anything, except writing the output file below. Do not continue to the next step until I approve.

Save the result:
- Write the full result of Step 2-b and Step 2-c, as shown in this chat, to ~/i4departure/output/<today's date, YYYY-MM-DD>step1.md, under the headings "## Step 2-b. Setup check" and "## Step 2-c. Security check". Start the file with the date, time (UTC) and host name.
- Never overwrite. If that file exists, append a new section with its own date and time. Create ~/i4departure/output with mode 700 if it is missing.
- Use a shell redirect (cat with a quoted heredoc) and umask 077, then chmod 600 the file. Do not create script files, and do not touch any other file.
- The file holds paths, hashes and host names. Do not write token, key or password values, or any log content, into it. Show variable and setting names only.
- End your chat answer with the file's full path, its size and its SHA-256.
```

To add AI hosts to the watchlist, edit `~/i4departure/destinations.txt` with any editor before Step 3. The format is explained at the top of the file. Start a new Claude Code session after `SKILL.md` or `destinations.txt` changes.

## Run-report

Consolidate the data, run the hunt and read the result. Repeat as often as you want a report.

### Step 3. Consolidate the data and run the report (Claude Code)

Replace the `Sources:` line with the paths of other logs to include, such as proxy, DLP, CASB, endpoint or DNS exports. Leave `none` if you have no others.

```
I confirm this is a company-approved AI workspace for this data.

Step 3-a. Consolidate hunt data into ~/i4departure/specs.

Sources: none
Local journal: if the data folder has no journal*.json file, export the last 14 days of the Windows DNS Client event log to journal-<today's date, YYYY-MM-DD>.json, one JSON record per line, using the export command in the Rules. Keep the journal- name.

Rules:
- Create the data folder if needed. Set ~/i4departure and the data folder to mode 700, and data files to 600.
- Copy sources; do not move, edit or delete the originals.
- Never overwrite a data file. If a name is taken by a different file, add the date and a number to the new name. Only manifest.csv is rewritten on each run.
- Do not use sudo or new credentials. List any source you cannot read as unavailable.
- After exporting, check the file size. If it is over 2147483648 bytes, delete it, stop and tell me, because the export was cut off.
- Event log export command. powershell.exe is allowed for this command only. Run it from bash, with N days back, and cap the output; the stdin form avoids bash quoting problems:
  powershell.exe -NoProfile -Command - <<'PS' | head -c 2147483649 > <file>
  [Console]::OutputEncoding = [Text.UTF8Encoding]::new($false)
  Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-DNS-Client/Operational'; StartTime=(Get-Date).AddDays(-14)} -ErrorAction SilentlyContinue | ForEach-Object { [pscustomobject]@{time=$_.TimeCreated.ToString('o'); id=$_.Id; message=$_.Message} | ConvertTo-Json -Compress }
  PS
- If there is no journal to read and no other source is listed, stop and tell me: there is no data to hunt.
- Use shell tools only. Do not use Python or other scripting languages, or create script files.
- Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
- In Step 3-a, do not print, search or read file contents into this chat. Report only file names, sizes, hashes and record counts.
- Write manifest.csv in the data folder with one row for every data file directly in it: file, source path or command, size in bytes, SHA-256, collected time (UTC). Use "unknown" for the source or time of files that were already there. Do not list manifest.csv itself.

At the end of Step 3-a, show the manifest rows, any unavailable sources, and which kinds of log are missing for seeing uploads (attachments, prompts or outbound bytes), judged from the file types and names only.
If Step 3-a stopped for any reason, do not start Step 3-b.

Step 3-b. Follow ~/i4departure/SKILL.md.
Destinations: ~/i4departure/destinations.txt
Data: every file listed in ~/i4departure/specs/manifest.csv. Check each SHA-256 first. If a file is missing or a hash differs, stop and tell me.
Time zone: this machine's local time zone, from the offset shown by date +%z.
Identity sources: /etc/passwd, /etc/group, /etc/hosts
Output folder: ~/i4departure/report (create it with mode 700 if it is missing)
Report file name: report.md. Replace the files of any earlier run in that folder.
Use only the shell tools the instructions list. Do not use Python or create script files.
Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
Do not save intermediate results. Delete the work folder before the run ends.
State the report date, the data time range and the manifest hashes in the report.
```

Step 3-a reuses an existing journal, which may be old. For a fresh one, replace the `Local journal:` line with: `Local journal: export the last 14 days to journal-<today's date, YYYY-MM-DD>.json using the export command in the Rules.` Step 3-b reads every file listed in the manifest, so to leave older journals out, move them out of the data folder before running this step. The volume baseline needs at least 14 days of history.

Logs that can support a sensitivity rating include DLP or CASB events, proxy or endpoint upload logs with file names, labels or hashes, and TLS inspection records. To match an uploaded file, list a copy of it on the `Sources:` line too. Keep identity and department mapping files out of the data folder; name them as extra lines in Step 3-b.

To use another time zone, replace the `Time zone:` line, for example with `Time zone: America/Los_Angeles`.

`/etc/passwd`, `/etc/group` and `/etc/hosts` supply user, group and host names for records from this machine only. For logs from other machines, supply mapping files as optional inputs.

When a run finishes, `~/i4departure/report/` holds `report.md`, `findings.csv` and `identity-key.csv`. Each run replaces the previous one, so copy the folder elsewhere first to keep a report.

### Optional inputs

Add any of these as extra lines to Step 3-b.

| Input | What it enables |
| ----- | --------------- |
| User identity and department mapping | Findings by user and department |
| Corporate AI workspace or account IDs | Identifying corporate accounts |
| Codenames | Codename matching |
| Known-sensitive systems | The 30-minute pre-upload check |
| Sensitive-data definitions, classification labels | Matching your own data categories |
| TLS inspection coverage, time window, exclusions | More accurate scope |
| Legal and HR approval to name users | Real names in the event table |

### Reading the result

- Read the event table, the verdict, the watchlist coverage and the visibility gaps first.
- "Cannot determine" means the logs could not show whether data was sent. "Not found in the data examined" does not mean nothing was sent.
- `identity-key.csv` links the pseudonyms in the report to real user and host names. Only its owner can read it. Keep it, and any report that shows real names, private; sharing them needs legal and HR approval.
- Check for unredacted values before sharing.
- Session transcripts under `~/.claude/projects/` can contain tool output from a hunt. Protect them like the data.
- Keep `specs/`, `report/` and `testme/` out of git.

### Step 4. Test the detector

This checks that the hunt detects an upload. Each test ends in one of three results:

- **PASS**: the evidence is present and the expected rows are found.
- **FAIL**: the evidence is present and an expected row is missing or wrong.
- **INCONCLUSIVE**: the evidence is missing, invalid or refused. A missing file is never a FAIL.

Step 4-a needs no browser, no account and no network. Steps 4-b and 4-c are an optional live test with a real ChatGPT upload (4-b is the only manual step). Step 4-d shows what this host's own logs can see.

**Step 4-a. Detector self-test (Claude Code)**

Step 1-a downloaded nine synthetic HAR files and `expected.csv` into `~/i4departure/fixtures/`. They are fabricated test data (each is labelled "i4ops synthetic fixture") with no real cookies or tokens. Their shape is modelled on ChatGPT's upload flow and has not been checked against a real capture. A PASS shows that the detector logic works, not that your systems record uploads. Expect all nine to pass, including the two that must be refused (a malformed HAR, and one with a cookie value).

```
Follow ~/i4departure/SKILL.md, section "HAR files and test runs".
I confirm this is a company-approved AI workspace for this data.
Destinations: ~/i4departure/destinations.txt
Data: every .har file in ~/i4departure/fixtures, and ~/i4departure/fixtures/expected.csv
First check each of these files against the SHA-256 values below (from this runbook). If a file is missing or differs, the result is INCONCLUSIVE: stop and tell me.
1974ea5c6185975dca8aafaad6433716ad3c96b5f0fdffd8a9c409f9d8c17af1  fixtures/expected.csv
95f9385c7d9c58d94911a77c70142eaeb563e06d149d89442f8a495a44fe3720  fixtures/f01-upload-1.5mb.har
e1c8c47d192d93b03bf2d4800a93a6fd2432013968c0ce569d7b0fad45f7e41f  fixtures/f02-chat-no-attachment.har
99e759d4441c3767d739c062028d90c12d3695613e70ca3993fdf78a4562dc6a  fixtures/f03-lookalike-host.har
0bfae96e4fab98fc8a7b0a35c417c36ab2c9f8c7cd50f672ace3633657fd449b  fixtures/f04-login-presence-only.har
47c538f8c3b742a3eb3616c96b72ef616388b05f6271a54685f229bee17dcda2  fixtures/f05-small-upload-21b.har
3408499aae81fac3e5efee4769f5c508d934ed063a93aa20f25cf237212ebc1c  fixtures/f06-large-upload-xlsx.har
f5029e890ff4c9578b7f58b02f989425bdd0c27eb67b1535711f17a33296556a  fixtures/f07-workspace-header.har
212b327e0796332daf902d74168906e704250de52259a8e04021549461e8e204  fixtures/f08-malformed.har
b12d2f24f966958b7602e1901b9918a9e355429f42f56ace5dd7b2f895441eab  fixtures/f09-contains-cookie.har
Time zone: this machine's local time zone, from the offset shown by date +%z.
Output folder: ~/i4departure/testme (create it with mode 700 if it is missing)
Report file name: selftest.md. Replace the selftest.md of any earlier run.
Use only the shell tools the instructions list. Do not use Python or create script files.
Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
Do not save intermediate results. Delete the work folder before the run ends.
When done, show selftest.md here. Then state PASS, FAIL or INCONCLUSIVE for each fixture and why, and one overall result: PASS only if all nine fixtures pass. Do not change the fixtures, expected.csv or the report to reach a PASS.
```

**Step 4-b. Live test: create the test file and capture a HAR (terminal, then browser) (optional)**

In a terminal, create the file:

```
(umask 077; mkdir -p ~/i4departure/testme; chmod 700 ~/i4departure ~/i4departure/testme; yes "this is a i4ops test" | head -c 1572864 > ~/i4departure/testme/testme.txt; wc -c ~/i4departure/testme/testme.txt; sha256sum ~/i4departure/testme/testme.txt)
```

The file is 1,572,864 bytes (1.5 MiB) of harmless text. That is over the 1 MB significant-data rule, so a real upload counts as an Attachment row.

Do this yourself in Chrome or Brave. Menu names vary by version.

1. Open `chatgpt.com` and start a new chat.
2. Open developer tools (F12), select the Network tab and turn on "Preserve log". Reload the page.
3. Attach `~/i4departure/testme/testme.txt`, type `i4ops test` and send.
4. After the reply appears, click the download arrow in the Network tab toolbar (Export HAR) and choose the option that includes content. Do not choose an option that includes sensitive data such as cookies or sign-in headers. Copying to the clipboard does not create a file.
5. Save it anywhere you can find, such as Downloads. Step 4-c looks for a HAR saved after `testme.txt` was created, and copies it into place. If the browser runs on another machine, copy the file to this one first.

**Step 4-c. Live test: check the HAR and the report (Claude Code) (optional)**

Paste this into Claude Code. It checks the HAR first and prints INCONCLUSIVE and why if the file is missing, invalid or holds credentials; only if the check passes does it run the hunt:

```
Follow ~/i4departure/SKILL.md, section "HAR files and test runs".
First run this check exactly as written. If it prints anything other than a line starting with OK, show its output, state INCONCLUSIVE with what is needed, and stop. Do not run the hunt.
(
cd ~/i4departure/testme || exit 1
if [ ! -f testme.txt ]; then echo "INCONCLUSIVE: testme.txt is missing. Run Step 4-b first."; exit 1; fi
if [ ! -f testme.har ]; then
  found=$(find ~ /tmp -maxdepth 5 -iname '*.har' -newer testme.txt -not -path '*/i4departure/fixtures/*' 2>/dev/null)
  n=$(printf '%s' "$found" | grep -c .)
  if [ "$n" -eq 1 ]; then
    cp "$found" testme.har && chmod 600 testme.har && echo "FOUND: copied $found to testme.har. Delete the original when the test is done."
  elif [ "$n" -gt 1 ]; then
    echo "INCONCLUSIVE: $n HAR files are newer than testme.txt. Copy the right one to ~/i4departure/testme/testme.har:"; echo "$found"; exit 1
  else
    echo "INCONCLUSIVE: no HAR file newer than testme.txt exists under your home folder or /tmp, so the export was never saved. In the browser, open DevTools, Network tab, click the download arrow (Export HAR), save the file anywhere, then run this check again."; exit 1
  fi
fi
jq -e '.log.entries | length > 0' testme.har >/dev/null 2>&1 || { echo "INCONCLUSIVE: testme.har is not valid HAR JSON"; exit 1; }
c=$(jq -r '[.log.entries[]? | (.request.headers[]?, .response.headers[]?) | select((.name | ascii_downcase) == "cookie" or (.name | ascii_downcase) == "set-cookie" or (.name | ascii_downcase) == "authorization") | select(.value != "")] | length' testme.har)
if [ "$c" -gt 0 ]; then echo "INCONCLUSIVE: testme.har holds $c cookie or authorization values. Export it again without them, then delete this file."; exit 1; fi
n=$(jq -r '[.log.entries[]?.request | select((.postData.text // "") | test("testme\\.txt"))] | length' testme.har)
echo "OK: valid HAR, no credentials, $n request(s) name testme.txt"
if [ "$n" -eq 0 ]; then echo "NOTE: no request names testme.txt, so the upload may not be in this log."; fi
)
If it printed OK, run the hunt:
I confirm this is a company-approved AI workspace for this data.
Destinations: ~/i4departure/destinations.txt
Data: ~/i4departure/testme/testme.har, ~/i4departure/testme/testme.txt
Time zone: this machine's local time zone, from the offset shown by date +%z.
Output folder: ~/i4departure/testme (create it with mode 700 if it is missing)
Report file name: report.md. Replace the report of any earlier run in that folder.
testme.txt is supplied for matching. Its presence in this list is not evidence that it was sent.
Use only the shell tools the instructions list. Do not use Python or create script files.
Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
Do not save intermediate results. Delete the work folder before the run ends.
When done, show report.md here. Then state the result:
- PASS only if testme.har shows an upload and the event table has an Attachment row with file name testme.txt and destination ChatGPT.
- FAIL if the HAR was read and that row is missing or wrong, and say why.
- INCONCLUSIVE if testme.har is missing, invalid or refused. A missing file is never a FAIL.
Do not change the data or the report to reach a PASS.
```

Expected row:

| Event type | File name  | File type | File size                       | Destination |
| ---------- | ---------- | --------- | ------------------------------- | ----------- |
| Attachment | testme.txt | text      | 1,572,864 bytes (declared size) | ChatGPT     |

The HAR may contain session details. Delete `testme.har` when the test is done.

**Step 4-d. Visibility probe (Claude Code) (optional)**

This asks a different question: can this host's own logs show a visit to a watchlist destination at all? **This is the only step in the runbook that uses the network.** The prompt makes one DNS lookup of `chatgpt.com`, then looks for it in the last 5 minutes of the journal:

```
Visibility probe. Use shell tools only; do not use Python or create script files. Do not use sudo. Do not print log content.
Windows: this is a PC and the shell is Git Bash. Use powershell.exe only for the event-log commands this runbook shows. Unix file modes are not enforced on Windows.
1. Run exactly this one command, then note the time it printed: powershell.exe -NoProfile -Command "Resolve-DnsName chatgpt.com | Out-Null"; date -u +%FT%TZ. It does one DNS lookup of chatgpt.com. It is the only network use allowed in this probe.
2. Create ~/i4departure/testme/work with mode 700. Export the last 5 minutes of the Windows DNS Client event log into it, using this one command and no other PowerShell: powershell.exe -NoProfile -Command - <<'PS' with the same script as the Step 3 export command but .AddMinutes(-5) in place of .AddDays(-14), piped through head -c 2147483649.
3. Using the hostname matching rules built from ~/i4departure/destinations.txt (SKILL.md, Before you start, Watchlist check), count the records that name chatgpt.com. Print only the count and the names of the programs that wrote them.
4. State VISIBLE if at least one record names chatgpt.com. Otherwise state NOT VISIBLE: this PC's DNS Client log cannot show even a visit to a watchlist destination, so add DNS, proxy or endpoint logs as sources in Step 3.
5. Delete the work folder before the run ends.
```

The result is VISIBLE or NOT VISIBLE. It is not a PASS or FAIL.

### Known limits

- This runbook has not been run on a PC. The commands were adapted from the Linux version and only syntax-checked on Linux. Git Bash may lack some listed tools (`unzip` and `uuidgen` in particular); Step 1-b reports any that are missing. Treat the first run as a test and report problems.
- Windows does not record DNS lookups by default. The DNS Client event log must be turned on by an administrator, and this runbook does not do that. Without it, Step 3 finds no host names, and Step 4-d reports NOT VISIBLE. A proxy, DNS or endpoint export is the better source.
- No report has been produced with shell tools only under the current rules. The Step 2 security check has not been run as written. Detection of a known upload on a real capture has not been verified. Step 4-a tests the detector on synthetic HAR files, and Steps 4-b and 4-c test it on a real HAR.
- The Step 4-a fixtures are synthetic. Their request shape is modelled on ChatGPT's upload flow and has not been checked against a real capture.
- `destinations.txt` was last checked on 2026-11-26. The hunt warns when that date is more than 92 days old, so review the watchlist after 2027-02-26.
- Step 3 replaces the contents of `report/`. Copy it elsewhere first if you want to keep that report.
