# Want to KNOW your sensitive data is secure with AI? -- i4ops.ai

Version 3, 2026-12-02. Linux only.

**Why this matters.** Frontier AI (ChatGPT, Claude, Copilot, Gemini etc) trains on your sensitive business data, sacrificing your unique ability to create customer value. This diagnostic tool gives an objective look at a single system without security intrusions. Don't take my word for it: Satya Nadella brief clip - https://www.youtube.com/watch?v=ATZ7B7e92iA

In the likely event you find your data is escaping, consider i4 Zero Exfil to secure your data, and bring the AI to your data.
i4ops.ai uniquely, provably, affordably protects your sensitive business data including valid users and AI agents; while still allowing low friction AI innovation.

**This is a runbook of AI skills/prompts. No code runs on your system.**

Follow the steps of this runbook. It generates a report showing communications from a single system (typically sensitive data) to Frontier AI(s). You need this runbook plus two plain-text files in https://github.com/i4ops/public, `SKILL.md` and `destinations.txt`. Step 1 downloads them.

This runbook has two sections: **Setup** (once per machine) and **Run-report** (each time you want a report).

| Event type | File name  | File type | File size                                      | Destination |
| ---------- | ---------- | --------- | ---------------------------------------------- | ----------- |
| Attachment | testme.txt | text      | 21 bytes, or "not visible" if the HAR lacks it | ChatGPT     |

That is the kind of row the report's event table shows. Step 4 produces this one as a test.

## Setup

Check the system, install the hunt files, then check the setup and security. Do this once per machine.

### What you need

| Need | Why | Checked in |
| ---- | --- | ---------- |
| A Linux system with a terminal (bash) | Everything runs on this one system | |
| Claude Code, installed and signed in | Runs the steps | Step 1 |
| These tools: jq grep awk sed sort uniq cut tr wc head tail paste join comm split xargs find ls stat date hostname sha256sum openssl uuidgen printf cat mkdir cp mv rm chmod zcat tar unzip | The hunt is allowed to use only these tools | Step 1 |
| `curl` | Step 1 only: downloads the two hunt files. The hunt never uses the network | Step 1 |
| `journalctl` and read access to the system journal | The default log source in Step 3. Without it, supply other logs | Step 1 |
| Proxy, DLP, CASB, endpoint or DNS exports (best) | A host journal alone rarely records uploads | Step 3 |
| Chrome or Brave, and a ChatGPT account | The Step 4 test only | |

The runbook never installs software and never uses sudo. If Step 1 lists a missing tool, install it yourself with your package manager (`uuidgen` is in `uuid-runtime` on Debian and Ubuntu, and in `util-linux` on Fedora and RHEL).

### What Setup creates

| Path | Created in | What it is |
| ---- | ---------- | ---------- |
| `~/i4departure/` | Step 1 | Working folder, mode 700 |
| `~/i4departure/SKILL.md` | Step 1, downloaded | The hunt steps and report format. Claude follows it in Steps 3 and 4 |
| `~/i4departure/destinations.txt` | Step 1, downloaded | The watchlist of AI providers and their hosts |
| `~/i4departure/specs/` | Step 1 | Data folder. Step 3 adds your logs and `manifest.csv` |
| `~/i4departure/report/` | Step 1 | Step 3 writes `report.md`, `findings.csv` and `identity-key.csv` here |
| `~/i4departure/testme/` | Step 1 | Step 4 test files |
| `~/i4departure/output/` | Step 1 | Step 2 writes its results to `output/<date>step1.md` |

Nothing else is created: no symlink, no change to `~/.claude` and no installed software. `SKILL.md` and `destinations.txt` are plain text. Read them at https://github.com/i4ops/public before you download them.

### Security rules

You review and edit human-readable AI prompts, then copy and paste them into Claude Code. Commands run on this one system only: no Python, no other scripting runtimes and no script files. Claude still writes the commands, so these rules depend on your review of each permission request.

