# FrameTender

FrameTender is a small Windows app for Counter-Strike 2 (CS2) optimization. It clears shader caches, checks your PC for things that can slow games down, and changes settings for CS2 with an undo for each one.

**[Download FrameTender.exe](https://github.com/devfo/FrameTender/releases/latest)** · Version 0.6.0 · 64-bit Windows 10 (1903 or newer) or Windows 11

<br>

> [!NOTE]
> **This is an early test version.** Few people have used it so far, and the AMD parts have not been tested on a real AMD graphics card yet. If something goes wrong, please [report it](https://github.com/devfo/FrameTender/issues/new).

> [!WARNING]
> **Use at your own risk.** FrameTender deletes shader files and changes settings on your PC. You alone decide to use it, and you carry the risk.

![The start page of FrameTender with a "Clean" button for NVIDIA, AMD, DirectX and CS2 shaders, and "Clean all"](images/clean.png)

![The "Performance" page of FrameTender with settings for the monitor, NVIDIA, CS2 and Windows, and "Undo all"](images/performance.png)

## What it does

Games save prepared graphics data, called shaders, on your PC. Clearing them can help if a game stutters or shows graphics errors, for example after a driver update. When you click "Clean", you see first what will be deleted.

It does not promise more FPS. How much you notice depends on your PC and your games.

## Free and Pro

**Free**

- **Clean shaders:** NVIDIA, AMD, DirectX and CS2, one by one or together with "Clean all".
- **PC check:** shows RAM, drivers, power plan, Resizable BAR, the drive with CS2, startup apps and more. If something is worth a look, it explains what you can do. It only shows things and changes nothing.
- **Performance:** change each setting with one click.
  - the highest refresh rate of your monitor
  - NVIDIA settings, only for CS2
  - CS2 video settings, with the old and new values shown first
  - Windows Game Mode, mouse acceleration and background recording
- **Undo:** for every change under "Performance", one by one or with "Undo all", even after closing the app.
- **Updates:** FrameTender shows a hint when there is a new version, and you can turn this off. "Update now" downloads it, checks that it is complete and really comes from the maker of FrameTender, and restarts. Nothing is installed without your click.
- **Paused while CS2 runs:** while CS2 is running, FrameTender cleans and changes nothing on your PC. "PC check" and the lists still work.

**Pro**

- **Measure:** records CS2 while you play and shows your average FPS, the slowest 1% and every stutter. It also checks whether a driver on your PC may be behind the stutters, and compares two recordings, for example before and after a driver update.

  ![The "Measure" page of FrameTender with a list of recordings, "Compare" and "Start measuring"](images/measure.png)

- **Automatic cleaning:** after a graphics driver update, every time you sign in to Windows, or after 1, 3 or 6 months. It is off until you turn it on.
- **Hints and reminders:** after a graphics driver update and when your next clean is due, also as Windows notifications.
- **Set all:** change all "Performance" settings in one go. You choose which ones.

Pro is not available yet. The app shows "Free tier" at the top right.

## Before you clean

- Games can stutter at first while they rebuild their shaders.
- Cleaning NVIDIA, AMD or DirectX also clears the shaders of your other games.
- After a CS2 shader clean, Steam has to download these files again, which can be more than 1 GB. Only do this when you have time for the download.
- Deleted shaders cannot be brought back with "Undo". Your games and Steam create or download them again.

## Before you measure

- FrameTender starts CS2 in practice mode with the option `-insecure`, only for that one start. VAC, Valve's anti-cheat, is then off, and you can't join servers that use it. Before you play online, close CS2 and start it from Steam as always.
- Windows asks for administrator rights before each recording.
- It doesn't work while FACEIT Anti-Cheat is running. Nobody can promise how an anti-cheat reacts, so FrameTender only records in practice mode.
- Recording can cost some FPS while it runs. If FrameTender names a driver, that is a sign, not proof.

## Install and remove

1. Download `FrameTender.exe` from the [newest release](https://github.com/devfo/FrameTender/releases/latest).
2. Put it into its own folder, not directly into Downloads.
3. Open it. There is no installation.

**Updating:** if you have version 0.4.5 or older, download the newest version by hand once more and replace your old `FrameTender.exe`. Later versions can be installed with "Update now" in the app. The file `FrameTender.sig` in a release is only for that check, you don't need to download it.

If a new version causes problems, you can download an older one under [all versions](https://github.com/devfo/FrameTender/releases).

To remove it, use "Delete FrameTender" in Settings. It also deletes your recordings, and it can undo your performance settings first.

## Windows or your browser may warn you

FrameTender is not signed, which would need a paid certificate. That is why Windows or your browser may say that the app is unknown or not commonly downloaded.

- Only download it from this page, and compare the checksum below.
- If Windows shows "Windows protected your PC", you can choose "More info" and then "Run anyway", if you trust the file.
- If Smart App Control in Windows 11 blocks the app, there is no exception for a single app. Please don't turn off your protection just for FrameTender.

### Virus scan and checksum

Every version is checked with VirusTotal, which scans a file with many virus scanners at once. A single scanner can raise a false alarm, so look at the whole result.

| Version | VirusTotal | SHA-256 checksum of `FrameTender.exe` |
| --- | --- | --- |
| 0.6.0 | [Scan result](https://www.virustotal.com/gui/file/110617baa6aa350eac2e155e6a1ba089f0c348437c962eceeb42042816880194) | `110617baa6aa350eac2e155e6a1ba089f0c348437c962eceeb42042816880194` |
| 0.5.1 | [Scan result](https://www.virustotal.com/gui/file/9d549460318e4078c063db8d0443e5f3dc9acbaf4605b1f09b7a4a1ced565c29) | `9d549460318e4078c063db8d0443e5f3dc9acbaf4605b1f09b7a4a1ced565c29` |
| 0.5.0 | [Scan result](https://www.virustotal.com/gui/file/514565f8697e28a6f3279bf46dd292e282718df2af9bad1b2fd5499f984a2a9c) | `514565f8697e28a6f3279bf46dd292e282718df2af9bad1b2fd5499f984a2a9c` |
| 0.4.5 | [Scan result](https://www.virustotal.com/gui/file/ae65c304a53c35d39146f88abf014564bde8bc3fc7f3f44179bf3b48565f5205) | `ae65c304a53c35d39146f88abf014564bde8bc3fc7f3f44179bf3b48565f5205` |
| 0.4.4 | [Scan result](https://www.virustotal.com/gui/file/bdce41679dc0631b8b6379f995642f3259608090d289c0be07f2314d654411c7) | `bdce41679dc0631b8b6379f995642f3259608090d289c0be07f2314d654411c7` |

To check your file, open PowerShell in its folder and run this command. The result must match the checksum in the table; capital and small letters don't matter.

```powershell
Get-FileHash .\FrameTender.exe
```

## Privacy

FrameTender has no account, no ads and no tracking. It goes online by itself only to ask GitHub for the newest version, and downloads it only when you click "Update now". Other pages, Windows settings and Steam open only when they are needed for something you clicked or turned on.

Recordings from "Measure" stay on your PC. FrameTender doesn't upload them.

## Feedback

[Report a bug or suggest a feature](https://github.com/devfo/FrameTender/issues). The buttons in the app's Settings open a form that is already filled in with the app version, your Windows version and the last result, never with your name or folders. Nothing is sent until you submit it, and then everyone can read it.

---

FrameTender is not made or endorsed by Valve, NVIDIA, AMD or Microsoft.

© 2026 devfo
