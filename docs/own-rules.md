# Rules of your own

Rules are written in the [Sigma](https://github.com/SigmaHQ/sigma) format, one or several per file, separated by `---`.
Choose their folder under *Detections > Sigma rules of your own*, or put them in a folder named `rules` beside the program. A
rule with the `id` of one of SigmaHQ's takes its place.

A newer copy of SigmaHQ's rules, as a zip or a folder whose name starts with `sigma`, goes into the same folder `rules`. Of
the whole repository only `rules/windows` and `rules/macos` are used.

Besides the usual Sigma log sources, these rules use categories that span every artefact,
so one rule covers event logs, the registry, prefetch, shell histories and so on:

| `category:` | sees | fields |
|---|---|---|
| `command` | anything with a command line | `Command`, `Program`, `Parent`, `Account`, `Source` |
| `program` | anything that names a program that ran or is set to run | `Program`, `Command`, `Source` |
| `autostart` | persistence | `Command`, `Program`, `Object`, `Source` |
| `object` | files, keys, shares, URLs | `Object`, `Source`, `Program` |
| `any` | every event | all of the above plus `Summary`, `Remote`, `Target`, `Os` |

Your own rules can use these categories too. Raw event-log fields (`TargetUserName`, `LogonType`...) can be used in all of them.
`next:` is an addition of Urma: what to check after the rule fires.

Some fields are worked out by the program:

| Field | Meaning |
|---|---|
| `RemoteTool`, `RemoteKind` | product of the program by its name, and `control`, `tunnel` or `management` |
| `Changes` | what changed on an account (4738, 4742, 5136), in words: `no Kerberos pre-authentication; logon script = ...` |
| `RightsGiven`, `RightsTaken`, `NewOwner` | the difference between two access lists of a directory object (5136) |
| `FirewallState`, `Open` | `on` / `off`; `everything` for a rule that lets all in |
| `Viewer` | `yes` when the process opened a dozen or more others with the same rights, as process viewers and security products do (Sysmon 10) |
| `Proof` | `present` when an artefact shows that a program was on the disk, not that it ran |