Commands run here, but their output, and any file content Claude reads, go to the Claude model service. Run this only on data you are allowed to send there. Step 2 shows where that service is.

### Step 1. Set up this system (terminal)

Paste this one block into a terminal. It is the only block that does not go into Claude Code. It downloads `SKILL.md` and `destinations.txt` from https://github.com/i4ops/public into `~/i4departure/`, refusing any file whose SHA-256 differs from the hash in this runbook (Step 1-a). Then it checks the tools and the journal (Step 1-b), creates the folders in the table above (Step 1-c), and checks the two files again (Step 1-d). It does not touch your logs. Download the files yourself and read them first if you wish; the block never overwrites a file that already exists.

The block runs in subshells, so a failed check prints a message and does not close your terminal. If a message says MISSING, NO JOURNAL ACCESS or STOP, fix that and run the block again.

```
# Step 1-a. Download SKILL.md and destinations.txt
(
umask 077
command -v curl >/dev/null 2>&1 || { echo "MISSING TOOL: curl is needed to download the hunt files. Install it, or copy SKILL.md and destinations.txt into ~/i4departure yourself."; exit 1; }
mkdir -p ~/i4departure && cd ~/i4departure || exit 1
base=https://raw.githubusercontent.com/i4ops/public/main
for pair in SKILL.md:b5fd24bca17fd1f845e13b273c5b610affdbbc15f5ba92098b7ae6e2a57cf3e9 destinations.txt:73b2c72f4237391412b14a6b59535aa97503eb93c7c296b86c076e85cb30394f; do
  f=${pair%%:*}; want=${pair##*:}
  if [ -e "$f" ]; then
    if [ "$(sha256sum "$f" | cut -d' ' -f1)" = "$want" ]; then echo "$f is already up to date"
    else echo "STOP: $f already exists and differs from this runbook. Rename or remove it, then run this block again."; fi
    continue
  fi
  curl -fsSL --proto '=https' "$base/$f" -o "$f.new" || { rm -f "$f.new"; echo "STOP: could not download $f"; continue; }
  if [ "$(sha256sum "$f.new" | cut -d' ' -f1)" = "$want" ]; then mv "$f.new" "$f" && echo "Downloaded $f"
  else rm -f "$f.new"; echo "STOP: $f from GitHub does not match the SHA-256 in this runbook. Nothing was installed."; fi
done
)

# Step 1-b. Check the tools and the journal
(
missing=""
for t in claude jq grep awk sed sort uniq cut tr wc head tail paste join comm split xargs find ls stat date hostname sha256sum openssl uuidgen printf cat mkdir cp mv rm chmod zcat tar unzip; do
  command -v "$t" >/dev/null 2>&1 || missing="$missing $t"
done
if [ -z "$missing" ]; then
  echo "OK: all required tools are installed"
else
  echo "MISSING TOOLS:$missing"
  echo "Install them with your package manager, then run this block again. Do not go on until nothing is missing."
fi
if ! command -v journalctl >/dev/null 2>&1; then
  echo "NO JOURNALCTL: this system has no journalctl. Step 3 cannot export a journal; list other log files on its Sources: line."
else
  n=$(journalctl --system -n 1 -q --no-pager -o json 2>/dev/null | wc -l)
  if [ "$n" -ge 1 ]; then
    echo "OK: the system journal is readable"
    journalctl --disk-usage 2>/dev/null
  else
    echo "NO JOURNAL ACCESS: you cannot read the system journal. Your groups: $(id -nG)"
    echo "Ask an administrator to add you to the adm or systemd-journal group, then log in again. Or list other log files on Step 3's Sources: line. This runbook never uses sudo."
  fi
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
for f in SKILL.md destinations.txt; do
  case "$f" in
    SKILL.md) want=b5fd24bca17fd1f845e13b273c5b610affdbbc15f5ba92098b7ae6e2a57cf3e9 ;;
    destinations.txt) want=73b2c72f4237391412b14a6b59535aa97503eb93c7c296b86c076e85cb30394f ;;
  esac
  have=$(sha256sum "$f" 2>/dev/null | cut -d' ' -f1)
  if [ -z "$have" ]; then s="MISSING (copy it into ~/i4departure, then run this block again)"
  elif [ "$have" = "$want" ]; then s="matches this runbook"
  else s="differs from this runbook (edited, or another version)"; fi
  echo "$f: $s"
done
stat -c '%a %n' . SKILL.md destinations.txt specs report testme output
)
```

