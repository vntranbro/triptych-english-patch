# triptych-english-patch



========================================================================
  Triptych (ALcot) - English Fan Translation Patch (v1.0)
  Edited & Packaged by @vntranbro
========================================================================

ABOUT THIS PATCH (PLEASE READ!)
-------------------------------
- This is an AI-assisted machine translation (MTL) fan patch. I am not
  fluent in Japanese, so I cannot directly verify every nuance against
  the original script and there may still be occasional errors.
- That said, a lot of work went into heavily editing, reviewing character
  names/pronouns/lore, and formatting all 347/347 scenes so the story is
  faithful, smooth, and fun to read!
- Legal binary delta patch (xdelta3): contains NO copyrighted game files.
  You must own a legal copy of Triptych (Japanese version) to apply it.
- Backups of your original files are saved automatically in
  "_backup_original/" before patching.

IMPORTANT: JAPANESE LOCALE REQUIRED (PREVENTS TEXT CUTOFFS!)
------------------------------------------------------------
Triptych relies on Japanese (CP932 / Shift-JIS) font spacing metrics.
Without Japanese locale active, Windows/Wine may fall back to a wider
font that causes text cutoffs at the edges of the dialogue box:
- Windows: Use Locale Emulator ("Run in Japanese") OR set Windows
  Control Panel -> Region -> Administrative -> Change system locale ->
  Japanese (Japan).
- Linux / Steam Deck: Launch with "LC_ALL=ja_JP.UTF-8 LANG=ja_JP.UTF-8"
  (handled automatically by "./launch_triptych_en.sh"). If ja_JP.UTF-8
  is not enabled on your distro, run: sudo locale-gen ja_JP.UTF-8

HOW TO INSTALL (WINDOWS)
------------------------
1. Extract ALL files from this ZIP into your Triptych game folder
   (the folder containing "triptych.exe" and "script.arc").
2. Download "xdelta3.exe" (if not already present) and place it in the
   same game folder.
3. Double-click "apply_patch_windows.bat".
4. Launch "triptych.exe" using Locale Emulator (Run in Japanese) or with
   Japanese system locale enabled.

HOW TO INSTALL (LINUX / STEAM DECK)
-----------------------------------
1. Extract ALL files from this ZIP into your Triptych game folder
   (the folder containing "triptych.exe" and "script.arc").
2. Make sure "xdelta3" is installed (e.g., sudo apt install xdelta3).
3. Open a terminal in the game folder and run:
      bash ./apply_patch_linux.sh
4. Run "./launch_triptych_en.sh" (which automatically sets
   LC_ALL=ja_JP.UTF-8 LANG=ja_JP.UTF-8 for proper font sizing).

FOUND A TYPO, WEIRD LINE, OR TEXT CUTOFF?
-----------------------------------------
Please send a screenshot via DM on Twitter/X to:
   @vntranbro

Your screenshots help make future updates even cleaner. Thank you for playing!
========================================================================
