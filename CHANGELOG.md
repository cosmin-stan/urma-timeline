# Changes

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
  goes to the AI: read the [manual](docs/manual.md#ask-the-case-with-an-ai) before you connect a model in the cloud.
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
