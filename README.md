![Plate Resolved Mod](banner.png)

# Plate Resolved Mod

Real licence plates for The Crew 2. Every car and bike gets its own state plate, and traffic and opponents get them too. With the My Plates app you make your own plates for the cars and bikes you own.

**[Download it under Releases](https://github.com/DeathSocietyTEAM/Plate-Resolved-Mod/releases)**: pick the mod zip there, not GitHub's own "Source code" files.

## What you can put on your car
- Plates from all 50 US states
- 82 classic US plates, from 1949 to 1991
- Japanese plates, including ones that light up at night
- Brand logo plates, the original The Crew 2 plate, or no plate at all
- Your own text, up to 8 characters on US plates
- Plate frames with your own text or sponsors, and tinted covers

Add-on cars work too. My Plates finds them by itself.

## What you need
- Windows 10 or 11, and about 5 GB of free space
- The Crew 2 on PC (Steam or Ubisoft Connect), up to date
- [PitCrew](https://github.com/Telonof/PitCrew/releases) 1.7.2 or newer

## How to install
**Don't import the download itself in PitCrew.** Make the mod first:

1. Unpack the whole zip into a normal folder, for example Documents. Not into the game folder.
2. Start **MyPlates.exe**.
3. Check the folder of The Crew 2 and press **Make the mod**. It is built from your own game files, so this takes a few minutes, longer on a slow PC.
4. Close the game and open PitCrew. Import **Plate Resolved Mod Release - import in PitCrew.zip**, which is now in that same folder.
5. Tick it, press **Save and Compile**, then close PitCrew.
6. Start the game in **offline mode**.

**Your own plates:** close the game and PitCrew, open MyPlates.exe again, pick a car, change its plate and press **Save my plates**.

## The Update button
My Plates tells you when there is something new:

- **Up to date:** you have the newest version.
- **Update to ...:** one press downloads the new version, puts it in place and opens My Plates again. Your plates and settings stay. If the new version doesn't start, your old one comes back.
- **Check for updates:** it couldn't look, or you turned the check off.

**What goes over the internet:** when My Plates opens, it asks this GitHub page once which version is the newest. It only downloads when you press the button, and only from here. It sends nothing about you, your cars or your PC. Like any web page you open, GitHub sees your internet address. You can turn the check off under **What's new** in the app.

My Plates only installs updates signed by DeathSocietyTEAM.

**You have 1.0.0 or 1.1.0?** Unpack the new zip over your old folder once and replace the files. After that, the button does it for you.

## Good to know
- **Offline mode only.** Turn off all your mods before you go online.
- **Do you own cars from a car mod?** Never start the game without that car mod, or those cars can lose parts or disappear from your save.
- **Back up your save first** (Documents\The Crew 2\Save).
- Some car mods change the same files as the opponents' plates. While one of those is on, opponents have the normal game plates. Your own plates and traffic still work.
- Updated a car mod? Open My Plates once before you play.
- **To turn the mod off,** untick it in PitCrew, then Save and Compile. Don't press Remove, because that deletes the files with your own plates in them.
- Please share this page, not the files the app makes. Those contain pictures from the game.

## Virus scanners
1 of 65 scanners on VirusTotal flagged version 1.0.0 (Bkav Pro): [see the result](https://www.virustotal.com/gui/file/d184fe045043803731827954160d1bccdb032bb41300c831e67d6afcd40c5025). It is probably a false alarm. Version 1.2.0 has not been scanned there yet. MyPlates.exe is a Python program packed with PyInstaller, it has no Windows code signature, and it can replace itself with a newer version. All of that can set off scanners. Windows may also warn you about an unknown app.

Nexus Mods is still checking the file. If you prefer, wait for that. The full source code is in the release, with build steps.

## Made with AI
Most of the code was written with AI (Claude). The idea, design choices and in-game testing are by DeathSocietyTEAM.

## Credits
The Crew 2 and everything in it belongs to Ubisoft. This is a fan mod, not made or supported by Ubisoft. The download contains no pictures or models from the game, the mod is made from your own game. Car brand names and logos belong to their owners.

PitCrew by Telonof is needed to install this mod. It is not included. Thanks to PitCrew also for its list of game file names.

The app uses these free, open-source parts: Python (with OpenSSL and Expat), Tcl/Tk, NumPy, SciPy, Pillow, etcpak, Brotli, archspec, psutil, PyInstaller and the Noto Sans CJK font. Their licence texts are in the "licences" folder of the download.

## Licence
Free to download and use, for personal use only. Please don't re-upload this mod, sell it, or share the files the app makes. Want to use parts of it in your own mod? Ask first. Screenshots and videos are welcome. The open-source parts keep their own licences. Use it at your own risk.
