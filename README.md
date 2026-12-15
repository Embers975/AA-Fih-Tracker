# Arcane Angler Tracker

Track the grind, share the data, question your luck — when yh? 🎣

## Supported Browsers

Tested on Chrome and Brave. Should work on Edge, Opera or Vivaldi also.

Mobile support through Firefox Android with Tampermonkey.

This release was checked on Brave desktop browser and FireFox mobile.

## Installation

### Desktop installation

1. Download [Arcane_Angler_Tracker_Desktop.zip](https://github.com/Embers975/AA-Fih-Tracker/releases/latest/download/Arcane_Angler_Tracker_Desktop.zip).
2. Extract the ZIP file.
3. Open your browser's Extensions page.
4. Enable Developer mode.
5. Click **Load unpacked**.
6. Select the extracted extension folder.
7. Refresh Arcane Angler.

### Mobile installation — Firefox Android

1. Install Firefox and Tampermonkey.
2. Download [Arcane_Angler_Tracker_Mobile.txt](https://github.com/Embers975/AA-Fih-Tracker/releases/latest/download/Arcane_Angler_Tracker_Mobile.txt).
3. Open the Tampermonkey Dashboard.
4. Go to **Utilities**.
5. Under **Import from file**, click **Browse**.
6. Select the downloaded TXT file.
7. Click **Install** or **Reinstall**.
8. Return to Arcane Angler and refresh.

You can also open the [direct userscript installer](https://github.com/Embers975/AA-Fih-Tracker/releases/latest/download/Arcane_Angler_Tracker.user.js) with Tampermonkey installed.

### Manual updates

For the extension, replace the files in the same unpacked folder, reload the extension, and refresh the game. For Tampermonkey, reinstall or replace the code in your existing script. Automatic userscript updates are disabled. Before refreshing the game, disable any other copies of the tracker.

Keep the same browser profile and game hostname to retain your sessions. This release adds IndexedDB indexes and keeps the existing session and cast records. If you may need to return to v3.3.6, make a copy of your browser profile with the browser closed before upgrading.

## What It Tracks

### Session Tracker
Each session gives you a live overview of your fishing run, including:

- Session time and progress
- Manual, auto and total casts
- XP and levels gained
- Gold earned from casts and treasure chests
- Relics found
- Treasure chest rate
- Collectibles found
- Fish by rarity
- Gear by rarity
- Casts by weather
- Current biome and weather
- User ID and username

### Excel Data
Excel exports store the detailed data behind every cast, so you can analyse or merge sessions later.

Each cast can include:

- Local time and UTC time
- Manual or auto cast
- Biome and weather
- Fish name, rarity and count
- Bait used
- Equipped rod and rod level
- Total STR / INT / LUCK / STAM
- XP, gold and relics gained
- Treasure chest and collectible results
- Gear drops
- Guild XP and Treasure Totem levels
- Knowledge Scroll, Ancient Tome and Guild Booster status
- Session number and Session UID
- User ID and username

Merge multiple exports to combine sessions and de-duplicate overlapping records.

The tracker also shows bait costs and net gold, Companion rewards, and a Mastery Inventory with FishBot copy formats. Excel files can contain player identifiers and fishing activity. Review them before sharing.