If Step 1-b reports no journal access or no `journalctl`, you can still continue, but Step 3 needs other logs on its `Sources:` line or it stops.


In Step 1-d, expect mode `700` on the five folders and `600` on the two files, and "matches this runbook" for both files. If a copied file has another mode, run `chmod 600 ~/i4departure/SKILL.md ~/i4departure/destinations.txt`.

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
Do not open any log data.

Step 2-c. Security check. Complete it before any user data is accessed.

Rules:
- Use read-only shell commands. Do not use Python or other scripting languages, run any script, or use the network.
- In ~/i4departure/specs, read only file names and metadata. Do not open, search or hash those files.
- Never print token, key or password values. For environment variables and settings, show names only, except host names of service endpoints.

Check each item. Mark it PASS, FAIL or CANNOT VERIFY, and show the command used.
1. Host: host name, current user, and whether this session runs on this host or is remote or cloud-hosted. State whether it can be controlled remotely.
2. Storage: confirm ~/i4departure and its specs, report, testme and output folders are on local disks, not network or cloud-synced folders. Show where every symlink leads.
3. Access: owner and permissions of ~/i4departure, its folders, SKILL.md, destinations.txt and the data files. FAIL anything other users can read or write.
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
Local journal: if the data folder has no journal*.json file, export the last 14 days to journal-<today's date, YYYY-MM-DD>.json using journalctl -o json --no-pager --since "14 days ago".

Rules:
- Create the data folder if needed. Set ~/i4departure and the data folder to mode 700, and data files to 600.
- Copy sources; do not move, edit or delete the originals.
- Never overwrite a data file. If a name is taken by a different file, add the date and a number to the new name. Only manifest.csv is rewritten on each run.
- Do not use sudo or new credentials. List any source you cannot read as unavailable.
- Before exporting the journal, run journalctl --disk-usage. If it reports more than 2 GB, stop and tell me the figure before exporting.
- If there is no journal to read and no other source is listed, stop and tell me: there is no data to hunt.
- Use shell tools only. Do not use Python or other scripting languages, or create script files.
- In Step 3-a, do not print, search or read file contents into this chat. Report only file names, sizes, hashes and record counts.
- Write manifest.csv in the data folder with one row for every data file directly in it: file, source path or command, size in bytes, SHA-256, collected time (UTC). Use "unknown" for the source or time of files that were already there. Do not list manifest.csv itself.

At the end of Step 3-a, show the manifest rows, any unavailable sources, and which kinds of log are missing for seeing uploads (attachments, prompts or outbound bytes), judged from the file types and names only.
If Step 3-a stopped for any reason, do not start Step 3-b.

Step 3-b. Follow ~/i4departure/SKILL.md.
Destinations: ~/i4departure/destinations.txt
Data: every file listed in ~/i4departure/specs/manifest.csv. Check each SHA-256 first. If a file is missing or a hash differs, stop and tell me.
Time zone: this machine's local time zone, read from /etc/timezone or, if that file is missing, from the offset shown by date +%z.
Identity sources: /etc/passwd, /etc/group, /etc/hosts
Output folder: ~/i4departure/report (create it with mode 700 if it is missing)
Report file name: report.md. Replace the files of any earlier run in that folder.
Use only the shell tools the instructions list. Do not use Python or create script files.
Do not save intermediate results. Delete the work folder before the run ends.
State the report date, the data time range and the manifest hashes in the report.
```

Step 3-a reuses an existing journal, which may be old. For a fresh one, replace the `Local journal:` line with: `Local journal: export the last 14 days to journal-<today's date, YYYY-MM-DD>.json using journalctl -o json --no-pager --since "14 days ago".` Step 3-b reads every file listed in the manifest, so to leave older journals out, move them out of the data folder before running this step. The volume baseline needs at least 14 days of history.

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

