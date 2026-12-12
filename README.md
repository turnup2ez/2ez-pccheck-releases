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
3. Double-click `start-desk.cmd` and paste that address when it asks. It is saved in `receiver-url.txt` beside
   the kit, so later starts are one click. To change it, delete `receiver-url.txt`.

## Check day
1. Run `tailscale funnel status` and make sure the Funnel is on.
2. Double-click `start-desk.cmd`. It opens 2EZ Desk, the checker's window. Leave its console open all event:
   closing it stops the receiver. The Desk says whether players can reach you.
3. **Round settings**: pick the round's date, start time and length (your PC's time) and click **Set round**
   before you make that round's links. The round shows at the top of the page.
4. **New check**: type the player's gamertag and click **Create link**. The link is copied. Send it to that player
   only (Discord DM). **Different match time for this player** sets a window for that link only. Each link takes
   one report. Its 30 minutes start when the player opens the page (a Discord preview does not count); a link
   nobody opens expires after 2 hours.
5. The player's row updates as they open the page, download, and run the check. When the report arrives it shows
   **Verified** and a **report code**. The player reads the code on their screen; it must match. Check the
   **PC** name too: the player can show it on the screenshare under Settings > System > About.

### What the player does (their link page shows these steps)
1. Shares their **whole screen** on Discord.
2. Clicks **Download the check**. If the browser warns, they keep the file.
3. Opens `2EZ-PCCheck-<code>.exe`. If Windows says it protected the PC: **More info → Run anyway**.
4. Clicks **Yes** on the admin prompt, reads what it checks and what it does not collect in the 2EZ window, and
   types `AGREE`.
5. Waits about 2 minutes. When the window says **Read your code**, reads the report code out loud, then closes
   the window. The check deletes itself.

If the check asks the player to paste a link, they paste the address of the page they downloaded it from.

## Reviewing a report
Click **Referee view** on the player's row, or the **Reports** tab. Reports are saved in `C:\2EZ-Inbox`, one
folder per check. From a console:
```
C:\2EZ\2EZ-PCCheck.exe verify --open --report C:\2EZ-Inbox\<folder>\report.json
```
It checks the report and its signed receipt, then renders the report from the checked data. Never trust a
`report.html` that came from the player's PC. "Suspicious" is a normal result for a streamer's PC: read every
**Medium** finding and ask the player about it.

## When something goes wrong
- **The report did not arrive / the link expired:** make a new link for the same name.
- **NOT VERIFIED:** don't trust that report. New link, run again.
- **Not admin** on the row: the scan could not read everything. New link, from an administrator account.
- **Retry rule:** give a player at most 3 links. If all fail, use another scanner or check the PC by hand.
- **Antivirus removed the file:** don't ask the player to turn antivirus off.

## Notes
- The exe is not code-signed yet, so browsers and Windows SmartScreen warn about it.
- Check the download: the release page lists the SHA-256 of `2EZ-PCCheck.zip` (`SHA256SUMS.txt`).
- `2EZ-PCCheck.exe --help` lists every option.
