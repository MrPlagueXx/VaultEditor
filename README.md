# ☢️ Fallout Shelter Vault Editor

### Developed by MrPlague Studios

**Your Vault. Your Rules.**

[⬇️ Download Vault Editor — GitHub Releases](https://github.com/MrPlagueXx/VaultEditor/releases) • [Report a bug](https://github.com/MrPlagueXx/VaultEditor/issues)

Fallout Shelter Vault Editor is a free, unofficial Android save editing application designed to give Overseers more control over their vaults.

Modify your resources, dwellers, inventory, lunchboxes, pet carriers and much more directly from your Android device without needing a computer for everyday editing.

---

## 📱 Application Information

| Information | Details |
|---|---|
| Developer | MrPlague Studios |
| Version | 3.1.0 |
| Platform | Android |
| Minimum Android | Android 7.0 |
| Price | Completely Free |
| Root Required | No, on compatible devices |
| Shizuku Support | Yes |

## ✨ Features

### Resource Editor

- Edit caps.
- Edit Nuka-Cola Quantum.
- Modify food, water and power.
- Modify Stimpaks and RadAway.
- Quickly maximize supported resources.

### Rewards Editor (Experimental)

- Add lunchboxes.
- Add pet carriers.
- Add Mr. Handy boxes.
- Add starter packs.
- Enter custom reward amounts.
- Quickly add 10, 50, 100 or 999 rewards.

### Dweller Editor

- Edit dweller names.
- Modify SPECIAL statistics.
- Modify dweller levels.
- Edit supported health and happiness values.

### Inventory Editor

- Add supported weapons and outfits using game item IDs.
- Edit existing pet inventory records.
- Duplicate inventory items.
- Remove unwanted items.

### Additional Features

- Automatic vault detection using Shizuku.
- Direct game save editing on compatible devices.
- Manual save importing and exporting.
- Automatic save backups.
- Vault information and room overview.
- Custom fullscreen startup introduction.
- Fallout-inspired interface.

Some editing features are experimental and may behave differently depending on your game version.

---

## 📥 Download and Installation

1. Visit the Releases section of this GitHub repository.
2. Download the latest available APK.
3. Open the downloaded APK on your Android device.
4. Allow installation from your browser or file manager if prompted.
5. Install and launch Vault Editor.
6. Watch the startup introduction to enter the application.

Only download Vault Editor from the official MrPlagueXx GitHub repository.

**Official download page:**

https://github.com/MrPlagueXx/VaultEditor/releases

---

## 🔍 Automatic Vault Finder

Vault Editor supports automatic detection of Fallout Shelter save files through Shizuku.

Normally, newer Android versions prevent applications from accessing another application's protected Android/data directory.

Shizuku provides an elevated-access method that allows Vault Editor to locate and edit game saves on compatible Android devices without requiring root.

### Step 1: Install Shizuku

Download Shizuku from its official website:

https://shizuku.rikka.app/

### Step 2: Enable Developer Options

1. Open your phone's Settings.
2. Navigate to About Phone.
3. Locate Build Number.
4. Tap Build Number seven times.
5. Enter your device PIN if requested.
6. Return to Settings and locate Developer Options.

The location of these settings may vary depending on your phone manufacturer.

### Step 3: Enable Wireless Debugging

1. Open Developer Options.
2. Enable Wireless Debugging.
3. Make sure your phone is connected to Wi-Fi.
4. Open Shizuku.
5. Select the wireless debugging pairing option.

### Step 4: Pair Shizuku

1. Open Wireless Debugging in your phone settings.
2. Select Pair Device with Pairing Code.
3. Enter the displayed pairing code into Shizuku's pairing notification.
4. Return to Shizuku.
5. Press Start.
6. Confirm that Shizuku is running.

Wireless debugging setup is available on Android 11 and newer. Older Android versions may require a computer or root to start Shizuku.

### Step 5: Automatically Find Your Vault

1. Force stop Fallout Shelter through your phone's application settings.
2. Open Fallout Shelter Vault Editor.
3. Select Automatically Find Vaults (Shizuku).
4. Grant Shizuku permission when requested.
5. Select your desired vault file.
6. Make your desired modifications.
7. Select Save Directly to Fallout Shelter.
8. Reopen Fallout Shelter and load your vault.

Vault Editor searches for the standard Fallout Shelter save files:

- Vault1.sav
- Vault2.sav
- Vault3.sav

The standard Android save location is:

`Android/data/com.bethsoft.falloutshelter/files/`

**Important:** Shizuku may need to be restarted after rebooting your phone. Automatic vault access is not guaranteed on every Android device.

---

## 📂 Manual Save Editing

If Shizuku is unavailable or automatic detection does not work, you can use manual save editing.

1. Completely close Fallout Shelter.
2. Locate your Fallout Shelter save file using a supported file-access method.
3. Copy your save to an accessible folder, such as Downloads.
4. Open Vault Editor.
5. Select the manual save import option.
6. Choose your .sav file.
7. Make your desired modifications.
8. Export the modified save.
9. Back up your original game save.
10. Replace the original save using a supported file-access method.
11. Reopen Fallout Shelter.

Accessing the original game directory may still require Shizuku, a computer, root or another compatible file-access method.

---

## 🛠️ Troubleshooting

### Shizuku Is Not Connected

- Make sure Shizuku is installed.
- Confirm that its service is running.
- Check that Vault Editor has been granted permission.
- Restart Shizuku if your phone has recently rebooted.

### No Vaults Found

- Make sure Fallout Shelter is installed.
- Create a vault in Fallout Shelter before attempting to scan.
- Force stop Fallout Shelter.
- Verify Shizuku permissions.
- Try manual importing if automatic detection fails.

### Changes Are Not Appearing

- Make sure Fallout Shelter was force stopped before editing.
- Confirm that you selected the correct vault slot.
- Verify that the modified save was successfully written.
- Reopen the game.
- Restore your original backup if necessary.

### Lunchboxes or Pet Carriers Are Not Appearing

Reward generation is experimental. Compatibility may vary between game versions.

Try adding a small number of rewards first. If the issue continues, restore your backup and submit a bug report.

### APK Will Not Install

- Make sure your Android version is supported.
- Allow installation from your chosen download source.
- Check that you have enough storage space.
- An older installation signed with a different key may need to be removed first.

Back up any important application data before uninstalling.

---

## ⚠️ Important Warnings

- Always keep an independent backup of your original vault.
- Never edit a vault while Fallout Shelter is running.
- Excessive values may cause unexpected behavior. Cloud synchronization may overwrite changes.
- Compatibility varies by device and game version. Use at your own risk.

## Privacy

Vault Editor is designed for local save editing. Only grant Shizuku permissions you understand. Do not share personal saves or credentials publicly.

## Support

[Report bugs and suggestions](https://github.com/MrPlagueXx/VaultEditor/issues). Include your phone model, Android version, game version, editor version and error details.

## Developer and disclaimer

Developed by **MrPlague Studios**. [GitHub profile](https://github.com/MrPlagueXx).

This is an unofficial utility, not affiliated with or endorsed by Bethesda. Fallout Shelter and related trademarks belong to their respective owners. Third-party components remain subject to their respective licenses.

Copyright © 2026 MrPlague Studios, for original code and artwork, subject to third-party rights.
