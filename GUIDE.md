# Using Fala

[← Fala](README.md) · [Installation](INSTALL.md) · [Po polsku](PORADNIK.md) · [Gallery](media/README.md)

## Language

Open the waveform → gear → **General** (Ogólne) → **Język / Language**. Click **English** or **Polski**. The panel, menus, settings and status messages change immediately. Your choice is saved locally. You can change it at any time.

A fresh install picks the first supported language in your macOS list, with English as the fallback. An upgrade from a Polish-only release keeps Polish. Switching languages preserves the original device names, custom names, shortcuts, priorities and the Sonora connection. Spoken announcements remain in Polish. macOS controls the language of system permission dialogs.

[See the setting in English](media/general-en-light.png) · [Zobacz po polsku](media/general-light.png)

## Listen on headphones while using another microphone

Click the waveform near the clock. Under **Output**, select your headphones. Under **Input**, choose the built-in MacBook mic or a USB microphone. This can help your Bluetooth headphones stay in stereo. If your meeting app has its own audio settings, choose the system default or select the same devices there.

Fala lists audio devices made available by macOS. Pair and connect Bluetooth headphones in System Settings first. An XLR microphone may appear under the name of its USB audio interface. Look under **Virtual** for virtual mixers.

- Click the icon beside a slider to mute or unmute it. Available controls depend on the device. Input mute requires explicit support from the device or its driver.
- The small waveform on the other side of a slider opens a peak graph in dBFS. The output meter reads app audio before hardware volume adjustment. Closing the panel stops metering. Meters are unavailable during Click to Chat.
- Battery levels appear when macOS reports them. For two earbuds, Fala shows the lower level. Hover for more available details. Updates can take a little time.
- In **General**, set the appearance, launch at login and system sound effects. By default, sound effects follow a change made by Fala if they previously used the same output.

## Set priorities

Click the gear → **Priorities**. Select **Output** or **Input** at the top. Check the devices you want Fala to use automatically. Move them with the arrows. Number 1 comes first. You can still select an unchecked device manually. Virtual mixers start outside the automatic list.

| Mode | How the switching mode works |
| --- | --- |
| **On Disconnect** | Keeps your current choice while available. If you lose it, Fala picks the first available device on your list. This is the default. |
| **Priorities** | Returns to your preferred device on reconnect. Fala checks the list on launch, wake and changes to rules or connections. |
| **Last Connected** | Selects a newly available eligible device. If several appear together, list order breaks the tie. |
| **Manual** | Pauses automatic changes by Fala for this direction. You can choose a device yourself or use a rule in Sonora. |

**Try Sony → AirPods → MacBook speakers** with **Priorities** selected. Disconnect the Sony headphones and audio moves to the AirPods if connected. Disconnect those too and Fala selects the speakers. Reconnect the Sony headphones and they regain priority. Built-in speakers are usually always available, so put them last. Muting a device leaves it available. Selecting a muted output leaves it muted.

For input, try **USB microphone → MacBook microphone**. **Apply Now** makes a one-time selection of the first available device. Click the information button next to a device to rename it, assign a spoken prompt or forget a disconnected device.

## Spoken announcements

Go to **Announcements** and enable **Announce device changes**. Select **Output**, **Input** or both. Set the volume and click **Preview Output** to preview the current output. **Use Polish recordings** enables 28 short Polish recordings. A Polish macOS voice reads custom and unrecognized names. You can install more voices in macOS Accessibility settings.

## Click to Chat

1. Put on your headphones, select them as the stereo output and start at a low volume. Open **Click to Chat** from the panel or settings. Test it outside a call.
2. Choose a mode below. Click **Try for 8 Seconds**. You can do this before setting up the shortcut.
3. Enable **Global shortcut**. The suggested combination is **Control–Option–Space** (⌃⌥Space). You can choose another combination with Control, Option or Command, or a key from F1 to F20. If the shortcut is already taken, choose a different one.
4. With **Behavior** set to **Both**, a tap toggles the feature. Starting with it off, hold for at least 0.28 seconds and release to end listening. You can also select **Hold** or **Toggle** alone. The switch at the bottom of the panel works without a keyboard shortcut.

| Mode | What you hear |
| --- | --- |
| **Sony Ambient Sound** | On WH-1000XM6, the microphones in the headphones pick up your surroundings. Fala temporarily sets Ambient Sound to 20/20 with automatic level and Focus on Voice off. It restores the previous settings unless you changed the mode yourself. |
| **MacBook Mic** | Live monitoring of the built-in mic through your headphones. Start at low gain. Bluetooth can add a noticeable delay to your own voice. |
| **Lower Audio Only** | Quieter app audio without mic monitoring. Use your headphones’ own transparency controls if desired. |

All three modes reduce the amplitude of the app mix on the selected stereo output to **20%** (about −14 dB). The hardware slider stays in place. Perceived loudness depends on the material. This applies to audio macOS makes available on that output. Audio from a paired phone or another output may remain unchanged. Click to Chat does not unmute your microphone in a meeting app.

## Sonora

[Sonora 1.6.1](https://github.com/donrafau/Sonora/releases/tag/v1.6.1) is an optional companion for **Sony WH-1000XM6**. Fala also works on its own.

1. Keep one copy of each app in the system or user Applications folder. Open them in either order.
2. Click **Sonora** in Fala. Look for **Connected to Sonora** under **Click to Chat**. Put on your headphones, select them for output and try **Sony Ambient Sound → Try for 8 Seconds**.
3. Sonora owns the Bluetooth control connection. Fala handles the shortcut, the volume change and the trial timer. You can also stop listening from **Noise Control** in Sonora.
4. Fala manages automatic switching for input and output separately. To use a Sonora connection rule, select **Manual** for that direction in Fala. Sonora’s call profile takes priority. Fala pauses automation and listening during a detected call.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No icon in the menu bar | Open Fala again from Applications. Check whether a menu bar manager is hiding its icon. |
| Missing device or no sound | Check Sound in macOS System Settings, your player’s output and the mute state. Choose **Refresh Devices** in Fala’s menu. |
| No meter or change in volume | Check **General → Metering & Privacy** and [permissions](INSTALL.md). Select a supported stereo output for Click to Chat. |
| No connection to Sonora | Check app versions and locations. Keep only one running copy of each app. Choose **Connect**. While Sonora is open, Fala leaves the control channel to it. |
| Sony Ambient Sound will not start | Wear the WH-1000XM6, finish any call or playback on a second device and enable ANC or Ambient Sound. Check **Current Output**. Sony’s mobile app can occupy the control connection. |
| Interrupted Sony session | Wear the same pair and check the current mode. If Sonora controlled the session, choose Restore or Keep Current under Noise Control there. For a standalone Fala session, close Sonora and use **Click to Chat → Last Sony Session → Restore** or **Keep Current Mode**. The NC/AMB button is also available. |

[Report a problem](https://github.com/donrafau/Fala/issues/new/choose) in English or Polish. Remove personal names, device addresses and private details from descriptions and screenshots.
