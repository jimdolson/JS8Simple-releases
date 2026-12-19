# JS8Simple

The simplest HF texting: a Windows tablet or PC, a QRP-Labs QDX or QMX
(or a Yaesu FT-891), and JS8Call. JS8Simple does the talking to people;
JS8Call does the radio work, started minimized by JS8Simple.

## Screenshots

JS8Simple 0.466 on a 1280 x 800 screen, in demo mode (`--demo`), with made-up stations and contacts. Tap a picture to see it full size.

<table>
<tr><td align="center"><a href="screenshots/01-contacts.png"><img src="screenshots/01-contacts.png" width="280" alt="CONTACTS"></a><br><b>CONTACTS</b></td><td align="center"><a href="screenshots/02-messages.png"><img src="screenshots/02-messages.png" width="280" alt="MESSAGES"></a><br><b>MESSAGES</b></td><td align="center"><a href="screenshots/03-converse.png"><img src="screenshots/03-converse.png" width="280" alt="CONVERSE"></a><br><b>CONVERSE</b></td></tr>
<tr><td align="center"><a href="screenshots/04-group-converse.png"><img src="screenshots/04-group-converse.png" width="280" alt="GROUP CONVERSE"></a><br><b>GROUP CONVERSE</b></td><td align="center"><a href="screenshots/05-mailbox.png"><img src="screenshots/05-mailbox.png" width="280" alt="MAILBOX"></a><br><b>MAILBOX</b></td><td align="center"><a href="screenshots/06-map.png"><img src="screenshots/06-map.png" width="280" alt="MAP"></a><br><b>MAP</b></td></tr>
<tr><td align="center"><a href="screenshots/07-sit-reps.png"><img src="screenshots/07-sit-reps.png" width="280" alt="SIT-REPS"></a><br><b>SIT-REPS</b></td><td align="center"><a href="screenshots/08-wx-and-solar.png"><img src="screenshots/08-wx-and-solar.png" width="280" alt="WX &amp; SOLAR"></a><br><b>WX &amp; SOLAR</b></td><td align="center"><a href="screenshots/09-sig-int.png"><img src="screenshots/09-sig-int.png" width="280" alt="SIG-INT"></a><br><b>SIG-INT</b></td></tr>
<tr><td align="center"><a href="screenshots/10-frequencies.png"><img src="screenshots/10-frequencies.png" width="280" alt="FREQUENCY"></a><br><b>FREQUENCY</b></td><td align="center"><a href="screenshots/11-setup-radio.png"><img src="screenshots/11-setup-radio.png" width="280" alt="SETUP &gt; RADIO"></a><br><b>SETUP &gt; RADIO</b></td><td align="center"><a href="screenshots/12-about.png"><img src="screenshots/12-about.png" width="280" alt="ABOUT"></a><br><b>ABOUT</b></td></tr>
</table>

## Download

Get the latest `JS8Simple-<version>-Windows.zip` from
[Releases](../../releases).

## Install

1. Install JS8Call 3.0.3 if you don't have it.
2. Download `JS8Simple-<version>-Windows.zip` from [Releases](../../releases).
3. Right-click the zip and choose **Extract All...**
4. In the box that asks where to extract, type `C:\` and click
   **Extract**. This makes the folder `C:\JS8Simple`, with
   `JS8Simple.exe` and a folder called `_internal` inside it. Keep them
   together - `JS8Simple.exe` will not run without `_internal`.
5. Double-click `C:\JS8Simple\JS8Simple.exe`. The first time, Windows may
   show a blue "Windows protected your PC" box because the program isn't
   code-signed: click **More info**, then **Run anyway**.
6. Optional: right-click `JS8Simple.exe` and choose **Send to > Desktop
   (create shortcut)**.
7. On SETUP pick your radio and its COM port, type your callsign and
   grid, and tap SET UP JS8CALL FOR MY RADIO.

To update to a new version, close JS8Simple and extract the new zip to
`C:\` the same way, choosing to replace the files. Your settings are
kept.

To try it with no radio, run `JS8Simple.exe --demo` from a Command
Prompt in that folder: a pretend JS8Call with a few stations on the air.
Nothing is transmitted.

Windows 10 and 11. Settings are kept in `%APPDATA%\JS8Simple` and
`%LOCALAPPDATA%\JS8Simple`, not in the program folder.

73, K8DDV
