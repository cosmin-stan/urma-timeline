# Urma demo: the break-in at Harbor & Pine

**Everything here is invented:** the furniture shop, the people, the computers and the attack. All addresses and domains are reserved
for examples and belong to nobody. The files hold records only, no malware.

| Evidence | Computer | What is in it | Rows |
|---|---|---|---|
| `MAC-LHOFFMANN-uac.tar.gz` | MacBook of Lena, developer | UAC collection: browser, downloads, app use, Terminal, startup items, file times | about 27,000 |
| `WEB01-uac.tar.gz` | Web server of the shop, Ubuntu | UAC collection: nginx logs, logins, syslog, audit log, shell history, file times | about 89,000 |
| `FIN-WS07-KAPE.zip` | PC of Marco, finance, Windows 11 | KAPE collection: file table, change journal, event logs, registry, prefetch, browser | about 77,000 |

Nine days of ordinary work, 1 to 9 December 2026, with the usual noise: scanners on the web server, password guessing over SSH,
a backup account that signs in every evening. The attack takes 17 hours. All times are UTC.

## The demo, about 10 minutes

1. **Drop all three files on the window at once**, do not unpack them. *Build the timeline*. It takes a few seconds.
   > Three systems, three collection formats, one timeline: about 190,000 rows.
2. **Evidence** at the top: what was read and what is missing. The page names what was not collected, such as SRUM.
   > You see what you do not have, before you draw conclusions.
3. **Detections**, *Scan*. It finds 33. Open *Password guessed*, then *Only these rows*.
   > The rules run when you want them, and each says why it matters and when it is harmless.
4. **The big moment.** Clear the filter, switch *Background* on, and type:

   ```
   203.0.113.50|198.51.100.23|meetnow
   ```

   > 34 rows out of 190,000: the whole attack over a Mac, a Linux server and a Windows PC, in order.
5. **How did they get from the server to the PC?** Type `10.20.1.15 host:fin`: failed logons from the web server, then `svc_backup`
   signs in, over Remote Desktop.
6. **Who started what?** Type `user:svc_backup has:tree`, click the row of `robocopy` and press **T**.
7. **What was taken?** Type `about:fin.7z`. Then *Detections*, *Documents copied together and packed*: the folder was deleted, the
   file table still knows it.
8. **A script nobody collected.** Type `Content:rclone`: the content of `run.bat`, out of the `$MFT`.
9. Mark three rows (**1**, **2**), write a note, then *Export*, *Report of the marked rows*.

**With AI**, if it is connected: save the case in your cases folder and ask

```
Use urma, case demo. What happened at this company? Which computer was first, how did they move on,
and what was taken? Name the row for everything you say.
```

## The answers

| Time | Computer | What happened |
|---|---|---|
| 8 Dec 09:40 | Mac | Lena opens a fake meeting page, `meetnow-video.example`, and downloads MeetNow.dmg |
| 09:43 to 09:44 | Mac | The page tells her to paste a "fix for the microphone" into Terminal. She does: `curl ... fix.sh \| zsh` |
| 09:44 to 09:46 | Mac | A hidden agent starts at every login. SSH key, keychain and browser logins are put into `/private/tmp/.mn` |
| 21:17 | Web server | Login as `deploy` with Lena's key, from 203.0.113.50 instead of the office |
| 21:22 to 21:40 | Web server | Root, web shell `thumb.php` with a forged date, hidden program `kworkerd` every 15 minutes |
| 21:52 to 21:53 | Web server | Searches for passwords, finds `svc_backup` in a backup script |
| 22:09 to 22:14 | Web server | Copies customers and orders out of the database and sends them away |
| 9 Dec 01:12 to 01:16 | Finance PC | Tries accounts, then signs in as `svc_backup` over Remote Desktop, through the web server |
| 01:20 to 01:27 | Finance PC | Defender off, service `WinNetMon`, scheduled task, password database copied, new administrator `helpdesk2` |
| 01:36 to 01:52 | Finance PC | Copies the finance folder to `C:\ProgramData\upd\fin`, packs it, uploads it with rclone |
| 02:04 to 02:07 | Finance PC | Deletes the copies, shadow copies and a log, signs out |

**Good questions to be ready for**

* *Is that proof that the data left?* The upload program ran, and an archive of 418 MB was there. How much was sent, these files do not
  say. A firewall log would.
* *How do we know it was not Marco?* His account signs in at the keyboard in the morning. At night it is `svc_backup`, from the web server.
* *What would have stopped it?* No pasted commands on Macs, SSH only from the office, no password in a script, a backup account without
  Remote Desktop.
