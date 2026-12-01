# ☢️ Fallout Shelter Vault Editor

**Your Vault. Your Rules.**

Developed by **MrPlague Studios**, Vault Editor is a free, unofficial Android utility that lets you customize your Fallout Shelter saves directly from your phone. Build up your resources, customize your dwellers, manage equipment and experiment with rewards without starting a new vault.

[**⬇ Download Vault Editor**](https://github.com/MrPlagueXx/VaultEditor/releases) · [Report a bug](https://github.com/MrPlagueXx/VaultEditor/issues/new/choose) · [Privacy information](PRIVACY.md)

| Platform | Version | Price | Root |
|---|---|---|---|
| Android 7.0+ | 3.1.0 | Free | Not required on compatible devices |

## What can you do with Vault Editor?

| Feature | What you can customize |
|---|---|
| 💰 Resources | Caps, Nuka-Cola Quantum, food, water, power, Stimpaks and RadAway. Set custom amounts or maximize supported resources. |
| 👥 Dwellers | Names, levels, SPECIAL attributes, supported health and happiness values. |
| 🎒 Inventory | Add supported weapons and outfits using item IDs, duplicate or remove items and edit existing pet inventory records. |
| 🎁 Rewards (experimental) | Lunchboxes, pet carriers, Mr. Handy boxes and starter packs. Choose custom amounts or presets of 10, 50, 100 and 999. |
| 🏠 Vault overview | View vault information and room details. |
| 🔍 Automatic save finder | Locate existing vault saves with Shizuku on compatible Android devices. |
| 💾 Save management | Import and export saves manually, write directly to the game on compatible devices and create automatic backups. |

Reward generation is experimental and may not work with every game version. Always test small changes first.

## Get started

1. [Download the latest APK](https://github.com/MrPlagueXx/VaultEditor/releases).
2. Install it on your Android device, allowing installation from your chosen source if prompted.
3. Force stop Fallout Shelter and back up your vault.
4. Import your save manually or use the automatic vault finder with Shizuku.
5. Customize your vault, save your changes and reopen Fallout Shelter.

## Choose your editing method

**Automatic:** Use Shizuku to find and edit vault files directly on compatible devices.

**Manual:** Import a copied .sav file, make changes and export it for replacement using a compatible file-access method.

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

## Before editing

Keep an independent backup of your original vault. Never edit while the game is running. Excessive values may cause unexpected behavior, and cloud synchronization may overwrite changes. Compatibility varies by device and game version.

## Support & feedback

Found a bug or have an idea for a new feature? [Open an issue](https://github.com/MrPlagueXx/VaultEditor/issues/new/choose). Include your device model, Android version, game version and editor version. Do not share private saves or credentials.

[Privacy information](PRIVACY.md)

## About MrPlague Studios

Developed by **MrPlague Studios** · [GitHub profile](https://github.com/MrPlagueXx)

This independent, unofficial utility is not affiliated with or endorsed by Bethesda. Fallout Shelter and related trademarks belong to their respective owners. Third-party components remain subject to their respective licenses.

Copyright © 2026 MrPlague Studios, for original code and artwork, subject to third-party rights.
