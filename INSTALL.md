# Install Fala on a Mac

[← Fala](README.md) · [Po polsku](INSTALACJA.md) · [User guide](GUIDE.md)

## 1. Check your Mac

Open the **Apple menu  → About This Mac** in the top left of your screen. Check two things.

- **Chip** should be an Apple M-series chip, such as M1, M2, M3 or later.
- **macOS** should be **version 26 or later**.

Fala 1.2.0 is a native Apple silicon app for Mac. This build cannot run on an Intel Mac, Windows or iPhone. The interface is available in English and Polish. You can install Sonora separately if you use Sony WH-1000XM6 headphones.

## 2. Get the right download

1. [Download Fala 1.2.0 for Mac](https://github.com/donrafau/Fala/releases/download/v1.2.0/Fala-1.2.0-arm64.dmg) (5.2 MiB). If asked where to save it, choose **Downloads**.
2. On the [release page](https://github.com/donrafau/Fala/releases/tag/v1.2.0), expand **Assets** and choose **Fala-1.2.0-arm64.dmg**. The **Source code** archives contain the documentation and screenshots. **SHA256SUMS.txt** is the checksum for the disk image.
3. Click the smiling **Finder** icon in the Dock. Choose **Downloads** in the sidebar, or press **Option–Command–L** in Finder.

### Check the file before opening it

Make sure your download came from **donrafau/Fala**. Press **Command–Space**, type **Terminal**, then press Return. If you saved the file in Downloads under its original name, copy the following line, paste it into Terminal and press Return. The command only reads the file.

```sh
shasum -a 256 "$HOME/Downloads/Fala-1.2.0-arm64.dmg"
```

Compare the first 64 characters of the result with the [published checksum](https://github.com/donrafau/Fala/releases/download/v1.2.0/SHA256SUMS.txt).

```text
cf8cd9d6aa8075cbacc959f0fea86ef9839accceb0a54b209ab8c35c227ee144
```

If the filename or location differs, type `shasum -a 256` followed by a space, drag the DMG from Finder into Terminal, then press Return. **Stop if the checksums differ.** A match confirms that the download corresponds to the published file. You still need to decide whether you trust the publisher.

## 3. Copy the application

1. Double-click **Fala-1.2.0-arm64.dmg**. If no window appears, select **Fala** under **Locations** in the Finder sidebar.
2. Drag the **Fala** icon onto the shortcut marked **Aplikacje** (Applications). Wait for the copy to finish. If upgrading, quit the running copy from the menu bar first. Choose Replace only if you intend to update.
3. In Finder, click the eject button ⏏ next to **Fala**. You can keep the downloaded DMG as a backup.
4. In Finder press **Shift–Command–A** to open **Applications**, then double-click **Fala**. If macOS asks about opening an app downloaded from the internet, check the name and origin.

## 4. If macOS cannot verify the developer

Fala 1.2.0 is signed locally with an ad hoc signature. It has no Developer ID signature or Apple notarization. If Fala opened successfully, skip to step 5.

> **Stop** if macOS reports malware, damage or a risk of harm to your Mac. Also stop if you are unsure where the file came from.

If the warning concerns an unverified developer, you trust the source and the checksum matches, you can approve this specific copy of Fala following [Apple’s instructions](https://support.apple.com/en-us/102445).

1. Dismiss the message after trying to open Fala from **Applications**.
2. Go to **Apple menu  → System Settings → Privacy & Security**.
3. Scroll down to Security. Find the message that specifically names **Fala** and click **Open Anyway**.
4. If asked, use Touch ID or your password, then confirm **Open** in the next dialog.
5. [Apple says](https://support.apple.com/guide/mac-help/mh40616/mac) the button is available for about an hour after an attempt to open the app. If it is missing, try opening Fala again from Applications. If your Mac is managed, ask your administrator.

Leave your Mac’s security protections enabled. You can approve the app in System Settings without running any Terminal commands.

## 5. Choose your language and devices

Look for the **waveform icon** near the clock. Fala lives in the menu bar without a permanent Dock icon. Opening Fala again from Applications brings up its panel.

1. Click the waveform, then the gear → **General** (Ogólne). Under **Język / Language**, choose **English** or **Polski**. The interface switches immediately. Upgrading from a Polish-only release keeps Polish until you change it. [View this setting](media/general-en-light.png)
2. Turn on **Open at login** if you want Fala to start with your Mac. On a fresh install, the global shortcut, spoken announcements and login launch are off.
3. Return to the waveform. Under **Output**, click your headphones or speakers. A checkmark ✓ shows the current choice.
4. Under **Input**, click your microphone. You can use Bluetooth headphones with the built-in MacBook microphone.

## 6. Grant access for the features you use

Basic device selection works without enabling metering or microphone monitoring. Open **General → Metering & Privacy**. Use **Permissions…** next to a feature to find the corresponding setting. macOS controls the language of its permission dialogs.

| Feature | Access macOS may request |
| --- | --- |
| Input meter and MacBook microphone monitoring | Microphone |
| Output meter and app audio reduction in Click to Chat | System audio. This control can appear under Screen & System Audio Recording. |
| Direct Sony Ambient Sound control | Bluetooth for the app controlling the headphones. With both apps running together, this is Sonora. |

If macOS asks you to reopen the app, quit from the menu bar and open it again from Applications. [More about privacy](SECURITY.md)

**Next** · [Set your priorities and try Click to Chat](GUIDE.md) · [View the panel](media/README.md) · [Report a problem](https://github.com/donrafau/Fala/issues/new/choose)
