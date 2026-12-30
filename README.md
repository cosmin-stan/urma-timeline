<p align="center"><img src="docs/images/urma.svg" width="84" alt=""></p>
<h1 align="center">Urma Timeline</h1>
<p align="center"><b>One super timeline from everything the evidence holds.</b><br>
For incident responders, on Windows, Linux and macOS evidence. Fast, offline, one file to start.</p>

> [!NOTE]
> **Work in progress.** Urma is still being developed, and there may be bugs. Check what matters with a second tool, and please
> report what does not work under [Issues](https://github.com/cosmin-stan/urma-timeline/issues). Never post real evidence there.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/timeline-dark.png">
  <img src="docs/images/timeline-light.png" alt="Urma Timeline with an imported KAPE package. The filter PaperFox leaves 24 of 828 rows: the download in Chrome, the file in the file table, prefetch, PowerShell, a Defender exclusion, a scheduled task, a service, the copied SAM hive and the deleted shadow copies. The detections stand on the left.">
</picture>

*An imported KAPE package. One word in the filter, and browser, file table, change journal, prefetch, event logs and task tell
one story: a fake PDF editor, from its download to the deleted shadow copies.*

*Urmă* is Romanian for a trace, a footprint. **[Download 0.12.1 for Windows](../../releases/latest)**,
free to use, also at work. [Manual](docs/manual.md), [changes](CHANGELOG.md), [terms](TERMS.md).

## What it solves

You have a KAPE package, three logs somebody sent by mail, and an export from the EDR. The question is always the
same: what happened, in which order? Usually that means one tool for each artefact, a CSV from each, and an evening in a
spreadsheet.

| The problem | What Urma does |
|---|---|
| Every artefact needs its own tool | Drop the whole package on the window. File table, event logs, registry, prefetch, SRUM, browsers, Linux and macOS logs come out in one table |
| Building a super timeline can take an hour | Seconds to minutes, on all cores ([measured](#how-fast)) |
| A CSV or a log no tool knows | Any table or text with times in it is read, without configuration |
| You do not notice what a parser skipped | **Every file gets a result and a reason**: read, damaged, encrypted, no reader, no times |
| Local times, UTC and changed time zones side by side | One clock. Each computer's own zone, also the one it had last year |
| A timeline says *when*, not *why* | From any row to the raw event, the process tree, what started a program, and where a file came from |
| Rules that flood you with alerts | The timeline comes first. Detection rules run when you ask for them, and their results can be thrown away |
| More evidence turns up on day three | *Add evidence* puts it into the same case. Marks and notes stay on their rows, nothing comes in twice |
| Millions of rows, and little time | [Connect an AI](#ask-the-case-with-an-ai-mcp) over MCP: it searches the case, names the row for what it says, and marks rows when you ask |

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.svg">
  <img src="docs/images/overview-light.svg" alt="Triage packages, disk images, EDR exports, logs, tables and timelines of other tools go into Urma. It recognises every file, reads all at once, puts every time into UTC, makes names agree and removes repeats. The result is one super timeline. What was not read is listed with the reason. Evidence found later goes into the same case.">
</picture>

## A look inside

The pictures show invented data; the animation reads public test files.

**Who started what.** Any row of a process leads to its tree: ancestors above, children below, detections in colour. It is
offered only where the evidence recorded the links.

![Process tree of a fake meeting app: launchd, MeetNow, and below it osascript, dscl, security, zsh with ditto and curl, and bash with launchctl, xattr and sudo](docs/images/process-tree.png)

**A script, although nobody collected it.** Very small files are stored inside the `$MFT` itself. Urma shows their content and
searches it. It also names the task that starts the file, and the archive and address it came from.

<table><tr>
<td width="67%"><img src="docs/images/script-in-mft.png" alt="A row of the file table. The panel shows the content of go.bat, which downloads and runs something, and the whole $MFT record"></td>
<td><img src="docs/images/origin.png" alt="All eight times of go.bat, the scheduled task that starts it, and that it came out of inner.zip, probably out of pack.zip, from an address on the internet"></td>
</tr></table>

**What was read, and what was not.** By artefact and file by file, with what one would expect of such a computer and is
missing from the collection.

![The page Evidence: each kind of artefact with the percentage read, files not readable, and the artefacts that are not in this evidence](docs/images/evidence.png)

**More evidence later.** Another log or another computer goes into the case on screen.

![The page Add evidence: two sources to read, and a choice of the computer for evidence that names none](docs/images/add-evidence.png)

**While it reads**, each kind of artefact has its own percentage, and the footprints walk as far as the reading is.

<img src="docs/images/reading.gif" width="620" alt="Footprints walk across the page while file tables, event logs and other artefacts are read">

## Quick start

1. Take `Urma-Timeline-0.12.1.zip` from the [releases](../../releases), unzip it and start `urma-timeline.exe`.
   Nothing to install, Windows 10 / Server 2016 or later. It is not code-signed, so SmartScreen warns at the first start. An antivirus may object as well: the
   program contains rules that quote the commands of attacks. The SHA-256 of the zip stands beside the download.
2. Drop a folder, a zip or a disk image on the window, then **Build the timeline**.
3. Filter: `powershell -update user:ana` (with, without, by whom), `id:4624 LogonType:10`, `re:mimi(katz|lib)`. A right-click on a cell does the rest.
4. Mark rows (**1** suspicious, **2** malicious, **3** benign), write notes, **Save**. *Export* makes a report of them.

To try it without evidence, press *Open the demo case*. To try it with realistic evidence, take the three files in
[Demo-sample](https://github.com/cosmin-stan/urma-timeline/tree/main/Demo-sample): one invented break-in over a Mac, a web server and a
Windows PC, 190,000 rows, with a guide and the answers.

Without a window:

```
urma-cli evidence.zip --everything --case case.urma --l2t timeline.csv
urma-cli case.urma more-logs --everything --case case-2.urma
```

## Ask the case with an AI (MCP)

Urma has an [MCP](https://modelcontextprotocol.io) server. An AI program that speaks MCP, such as Claude Desktop, Claude Code or one
with a model on your own computer, can then investigate a saved case with you. It is optional, and off until you set it up.

> [!IMPORTANT]
> The server itself opens no connection, but **what the AI asks for goes to the AI**. With a model in the cloud, rows of your case
> leave the computer, with the names, paths and passwords that stand in them. Check first whether that is allowed for your evidence.
> With a model on your own computer nothing leaves it.

### Set it up, once

1. Make a folder for your cases, such as `D:\cases`, and save them there from Urma Timeline.
2. In PowerShell, in the folder of Urma:

   ```powershell
   .\urma-cli.exe mcp --setup D:\cases
   ```

   It prints the settings with your paths already in them, for Claude Desktop, Claude Code and other programs.
3. **Claude Desktop:** *Settings*, *Developer*, *Edit Config* shows `claude_desktop_config.json`. Quit Claude completely, also beside the
   clock, and put this in. If the file has settings already, `"mcpServers"` goes in right after its very first `{`, with a comma behind
   its last bracket:

   ```json
   {
     "mcpServers": {
       "urma": {
         "command": "C:\\Tools\\Urma\\urma-cli.exe",
         "args": ["mcp", "D:\\cases"]
       }
     }
   }
   ```

   **Claude Code:** one command.

   ```powershell
   claude mcp add --scope user urma -- "C:\Tools\Urma\urma-cli.exe" mcp "D:\cases"
   ```

   **Any other program:** a local (stdio) server with the same command and arguments.
4. Start the AI program again. *Settings*, *Developer* has to show `urma` as running.

After an update of Urma in a new folder, change the path. A new case only has to be saved in the folder.

### Ask

```
Use urma, case pc1. Run the detections and investigate. What happened on this computer?
Name the row for everything you say.
```

Every row has a number: check what the AI says about #1234 with `row:1234` in the filter. To let it mark rows, say so: *mark the
important rows yourself*, or *suggest marks* to accept or reject each in the window.

### What the AI can do

| | Tools |
|---|---|
| **Get an overview** | `list_cases` `case_overview` `list_detections` `get_detection` `run_detections` `evidence_read` |
| **Search** | `search_rows` `count_values` `find_indicators` |
| **Follow a lead** | `rows_around` `get_row` `process_tree` `trace_file` `follow_account` `follow_session` |
| **Mark** | `suggest_marks` for you to accept, `set_marks` when you ask for it |
| **Check its report** | `check_citations`: do the rows exist, and do they say that? |

* **The evidence stays as it is.** Only marks can be written. They carry `AI:` before the note, and never take the place of yours.
  `--no-suggestions` after `mcp` switches writing off, `--log FILE` keeps every question and answer.
* **It reaches only the folder you name.** No tool takes a path, runs a program or opens a file.
* **Every answer says whether it is complete**, and what was never read.
* **An AI can be wrong**, and evidence can hold text meant to mislead it. Its report is a lead: check the rows.

More in the [manual](docs/manual.md#ask-the-case-with-an-ai).

## What it reads

| Source | What of it |
|---|---|
| **Packages** | KAPE, Velociraptor, CyLR, UAC, any folder with the original paths; zip, 7z, tar, gz, bz2, xz |
| **Disk images** | E01, VMDK, VHD, VHDX, QCOW2, raw, with NTFS or ext2/3/4 |
| **Windows** | `$MFT` with all eight times, change journal, event logs with recovered records, registry, prefetch, Amcache, ShimCache, SRUM, jump lists, shortcuts, tasks, WMI, PowerShell transcripts, Defender history, User Access Logging |
| **Linux, macOS** | syslog, audit, journal, logins, shell histories, cron, package managers; unified log, launch agents, quarantine, FSEvents, TCC, install history |
| **Browsers** | History, downloads, searches, cookies (never their values), extensions, cache |
| **EDR and SIEM** | Exports of CrowdStrike Falcon and Elastic, as JSON, NDJSON or CSV |
| **Other tools** | Timelines of Plaso, `mactime`, Timesketch |
| **Anything else** | Every CSV, TSV, JSON or text log that has times |

The [manual](docs/manual.md) lists it in full, with the [limits](docs/manual.md#limits).

## How fast

From evidence to a finished CSV, on the same computer with 4 cores. Both programs read the unpacked folder, file table and
SRUM included:

| Collection | Urma 0.10.1 | Plaso 20261027 (`win7_slow`) |
|---|---|---|
| Small KAPE set, 74 MB | **2 s**, 209,000 rows | 59 s, 296,000 rows |
| Larger set, 1.5 GB | **about 40 s**, 2.6 million rows | about 20 minutes |

Measured on 27 December 2026, Plaso on the larger set on 25 December. The two do not count rows alike: Urma puts equal
times of one file on one row. Plaso reads some formats that Urma does not, and needs less memory (1.1 GB against 1.9 GB for the
larger set).

## How far to trust it

* **Evidence is only read**, and nothing leaves the computer by itself. There is no telemetry and no update check. Only if you
  connect an AI, what it asks for goes to it.
* **Every row says where it is from**: file, record or line number, and the raw event.
* **Detections are leads, not conclusions.** On public recordings of attacks that nobody looked at while writing the rules,
  65 % of the files get a finding of Medium or more. The [manual](docs/manual.md#detection) has the whole measurement.
* **It does not read everything.** No APFS or BitLocker volumes, no memory images, no carving, no ETL traces. What it does not
  read it names in *Evidence*.
* Rules: 250 of its own, 39 correlations, and 2,259 of [SigmaHQ](https://github.com/SigmaHQ/sigma).

## Terms

Free for everyone, also at work and in paid investigations. Not to be sold, nor passed on in a changed form. No warranty.
The short [terms](TERMS.md) say it exactly. The source code is not public.

## Third-party

The rules of SigmaHQ belong to their authors (Detection Rule License 1.1). The names of remote access tools are from
[LOLRMM](https://lolrmm.io) (Apache License 2.0), selected and changed. Libraries, fonts and icons keep their own licences:
[THIRD-PARTY.txt](THIRD-PARTY.txt). Urma is not affiliated with any of the products named here.
