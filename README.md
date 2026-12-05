# JS8Simple

The simplest HF texting: a Windows tablet or PC, a QRP-Labs QDX or QMX
(or a Yaesu FT-891), and JS8Call. JS8Simple does the talking to people;
JS8Call does the radio work, started minimized by JS8Simple.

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
