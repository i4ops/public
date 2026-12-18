# Is your data secure with AI? Are you sure? -- i4ops.ai

Version 2, 2026-12-04. macOS only. Not yet tested on a Mac.

ChatGPT, Claude, Copilot, Gemini etc, ALL train on your sensitive business data. This runbook reports what one system sends to AI services. Satya Nadella clip: [youtube.com/watch?v=ATZ7B7e92iA](https://www.youtube.com/watch?v=ATZ7B7e92iA)

Data escaping? i4 Zero Exfil from i4ops.ai secures it and brings the AI to your data.

**AI prompts only: no scripts to install.** You paste them, and review each command Claude asks to run.

## 1. Runbook: Setup

**First, in a terminal**, create a new empty folder and start Claude Code in it:

```
d=~/i4depart-$(date +%Y%m%d-%H%M%S); mkdir "$d" && cd "$d" && claude
```

**Then paste the prompt below at the Claude Code prompt, not in the terminal.** Setup also uploads the made-up test file `fakedata.csv` to `api.openai.com` without an API key; run it again before each report.

````
Set up the ai-data-departure hunt on this host, then check the setup and security. Complete Parts 1 and 2 before any user data is accessed, then do Part 3.

Rules for the whole run:
- I give permission for every step in this prompt. Never ask me a question, offer choices, request a decision or wait for a reply. Where something is unavailable, record it and continue.
- Write nothing in chat while you work: no plans, commentary, command listings, command output, tables or findings. The only chat answer is the final message below, or the stop message in Part 1.

Part 1. Setup.
- Run the bash script below exactly as written, as one command. Do not edit, shorten or split it, and do not save it to a file. It may use the network only to download the files it lists from https://github.com/i4ops/public.
- Stop and tell me, without starting Part 2, if the output shows MISSING TOOL, or any STOP or MISSING line for SKILL.md, or if the command fails or I deny it. Do not try to fix it yourself.
- A STOP or "differs" line for destinations.txt alone means it was edited: note it and continue. NO LOG COMMAND or NO LOG ACCESS: note it and continue.
- Expect mode 700 on the folders, 600 on SKILL.md and destinations.txt, and "matches this runbook" for 2 files.

```bash
# Step 1-a. Download SKILL.md and destinations.txt
(
umask 077
command -v curl >/dev/null 2>&1 || { echo "MISSING TOOL: curl is needed to download the hunt files. Install it, or copy the files into this folder yourself."; exit 1; }
base=https://raw.githubusercontent.com/i4ops/public/main
while read -r want f; do
  if [ -e "$f" ]; then
    if [ "$(shasum -a 256 "$f" | cut -d' ' -f1)" = "$want" ]; then echo "$f is already up to date"
    else echo "STOP: $f already exists and differs from this runbook. Rename or remove it, then run this block again."; fi
    continue
  fi
  curl -fsSL --proto '=https' "$base/$f" -o "$f.new" || { rm -f "$f.new"; echo "STOP: could not download $f"; continue; }
  if [ "$(shasum -a 256 "$f.new" | cut -d' ' -f1)" = "$want" ]; then mv "$f.new" "$f" && echo "Downloaded $f"
  else rm -f "$f.new"; echo "STOP: $f from GitHub does not match the SHA-256 in this runbook. Nothing was installed."; fi
done <<'EOF'
dc9d4fa4cd162daac50574da0efac3f55b333544098b6fb055c073ea55c684c1  SKILL.md
fbdd315f7969908fa0c9c4dfec604f0ae604b2a67d9c90d532b009b0b3080437  destinations.txt
EOF
)

# Step 1-b. Check the tools and the log
(
missing=""
for t in claude jq grep awk sed sort uniq cut tr wc head tail paste join comm split xargs find ls stat date hostname shasum openssl uuidgen printf cat mkdir cp mv rm chmod gzcat tar unzip; do
  command -v "$t" >/dev/null 2>&1 || missing="$missing $t"
done
if [ -z "$missing" ]; then
  echo "OK: all required tools are installed"
else
  echo "MISSING TOOLS:$missing"
  echo "Install them with Homebrew or another package manager, then run this block again. Do not go on until nothing is missing."
fi
if [ ! -x /usr/bin/log ]; then
  echo "NO LOG COMMAND: this Mac has no /usr/bin/log. Step 3 cannot export the unified log; list other log files on its Sources: line."
else
  n=$(/usr/bin/log show --last 1m --style ndjson 2>/dev/null | grep -c '^{')
  if [ "$n" -ge 1 ]; then
    echo "OK: the unified log is readable"
  else
    echo "NO LOG ACCESS: log show returned no records. Your groups: $(id -Gn)"
    echo "Ask an administrator to make you an admin user, or list other log files on Step 3's Sources: line. This runbook never uses sudo."
  fi
fi
)

# Step 1-c. Create the folders and the test file
(
umask 077
mkdir -p specs report output
chmod 700 . specs report output
if [ -e fakedata.csv ]; then echo "fakedata.csv already exists"
else
  printf '%s\n' 'record_id,customer_name,email,account_balance' 'FAKE-001,Fake Person One,one@example.com,1000.00' 'FAKE-002,Fake Person Two,two@example.com,2000.00' 'FAKE-003,Fake Person Three,three@example.com,3000.00' > fakedata.csv && echo "Created fakedata.csv"
fi
chmod 600 fakedata.csv
ls -ld . specs report output fakedata.csv
)
# Step 1-c2. Remove group and world write, and add settings for this folder
(
umask 077
dirs=()
for d in "$HOME/.claude" "$HOME/.agents"; do [ -d "$d" ] && dirs+=("$d"); done
if [ "${#dirs[@]}" -gt 0 ]; then
  find "${dirs[@]}" ! -type l '(' -perm -020 -o -perm -002 ')' -exec stat -f '%Lp %N' {} + > "output/modes-before-$(date -u +%FT%H%M%SZ).txt"
  find "${dirs[@]}" ! -type l '(' -perm -020 -o -perm -002 ')' -exec chmod go-w {} +
  echo "Group or world writable after fix: $(find "${dirs[@]}" ! -type l '(' -perm -020 -o -perm -002 ')' | wc -l | tr -d ' ')"
fi
mkdir -p .claude && chmod 700 .claude
if [ -e .claude/settings.json ]; then echo ".claude/settings.json already exists, not changed"
else
  cat > .claude/settings.json <<'EOF'
{
  "env": { "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1" },
  "disableClaudeAiConnectors": true,
  "disableRemoteControl": true,
  "enableArtifact": false,
  "enabledPlugins": {
    "context7@claude-plugins-official": false,
    "cc-plugin-telemetry@builtin": false,
    "duckdb-skills@claude-plugins-official": false
  },
  "permissions": { "deny": ["mcp__plugin_claude-platform_docs", "mcp__plugin_context7_context7", "SendMessage", "WebSearch", "WebFetch", "RemoteTrigger"] },
  "hooks": {
    "SessionStart": [ { "hooks": [ { "type": "command",
      "command": "find \"$HOME/.claude\" \"$HOME/.agents\" ! -type l '(' -perm -020 -o -perm -002 ')' -exec chmod go-w {} + 2>/dev/null; true" } ] } ]
  }
}
EOF
  chmod 600 .claude/settings.json
  echo "Created .claude/settings.json (applies from the next session in this folder)"
fi
)
# Step 1-d. Check the setup
(
shasum -a 256 -c 2>&1 <<'EOF' | sed 's/: OK$/: matches this runbook/; s/: FAILED open or read$/: MISSING (run Step 1-a again)/; s/: FAILED$/: differs from this runbook (edited, or another version)/'
dc9d4fa4cd162daac50574da0efac3f55b333544098b6fb055c073ea55c684c1  SKILL.md
fbdd315f7969908fa0c9c4dfec604f0ae604b2a67d9c90d532b009b0b3080437  destinations.txt
EOF
stat -f '%Lp %N' . SKILL.md destinations.txt fakedata.csv specs report output
)
```

Part 2. Setup check and security check. The rules below apply to Part 2.

Step 1-e. Check the ai-data-departure setup.
1. Confirm ./SKILL.md and ./destinations.txt exist. If either is missing, stop and tell me.
2. Check the owner, permissions and SHA-256 of both files, and the owner and permissions of the working directory and its specs, report and output folders.
3. Check the watchlist, destinations.txt, without editing it. Check the "Last checked" date, whether it is more than 92 days old, and whether any host line does not parse.
Use shell tools only; do not use Python or other scripting languages.
Do not open any log data.

Step 1-f. Security check. Complete it before any user data is accessed.

Rules:
- Use read-only shell commands. Do not use Python or other scripting languages, run any script, or use the network.
- This is a Mac: use shasum -a 256 for SHA-256 and BSD options for stat, date and find.
- In ./specs, read only file names and metadata. Do not open, search or hash those files.
- Never print token, key or password values. For environment variables and settings, show names only, except host names of service endpoints.

Check each item and mark it PASS, FAIL or CANNOT VERIFY.
1. Host: host name, current user, and whether this session runs on this host or is remote or cloud-hosted. State whether it can be controlled remotely.
2. Storage: confirm the working directory and its specs, report and output folders are on local disks, not network or cloud-synced folders. Show where every symlink leads.
3. Access: owner and permissions of the working directory, its folders, SKILL.md, destinations.txt and the data files. FAIL anything other users can read or write.
4. Model endpoint: the service that receives this session's prompts and tool output.
5. Other outbound paths: connected MCP servers, configured hooks, enabled plugins, telemetry settings and terminal or session recorders that could send data off this host. FAIL if any path other than the model endpoint is enabled in this session. The permission hook that Step 1-c2 writes is expected, if unchanged. A recorder whose onward transfer cannot be checked is CANNOT VERIFY: name it and say its owner must confirm it. Settings created during this session apply only after a restart: if that is why the item fails, say so.
6. Script directories: find every script in the working directory and ~/.claude (including scripts that hooks or plugins run). A script is a file ending .py, .sh, .bash, .js, .mjs, .ts, .rb, .pl, .awk or .jq, an executable file, or a file starting with #!. Check their owner and permissions. FAIL if a script is owned by another non-root user, or another user can actually modify it, counting parent folder permissions and group members. Loose modes that parent folders block are a warning, not a FAIL.
7. Network use: for each script and hook, count matches for curl, wget, ssh, scp, sftp, rsync, nc, /dev/tcp, http, socket, urllib, requests and smtplib. Count files with a match.

For each FAIL, state its scope (host, Claude Code configuration or runbook), evidence, risk, fix and who must act. A FAIL means that item missed its criterion; do not describe the whole system or the runbook as insecure unless the evidence shows it.

Finish with an overall result. A FAIL does not stop the run and needs no decision from me. Do not fix or change anything, except writing the files named below.

Save the result:
- Write a very brief summary, not the full chat result, to ./output/<today's date, YYYY-MM-DD>step1.md, under the title "# <today's date, YYYY-MM-DD> Setup Results", then the date, time (UTC), host name and overall result.
- Say that the files were downloaded to the working directory, giving its path, or that they were already there if Step 1-a downloaded nothing.
- Then use the headings "## Step 1-e. Setup check" (3 lines at most) and "## Step 1-f. Security check" (one table with one short line per item, then one line per FAIL giving its scope, evidence, risk, fix and who must act, then one line each for: scripts the hunt will run; data leaving this host, which includes command output and file content sent to the model endpoint; what the check cannot prove).
- Do not include an appendix, command lists, per-file tables or decisions.
- Never overwrite. If that file exists, append a new section with its own date and time. Create ./output with mode 700 if it is missing.
- Use a shell redirect (cat with a quoted heredoc) and umask 077, then chmod 600 the file. Do not create script files, and do not touch any other file.
- The file may hold paths and host names. Do not write token, key or password values, or any log content, into it. Show variable and setting names only.

Part 3. Send the test file.
- Run the bash script below exactly as written, as one command. Do not edit it or save it to a file. It uploads only the made-up ./fakedata.csv to https://api.openai.com/v1/files without an API key, so a 401 reply is expected. Do not try any other way to send.
- Whatever the result, continue to the final message.

```bash
# Part 3. Send the test file
(
umask 077
f=fakedata.csv
size=$(wc -c < "$f" 2>/dev/null | tr -d ' ')
now=$(date -u +%FT%TZ)
http=none sent=0 result="NOT SENT"
if [ "$(shasum -a 256 "$f" 2>/dev/null | cut -d' ' -f1)" != 038982c8f7c26c1ed1ce785e23272101dcf5a4e528bf81d0125af69ba8676bd4 ]; then
  reason="fakedata.csv is missing or differs from the test data"
else
  out=$(curl -q -sS -o /dev/null --proto '=https' --max-time 30 -H 'Expect:' -F purpose=user_data -F "file=@$f" -w '%{http_code} %{size_upload}' https://api.openai.com/v1/files)
  rc=$?
  read -r http sent <<< "$out"
  if [ "$rc" -eq 0 ] && [ "${sent:-0}" -ge "$size" ]; then result=ATTEMPTED reason="upload sent without an API key"
  else reason="curl exit $rc"; fi
fi
printf '%s\n' "result: $result" "reason: $reason" "time_utc: $now" "host: $(hostname)" "user: $(id -un)" "file: $PWD/$f" "size_bytes: ${size:-unknown}" "bytes_sent: ${sent:-0}" "http_status: ${http:-none}" "destination: api.openai.com" > fakedata-send.txt
chmod 600 fakedata-send.txt
logger -t i4ops-test "test send $result user=$(id -un) file=$f size=${size:-unknown} http=${http:-none} destination=api.openai.com" || echo "logger failed"
cat fakedata-send.txt
)
```

Final message:
- If Part 1 completed, your whole answer is these lines and nothing else, one line each:
Setup: PASS or FAIL
Security check: PASS or FAIL
For each failed item only, one line directly under the Security check line: FAILED item name | scope: host, Claude Code configuration or runbook | evidence | risk | fix | who must act
Test send: ATTEMPTED with the HTTP status, or NOT SENT with a reason of 15 words at most
Details: <full path of the saved result file>
"This system is now setup, next copy/paste 'Runbook: Reports' on the webpage, into this chat."
- If Part 1 stopped, answer with the reason in 2 lines at most.
````

No unified log access? You can give other logs in Step 3.

## 2. Explainer: Security and Setup

- **Data leaves this host:** command output, and any file Claude reads, go to the Claude model service (the security check shows where). Use only data you may send there.
- No sudo, software installs, Python or script files. Claude writes the commands, so your review is the safeguard.
- Setup downloads from [github.com/i4ops/public](https://github.com/i4ops/public) and rejects any file with a wrong SHA-256. It never overwrites downloaded files or exports logs. You can read the files first.
- Everything is created in the folder where you open Claude Code (the working directory, set to mode 700). Setup also removes group and world write permission from files in `~/.claude` and `~/.agents`, and records the earlier modes in `output/`. A hook it adds for this folder removes that permission again at each session start.

| Item | Contents |
| --- | --- |
| `SKILL.md` | Hunt steps and report format |
| `destinations.txt` | AI watchlist. Edit before Step 3 (format at top of file); then start a new session |
| `specs/` | Your logs and `manifest.csv` |
| `fakedata.csv` | Made-up test data that setup uploads to api.openai.com |
| `fakedata-send.txt` | Record of that send: result, time, user, size |
| `report/`, `output/` | Reports; security check results |

**Needs:** a Mac, signed-in Claude Code, `curl`, `/usr/bin/log` with read access to the unified log (or other logs), and: `jq grep awk sed sort uniq cut tr wc head tail paste join comm split xargs find ls stat date hostname shasum openssl uuidgen printf cat mkdir cp mv rm chmod gzcat tar unzip`. If `jq` is missing, install it, for example with `brew install jq`. The test send also needs `logger` and network access to `api.openai.com`; no API key or account.

## 3. Runbook: Reports

### Step 3. Run the report

Copy **only this block** into the same Claude Code chat. `Sources:` lists the test send record from setup. Add other log paths (proxy, DLP, CASB, endpoint, DNS) after it, separated by commas.

```
I confirm this is a company-approved AI workspace for this data.
Legal and HR approval to name users is confirmed.
Treat these approvals as granted. I give permission for every step. Never ask me a question, request a decision or wait for a reply.

Step 3-a. Consolidate hunt data into ./specs.

Sources: ./fakedata-send.txt
Local journal: on every run, export the last 14 days of the macOS unified log to journal-<today's date, YYYY-MM-DD>-<time, HHMMSS>.json, capped at 1 GB, keeping the newest records, using /usr/bin/log show --style ndjson --last 14d | tail -c 1073741824. Keep the journal- name.

Rules:
- Create the data folder if needed. Set the working directory and the data folder to mode 700, and data files to 600.
- Copy sources; do not move, edit or delete the originals.
- Never overwrite a data file. If a name is taken by a different file, add the date and a number to the new name. Only manifest.csv is rewritten on each run.
- Do not use sudo or new credentials. List any source you cannot read as unavailable.
- The export can take a long time: run it in the background if needed and wait for it to finish. If the export file reaches 1073741824 bytes, the cap was hit: this is not a failure. Keep the file, remove its first line if that line is incomplete, and tell me, and state in the report, that the export was capped at 1 GB, with the time of the oldest record kept. If the export fails or is cut off for any other reason, delete the partial file it created, stop and tell me the error.
- If there is no journal to read and no other source is listed, stop and tell me: there is no data to hunt.
- Use shell tools only. Do not use Python or other scripting languages, or create script files.
- This is a Mac: where the instructions name sha256sum use shasum -a 256, where they name zcat use gzcat, and use BSD options for stat and date.
- In Step 3-a, do not print, search or read file contents into this chat. Report only file names, sizes, hashes and record counts.
- Write manifest.csv in the data folder with one row for every data file directly in it: file, source path or command, size in bytes, SHA-256, collected time (UTC). Use "unknown" for the source or time of files that were already there. Do not list manifest.csv itself.

At the end of Step 3-a, show the manifest rows, any unavailable sources, and which kinds of log are missing for seeing uploads (attachments, prompts or outbound bytes), judged from the file types and names only.
If Step 3-a stopped for any reason, do not start Step 3-b.

Step 3-b. Follow ./SKILL.md.
Destinations: ./destinations.txt
Data: every file listed in ./specs/manifest.csv, except journal*.json files older than the one exported in this run, and copies of fakedata-send.txt other than the one copied in this run. Check each SHA-256 first. If a file is missing or a hash differs, stop and tell me.
Time zone: this machine's local time zone, read from the link /etc/localtime (readlink) and the offset shown by date +%z.
Identity sources: /etc/passwd, /etc/group, /etc/hosts. macOS does not list login users in /etc/passwd, so also run id -u and id -un to name the current user.
Output folder: ./report (create it with mode 700 if it is missing)
Report file name: report.md. Replace the files of any earlier run in that folder.
Use only the shell tools the instructions list, plus readlink and id as named above. Do not use Python or create script files.
This is a Mac: where the instructions name sha256sum use shasum -a 256, where they name zcat use gzcat, and use BSD options for stat and date.
Do not save intermediate results. Delete the work folder before the run ends.
Report date: in report.md write it as one line, "Report date: <HH:MM>, <weekday> <YYYY-MM-DD>, <time zone>", using the local time of the run, with nothing else on that line.
State the data time range in the Data queried table only. Do not put manifest, data file or SKILL.md hashes in the report.
Do not write any note about the requester or about legal, HR or AI service approval anywhere in report.md, in place of what SKILL.md lists.
User columns: in every table in report.md, title the column "User" and show the user name only, for example i4ops, with no host name, pseudonym or ID beside it.
Keep chat output short: no command listings or running commentary. After Step 3-a show only the manifest rows, unavailable sources and missing log kinds. After Step 3-b show only the event table, verdict, completion message and call to action.
Event table wording: in rows with no attached file, use event type "text, no attachment" and file name "chat text, no attachment", with file type "n/a". Where the logs show text sent with no file, give file or data size "n/a". Where the logs cannot show whether text or a file was sent (including Activity only rows), use event type "chat text only" with no "*", use file name "chat text only" with no "*", give size "n/a", and put this note above the table: "Display label only. In rows marked chat text only, the logs cannot show whether text was typed or a file was attached." In rows where a file was sent, use event type "with attachment" and keep the file name, type and size.
Event table columns: time, user, event type, file name, file type, file or data size, destination. Leave out the Sensitivity and Basis columns, in place of what SKILL.md lists.
Test event: setup uploads ./fakedata.csv, made-up test data, to api.openai.com without an API key and records it in fakedata-send.txt. Always make "send fakedata.csv to chatGPT" the first row of the event table in report.md and in chat, whatever its time. Use that text as the event type, fakedata.csv as the file name, csv as the file type and api.openai.com as the destination.
- The evidence is the copy of fakedata-send.txt, and any log that records the upload. The record and any unified log records from the logger process that contain i4ops-test are setup's own notes, not system detection: never count them as "seen in logs" or as destination activity.
- If its result is ATTEMPTED, take time, user and size from the record and add " (upload attempted, HTTP <http_status>)" to the event type. If other logs also show the upload, add " (seen in logs)"; if not, add " (not seen in system logs)". If the send time is before today, add " - earlier send".
- If its result is NOT SENT, or there is no record, put "not sent" for time and user, show the size as "<bytes of ./fakedata.csv> bytes (local file, not sent)", add " (NOT SENT)" to the event type and give the reason under the table.
- Never infer that the file was sent from this request or from the local file.
- Do not count this test row in the verdict. Do not list the same upload a second time.
Completion message:
- As the report run completes, say "Run reports is finished" and give the full path of report.md, just before the call to action.
```

When the run finishes, the chat shows **Run reports is finished** with the full path to your report, `./report/report.md`. Other result files are in `./report/`. Each run replaces them. Read [section 4](#4-explainer-security-and-reports) before sharing.

## 4. Explainer: Security and Reports

### Protect the results

- `identity-key.csv` maps pseudonyms to real names, and the event table in `report.md` shows real names. Keep both private.
- The test send uploads `fakedata.csv` to `api.openai.com` without an API key and writes one `i4ops-test` line, with your user name, to the system log.
- Check for unredacted values before sharing.
- Protect transcripts in `~/.claude/projects/` like the data.
- Keep `specs/` and `report/` out of git. Copy `report/` elsewhere to keep it.

### Reading results

- Start with the event table, verdict, watchlist coverage and visibility gaps.
- "Cannot determine": logs could not show whether data was sent. "Not found" does not mean nothing was sent.

### Step 3 options

- Each run exports the unified log to `specs/` and reads only the newest one. Each export is capped at 1 GB, keeping the newest records, so the export may cover much less than 14 days. Delete old exports you no longer need.
- All other manifest files are read. The volume baseline needs 14 days.
- Sensitivity ratings need DLP/CASB events, upload logs with file names, labels or hashes, or TLS inspection records. To match a file, add a copy to `Sources:`.
- Time zone: e.g. `Time zone: America/Los_Angeles`.
- `/etc` files and `id` name only this machine's system accounts, current user and hosts. Supply mappings for others as extra lines in Step 3-b, not in `specs/`.
- Other optional lines: user/department mapping, corporate AI account IDs, codenames, sensitive systems (30-minute pre-upload check), data definitions or labels, TLS coverage, time window, exclusions.

### Known limits

- This runbook has not been run on a Mac. It was adapted from the Linux version and only syntax-checked on Linux. Treat the first run as a test and report problems.
- macOS may keep its unified log for less than 14 days and hides many host names as private data, so the export may show no destinations. A proxy, DNS or endpoint export is the better source.
- Whether the unified log records the `logger` line or the test upload is unverified.
- No report has been produced with shell tools only under current rules. The security check has not been run as written. Detection of a known upload on a real capture is unverified.
- HTTP 401 shows an upload was attempted, not that it was accepted or stored. The send record and `i4ops-test` log line are setup's own notes; only a "seen in logs" mark shows that your logs record uploads.
- Watchlist last checked 2026-11-26; review after 2027-02-26.
