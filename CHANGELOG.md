# Changes

## 0.14.0

**A new aim.** Urma no longer claims to read any evidence there is. It is made for the collections of **KAPE** (Windows), **UAC** (Linux and
macOS) and **Kangal** (macOS), and is tested on real ones. Everything else is still read as well as it can be, and Urma says which
of the two yours is.

**Which collection it is**

* The start page has the commands to collect with, to copy. *Evidence*, the report and `urma-cli` say with which tool and version a
  collection was made, whether it came to its end, whether every file it lists is here, and what was left out: files with the same
  content (KAPE), the browsers (UAC with the profile `ir_triage`).
* The manual has a chapter on [which collection to use](https://github.com/cosmin-stan/urma-timeline/blob/main/docs/manual.md#which-collection-to-use), and one on
  [how Urma knows what a file is](https://github.com/cosmin-stan/urma-timeline/blob/main/docs/manual.md#how-it-knows-what-a-file-is).

**Columns**

* **Summary** is the new name of *What happened*. `summary:` looks in it.
* **Source file** is new: the file each row was read from, with its place in the collection and on the computer. It stands beside the
  other columns from the beginning; `file:` looks in it. *Description* with the raw event on one line is under *Columns*.
* A path too long for its place is cut at the beginning, also in the menus and the filters: the name of the file stays in sight.

**KAPE**

* **The VHDX that KAPE writes was opened and gave no rows at all.** It is read now, also inside a zip.
* Files KAPE had to rename because their path was too long have their path and account again. Event logs whose names KAPE writes
  another way (`%4`) are recognised.
* **Shortcuts and jump lists** have a new reader. Large jump lists were taken for empty before.
* **New:** Office documents (who wrote and who saved them, when, whether they bring macros or load something from an address), the traces
  .NET leaves of each program, and what `certutil` and Windows fetched (`CryptnetUrlCache`), with address and time.
* Volumes and drive letters name the device behind them. The last computers of the Remote Desktop client are all there.
* One large collection was held against log2timeline: no file, no registry key and no record in use of an event log that it found is missing
  here. Of older records in unused space each of the two finds some that the other does not.

**UAC**

* **Running programs** come from all lists of UAC together (`ps`, `/proc`, `lsof`): each program once, with parent, command and what
  is odd about it, such as a deleted file.
* **A virtual machine that was paused** makes `ps` name a start that is days too late. `/proc` proves it, so Urma sets such a row to the
  moment the program was seen first, and keeps the time of `ps` beside it.
* **New: connections** from sixteen lists, each once and with its program, also those in the network of a container.
* **New:** timers that fired, open sessions, networks, containers of Docker and Podman and their logs, programs in the kernel (eBPF),
  packages of `rpm` and `dnf`, jobs of `at` and `anacron`, sockets, watched paths, additions and generators of systemd, kernel modules,
  PAM, udev, commands that `apt` runs, trash, servers `wget` spoke to.
* **Debian 13 and others have their logins in a new database** (`wtmp.db`, `lastlog2.db`). It is read. Where the login records are
  missing, the list `last` printed takes their place.
* A command that goes on in the next line is shown whole. Settings below `/etc` are no longer taken for logs, nor are answers of UAC.

**Browsers**

* **New:** saved sign-ins (never the passwords), what was typed into the address bar, bookmarks, tabs open and closed, icons, what sites
  were allowed in Firefox and when somebody last used them, servers that answered with their addresses, and what sites stored.
* Downloads have every address from the one that was clicked to the one that sent the file, how much arrived, and whether it was
  stopped or found dangerous.

**What was not read**

* *Empty* is only said of an empty file. A file that was understood and has nothing for a timeline is *No times in it*, with the reason.
* Each answer of UAC and each file of a browser or of macOS without a reader is named for what it is.

These rows are made when the evidence is read, so read it anew into a new case. The rows of a case of 0.13.0 stay as they are.

## 0.13.0

Evidence of macOS, after collections of one Mac with two collectors, and public samples of its unified log.

**Kangal**

* **Collections of [Kangal](https://github.com/DataDog/kangal)**, the collector of Datadog for macOS, are read as what they are: the
  `.tar` as it comes, the unpacked folder, or one `.json.gz` of it. Every module has sentences of its own: sites visited, downloads,
  permissions, startup items, logins, commands, running programs with what started them, connections, installations, devices,
  keychain, extensions. A module this program does not know yet gets rows too. The values of cookies are not kept.
  Before, they were read as tables of any tool: sites without their address, most records several times, file events and logins not
  at all.
* *Evidence* says of each module what Kangal says about it: found nothing, could not read all of it, was kept out by macOS, was broken
  off. The log about its own work makes no rows.

**The unified log of macOS**

* **Wherever it lies**: in a collection of UAC, in the text Kangal makes of it, also when that has gigabytes, and as a `.logarchive`
  in an archive. The last was unpacked and then not read, without a word.
* **Sentences for what matters**: sign-ins and refused passwords, screen locked and unlocked, passwords changed, rights and
  permissions asked for, what Gatekeeper and XProtect checked, refused or stopped, programs started by launchd with their PID,
  volumes, USB devices, restarts. The wordings of older versions are known, from macOS 10.13 on.
* What macOS writes about its daily work is in the background. *Evidence* says how many entries have no row, and which programs
  wrote most of them.

**File events of macOS (FSEvents)**

* Each row says what happened: created, removed, renamed, modified, permissions or owner changed, volume mounted. Some of the signs
  for that were read wrongly before: a folder in which something was written stood there as *created*.
* What stands out stays in view, such as startup items, downloads, programs, disk images, scripts and volumes. The rest is in the
  background.

**More from UAC**

* **Running programs** (`ps` with the start of each) are read, from Linux and macOS, with their account and what started them. The
  process tree works with them.
* **New:** the log of launchd, logins as `last` of macOS prints them, crash reports (`.ips`), and lists of hashes. A hash stands in
  the rows about its file, for *Find*, *Traces of a file* and indicators of your own.
* One Mac is one computer, whatever name a log gives it. Accounts have their names instead of numbers, on Linux too.
* Permissions (TCC) say *limited* or *no decision* where that is the answer, for what they are, and who decided. Logins (`utmpx`)
  also tell when the computer was shut down.
* Startup items that come with macOS, and the helpers of browsers, are in the background. The false alarm about one of them
  (`kdumpd`) is gone.

**Nothing gets lost in silence**

* **Archives and raw disk images in pieces** (`x.tar.001`, `x.tar.002` ...) are read as one. Before, only the first piece was.
* An archive that is damaged or cut off says so, with the file in which it ends. Files that could not be unpacked are named.
* *Evidence* names what was on the computer but not collected, when a list of its files is there to compare.
* A kind of artefact whose files are all empty says *read, no rows*, no longer 100 %.

**Smaller things**

* Process tree: a program and what it started in the same second are linked also where a list has only whole seconds. Connections
  in lists count for their program.
* In tables, a column such as `created_raw` beside `created` makes no second row.

These rows are made when the evidence is read, so read it anew into a new case.

## 0.12.1

* **The AI can set marks itself** when you ask for it, without a click for each. They carry `AI:` before the note, and never take the
  place of a mark you made. `suggest_marks` is still there for proposals; `--no-suggestions` switches off both.
* An open window shows marks that somebody else, or an AI, wrote into the case, without opening it again.

## 0.12.0

Four more things an AI can do with a case over MCP. It still never changes the case.

* **Suggest marks.** The AI proposes a verdict and a reason for a row, and you accept or reject each under **AI** at the top of the
  window. Suggestions lie in a file beside the case until then. What you reject, the AI is told. `--no-suggestions` switches it off.
* **Run the detections** for one conversation, when a case was not scanned, or by an older version.
* **Look for a list of indicators** at once: hashes, addresses, networks, domains, URLs, file names and paths.
* **Follow an account** across all computers, and **a logon session** from its beginning to its end.
* `urma-cli mcp --setup` says more clearly where its text goes when the settings of Claude Desktop are not empty, and sets up Claude
  Code for all folders.

## 0.11.0

* **Ask a case with an AI.** `urma-cli mcp` lets Claude or any other AI program that speaks MCP put questions to a saved case: search,
  count, what happened around a row, process tree, all traces of a file, detections, what was not read. It only reads, reaches only
  the case or the folder you name, and is off until you set it up. `urma-cli mcp --setup` prints the settings. What the AI asks for
  goes to the AI: read the [manual](https://github.com/cosmin-stan/urma-timeline/blob/main/docs/manual.md#ask-the-case-with-an-ai) before you connect a model in the cloud.
* Rows have a number, which the AI names for what it says. `row:1234` in the filter goes to it, `row:1200-1240` shows a stretch, and
  the panel says it for every row.

## 0.10.3

* **Tables with a very long first row** are recognised: a script or a command in it can have hundreds of thousands of characters.
  So are tables and logs with a few characters of the value zero in them. Before, *Evidence* said "No reader".
* **Letters with accents** are found however they are stored. In many names from a Mac an `ü` is a `u` and two dots. The filter,
  *Find*, *All traces of*, the lists of the columns and your indicators know both now. The evidence stays as it is.
* **One case open in two windows**, or with a colleague: saving keeps the marks of both. Where both changed the same row, the notes
  are put together, and the message says so. If the other window has added evidence, nothing is written over: Urma asks for
  another name. New for that: **Ctrl+Shift+S** saves under another name.
* **Two new detections** for data that was gathered to be taken away. *Documents copied together and packed* reads it from the file
  table: copies in one folder, then an archive made of it, also when the folder was deleted afterwards. *Archive with folders that
  were opened elsewhere before* reads it from the ShellBags, when a registry is all there is. Both are leads: people pack files for
  good reasons, too. What was unpacked, restored from a backup or written there does not count.

Tables that were not recognised have to be read once more. For the detections, scan the case again.

## 0.10.2

ShellBags, after a case in which they told most of the story.

* Folders and files that were opened **inside a zip** have their names: `...\a.zip\a\Reports`. Before, such a row showed the zip
  once more. Sometimes it looked like a network share of another computer, which was wrong. The time the zip shows for such a
  folder is the field `TimeInZip`.
* `Pictures`, `Documents`, `Downloads`, `Music` and `Videos` stand with their real place, `C:\Users\ann\Pictures`, also when they were
  moved. It is taken from the registry of the same user. Without that, only the name stands there.
* The folder of a user is named with its path, no longer `Desktop\Shared Documents Folder (Users Files)`. *Home* and *Gallery* of
  the Explorer in Windows 11 have their names.
* The field *Key* had `BagMRU` once too often.

These rows are made when the evidence is read, so read it anew into a new case. Added to an older case, the changed rows would
be there twice.

## 0.10.1

The first public version.
