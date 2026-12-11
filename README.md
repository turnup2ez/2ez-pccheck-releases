# 2EZ PC Check

**Download:** [2EZ-PCCheck.zip (latest)](https://github.com/turnup2ez/2ez-pccheck-releases/releases/latest/download/2EZ-PCCheck.zip). Each release lists its SHA-256 in `SHA256SUMS.txt`.

This repository holds the releases only.

2EZ PC Check is a read-only check of a player's Windows PC for online tournament PC checks. You send a player a
one-time link. They download the check, click **Yes**, and type `AGREE`. The report uploads to your PC, your
receiver verifies it, and the check deletes itself from their PC. It never decides that someone cheated: it shows
what it found and the evidence under every line.

No one remotes in to a player's PC. The most you get is the player's Discord screenshare (whole screen).

## What you need
- **Your PC (the checker):** Windows 10 or 11, 64-bit. Nothing to install for the tool itself.
- **A free [Tailscale](https://tailscale.com) account** with **Funnel** turned on. Funnel gives your PC a public
  HTTPS address, so players can reach your receiver without opening ports on your router.
- **Players:** Windows 10 or 11, 64-bit, signed in to an **administrator** account (one that gets a **Yes** button
  on the admin prompt, not a password box), and Discord screenshare.

## Set up once
1. Unzip this folder to `C:\2EZ`. Keep the file name `2EZ-PCCheck.exe`.
2. Install Tailscale, sign in, then in a terminal run:
   ```
   tailscale funnel --bg 8787
   tailscale funnel status
   ```
   The status shows your address, `https://<your-pc>.<your-tailnet>.ts.net`, proxying to `http://127.0.0.1:8787`.
3. Open `start-event-receiver.cmd` in Notepad and put that address on the `PUBLIC_URL` line.

## Check day
1. Run `tailscale funnel status` and make sure the Funnel is on.
2. Double-click `start-event-receiver.cmd` and leave the window open all event. Or open the checker window
   (2EZ Desk) instead:
   ```
   C:\2EZ\2EZ-PCCheck.exe desk --save-dir C:\2EZ-Inbox --public-url https://<your-pc>.<your-tailnet>.ts.net
   ```
3. Type a player's name and press Enter (or use **Make link** in the Desk). Their link is copied. Send it to that
   player only. Each link takes one report.
4. Optional match window: `match 18:00-19:00` (your PC's time) before you make a round's links.
5. When the report arrives, the window prints **VERIFIED** and a **challenge code**. The player reads the code on
   their screen; it must match.

### What the player does (their link page shows these steps)
1. Shares their **whole screen** on Discord.
2. Clicks **Download the check**. If the browser warns, they keep the file.
3. Opens `2EZ-PCCheck-<code>.exe`. If Windows says it protected the PC: **More info → Run anyway**.
4. Clicks **Yes** on the admin prompt, reads the list of what it checks, and types `AGREE`.
5. Reads the challenge code out loud, then waits. The check deletes itself when the report is sent.

If the check asks the player to paste a link, they paste the address of the page they downloaded it from.

## Reviewing a report
Reports are saved in `C:\2EZ-Inbox`, one folder per check. Review on **your** PC:
```
C:\2EZ\2EZ-PCCheck.exe verify --open --report C:\2EZ-Inbox\<folder>\report.json
```
It checks the report and its signed receipt, then renders the report from the checked data. Never trust a
`report.html` that came from the player's PC. "Suspicious" is a normal result for a streamer's PC: read every
**Medium** finding and ask the player about it.

## When something goes wrong
- **The report did not arrive / the link expired:** make a new link for the same name.
- **NOT VERIFIED:** don't trust that report. New link, run again.
- **The scan was not run as admin:** it could not read everything. New link, from an administrator account.
- **Antivirus removed the file:** don't ask the player to turn antivirus off.

## Notes
- The exe is not code-signed yet, so browsers and Windows SmartScreen warn about it.
- Check the download: the release page lists the SHA-256 of `2EZ-PCCheck.zip` (`SHA256SUMS.txt`).
- `2EZ-PCCheck.exe --help` lists every option.