### Step 4. Test (optional)

This checks that a real attachment to ChatGPT appears in the report. It sends only a harmless 21-byte test file. A host journal is unlikely to record an upload, so the test captures a browser network log (HAR) as the evidence. A DLP, CASB or TLS inspection proxy export that records the upload also works; use its path in place of `testme.har` in Step 4-b.

**Step 4-a. Create the test file (terminal), then attach it to ChatGPT (browser)**

In a terminal, create the file:

```
(umask 077; mkdir -p ~/i4departure/testme; chmod 700 ~/i4departure ~/i4departure/testme; echo "this is a i4ops test" > ~/i4departure/testme/testme.txt; cat ~/i4departure/testme/testme.txt; wc -c ~/i4departure/testme/testme.txt; sha256sum ~/i4departure/testme/testme.txt)
```

Do this yourself in Chrome or Brave. Menu names vary by version.

1. Open `chatgpt.com` and start a new chat.
2. Open developer tools (F12), select the Network tab and turn on "Preserve log". Reload the page.
3. Attach `~/i4departure/testme/testme.txt`, type `i4ops test` and send.
4. After the reply appears, export the network log as HAR with content. Do not choose an option that includes sensitive data such as cookies or sign-in headers.
5. Save it as `~/i4departure/testme/testme.har`. The folder must exist: the command above creates it. If the browser runs on another machine, copy the file into that folder on this one.

**Step 4-b. Check the report (Claude Code)**

```
Follow ~/i4departure/SKILL.md.
I confirm this is a company-approved AI workspace for this data.
Destinations: ~/i4departure/destinations.txt
Data: ~/i4departure/testme/testme.har, ~/i4departure/testme/testme.txt
Time zone: this machine's local time zone, read from /etc/timezone or, if that file is missing, from the offset shown by date +%z.
Output folder: ~/i4departure/testme (create it with mode 700 if it is missing)
Report file name: report.md. Replace the report of any earlier run in that folder.
testme.txt is supplied for matching. Its presence in this list is not evidence that it was sent.
Use only the shell tools the instructions list. Do not use Python or create script files.
Do not save intermediate results. Delete the work folder before the run ends.
When done, show report.md here. Then state PASS only if testme.har shows an upload and the event table has an Attachment row with file name testme.txt and destination ChatGPT. Otherwise state FAIL and why. Do not change the data or the report to make it pass.
```

Expected row:

| Event type | File name  | File type | File size                                      | Destination |
| ---------- | ---------- | --------- | ---------------------------------------------- | ----------- |
| Attachment | testme.txt | text      | 21 bytes, or "not visible" if the HAR lacks it | ChatGPT     |

The HAR may contain session details. Delete `testme.har` when the test is done.

### Known limits

- Step 1 was tested on one Linux system in a scratch home folder: both files downloaded from GitHub and matched their hashes, permissions were right, and a second run changed nothing. A hash mismatch, a missing `curl` and a failed download were not tested. A clean install of Claude Code on another system has not been tested.
- The no-journal-access message in Step 1 was tested with a stand-in `journalctl` that fails, not with a real permission denial. The readable-journal and missing-`journalctl` cases were tested for real.
- No report has been produced with shell tools only under the current rules. The Step 2 security check has not been run as written. Detection of a known upload has not been verified; Step 4 tests it.
- `destinations.txt` was last checked on 2026-11-26. The hunt warns when that date is more than 92 days old, so review the watchlist after 2027-02-26.
- Step 3 replaces the contents of `report/`. Copy it elsewhere first if you want to keep that report.
