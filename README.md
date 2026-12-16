<p align="center">
  <img src="Captures/Studio_Kozak.png" width="500">
</p>
<h1 align="center">LINA</h1>
<p align="center">
  <em>A tube EQ inspired by a forgotten name.</em>
</p>
<p align="center">
  <img src="Captures/LINA_Overview.png" alt="LINA">
</p>
<p align="center">
  <strong><a href="https://github.com/studiokozak/LINA/releases/latest">Download Latest Release</a></strong>
</p>

---

## Overview

Legend has it that, many years ago, a Polish engineer designed an unusual tube equalizer and named it after herself.

Some swear they have heard it. Others insist she never existed.

This is **LINA**.

LINA is a fixed voicing tube equalizer built for tone, color and musicality. It is not a surgical tool, nor is it designed to disappear into the signal path. Its purpose is simple. Shape the sound, add character and make music a little more enjoyable.

---

## What's new in version 2.0

NISKIE has changed. We pulled LINA's plans out of the drawer and went back to work.

* **New sound.** Saturating NISKIE coil, rebuilt tube and output transformer, more accurate bands
* **New interface**, resizable, with VU meters
* **Presets** with A/B comparison and 14 factory presets
* **AUTO and TRIM** for gain staging in one click
* **Bypass without clicks** in DAWs that use LINA's own bypass (see [Bypass](#bypass))
* **Linux version** (VST3 and LV2)

Your songs made with version 1.0 open with all their settings.

---

## Features

* Four fixed EQ bands
* Tube saturation that reacts to the level you feed it
* Dynamic tube bias behaviour
* Power supply sag simulation
* Saturating low band coil and output transformer
* 4× oversampled tube processing
* Input/Output linked gain staging
* Input level matching in one click (AUTO and TRIM)
* Stereo VU metering with adjustable calibration and a peak lamp
* Preset manager with 14 factory presets
* Resizable window, from 60 % to 200 %
* VST3 (Windows, macOS and Linux)
* Audio Unit (macOS)
* LV2 (Linux)
* Intel & Apple Silicon support

---

## Installation

1. Download the archive for your system.

   | OS | Archive | Contains |
   |---|---|---|
   | macOS | `LINA-2.0.0-macOS.zip` | `LINA.vst3` and `LINA.component` (AU) |
   | Windows | `LINA-2.0.0-Windows.zip` | `LINA.vst3` |
   | Linux | `LINA-2.0.0-Linux.zip` | `LINA.vst3` and `LINA.lv2` |

2. Unzip the downloaded archive.
3. Copy the files into your system's plugin folder.

   | OS | Format | Folder |
   |---|---|---|
   | macOS | VST3 | `/Library/Audio/Plug-Ins/VST3/` |
   | macOS | AU | `/Library/Audio/Plug-Ins/Components/` |
   | Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
   | Linux | VST3 | `~/.vst3/` |
   | Linux | LV2 | `~/.lv2/` |

4. Restart your DAW and rescan plugins if needed (often automatic).

If you are updating from version 1.0, replace the old files with the new ones in the same folder, so that your DAW does not find two copies.

---

### macOS Security

LINA is built as a Universal Binary and supports both Intel and Apple Silicon Macs. It is not signed with an Apple developer certificate, so depending on your macOS security settings, you may need to authorize the plugin manually the first time it is loaded, in **System Settings → Privacy & Security → Allow Anyway**.

If macOS blocks the plugin or your DAW doesn't see it, it's likely stuck in quarantine (macOS flags anything downloaded from the internet this way). To clear it, open Terminal and run the line for the format you installed.

```bash
xattr -cr "/Library/Audio/Plug-Ins/VST3/LINA.vst3"
xattr -cr "/Library/Audio/Plug-Ins/Components/LINA.component"
```

Then restart your DAW.

---

## Controls

All knobs work the same way.
* **Drag up or down** to turn a knob, and **hold Shift** for fine adjustment
* Use the **mouse wheel** over a knob to change it step by step
* **Double-click** a knob, or click it while holding **Cmd** (Mac) or **Ctrl** (Windows, Linux), to put it back to its default position

ZASILANIE and POŁĄCZ are two old rotary switches. Click the switch, or its little lamp, to flip it.

---

### WEJŚCIE (Input)

Controls the signal level entering the tube stage, from −24 to +24 dB. Higher settings generally increase coloration, harmonic content and overall attitude.

---

### NISKIE (Low)

Adds weight, body and foundation, from −16 to +16 dB. Push it and the low end starts to thicken and round off on its own, a little like an old coil reaching its limits. The louder the bass, the more you hear it.

---

### NISKI ŚRODEK (Low Mid)

Shapes warmth, thickness and low mid character, from −12 to +12 dB.

---

### ŚRODEK (Mid)

Adds presence and forwardness, from −6 to +6 dB.
Not quite what you might expect from a mid control. It tilts everything above the low mids, darker one way, brighter the other.

---

### POWIETRZE (Air)

Adds brightness, openness and sparkle, from −12 to +12 dB.

---

### WYJŚCIE (Output)

Adjusts the final output level, from −24 to +24 dB, and can be used to compensate for gain changes introduced by the EQ and tube stage. Pushed hard, it also drives the output transformer and adds a little weight to the very low end.

---

### POŁĄCZ (Link)

Links the WEJŚCIE (Input) and WYJŚCIE (Output) controls. When enabled, increasing the input level automatically applies an opposite compensation to the output level, making it easier to explore the tube stage and compare different amounts of coloration without large changes in perceived loudness. Its lamp lights up when POŁĄCZ is on.

---

### VU Meters

Provide visual feedback on the output level while shaping tone and driving the tube stage. Their old bulbs glow a little brighter when you feed them a loud signal. The red lamp between them lights up when a needle goes deep into the red.

---

### ZASILANIE (Power)

Engages or bypasses the processing. When it is off, the lamps go dark and the needles fall to the left. The TRIM level stays active, so your gain staging does not change when you compare.

---

## Gain staging

LINA reacts to the level you feed it. A quiet track barely touches the tube, and a loud one hits it hard. The right part of the bar at the top of the window helps you get a consistent level into the plugin.

**TRIM** is a small knob that sets the level going into LINA, before **WEJŚCIE**, from −24 to +24 dB. Drag it up or down, use the mouse wheel, or click it while holding Cmd or Ctrl to go back to 0 dB.

**AUTO** sets TRIM for you.
1. Play your track, from a typical passage rather than a quiet intro.
2. Click **AUTO**. The button fills up while LINA listens for about 6 seconds.
3. LINA sets **TRIM** so that your track reaches the **TARGET** level, and shows the result (for example "TRIM SET +6.5 dB").

**TARGET** is the level AUTO aims for, from −30 to −6 dBFS (−18 dBFS by default). Click **AUTO** again during the measurement to cancel it. If no sound comes in, LINA shows **NO SIGNAL** and leaves TRIM as it was. AUTO also works when ZASILANIE is off.

AUTO only moves **TRIM**. WEJŚCIE, WYJŚCIE and POŁĄCZ stay where you left them.

**0 VU** sets the level that puts the needles on 0, from −24 to −6 dBFS (−18 dBFS by default). Modern, loud material will pin the needles to the right at −18. Lower the value (for example −10 dBFS) to bring them back into a useful range.

The 0 VU and TARGET fields work like the knobs. Drag them up or down, use the mouse wheel, **double-click** to type a value, or click them while holding Cmd or Ctrl to reset them. LINA remembers TRIM, 0 VU and TARGET in your project.

---

## Presets

<p align="center">
  <img src="Captures/LINA_Presets.png" alt="Preset manager">
</p>

LINA 1.0 had no presets. The plugin only has a handful of controls, and turning them while listening is still the best way to use it. But a few starting points save time, and it is handy to keep the settings you like.

The **preset bar** at the top of the window gives quick access to your presets.
* **◀** and **▶** load the previous or next preset
* Click the **preset name** to open or close the preset manager. An asterisk (**\***) means you changed the settings since loading it.
* The **☰** button opens a small menu. **Overwrite** saves your changes into the current preset and names it, so you always know what you replace (it is greyed out for a factory preset). **Save As...** saves a new preset, and **Preset Manager** opens or closes the manager.
* **A** and **B** hold two sets of settings to compare two ideas, and **A>B** (or **B>A**) copies the current settings to the other side

The **preset manager** opens over the panel.
* **Factory** holds the factory presets, which cannot be changed, **Unsorted** the presets you saved outside of any folder, then come your own folders (**New**, **Rename**, **Delete**)
* **Double-click** a preset to load it (or select it and press Enter), and **drag** it onto a folder to move it
* **Save**, **Save As...**, **Rename** and **Delete** manage the selected preset (click Delete twice to confirm)
* **Show in Finder** (Show in Explorer on Windows, Show Folder on Linux) opens your preset folder
* **Esc** or **✕** closes the manager

Presets only hold the four EQ bands, NISKIE, NISKI ŚRODEK, ŚRODEK and POWIETRZE. **TRIM**, **WEJŚCIE**, **WYJŚCIE**, **POŁĄCZ** and **ZASILANIE** are not saved in presets, so your levels stay the same while you browse.

The factory presets are colors, not recipes for one instrument. They go from the most discreet to the most obvious.

| Factory preset | What it does |
|---|---|
| **INIT** | The starting point, all four bands at 0 dB |
| **Gentle Glow** | Barely more alive. Nice on a bus |
| **Open Air** | Airy and open |
| **Warm Blanket** | Warm and enveloping |
| **Velvet** | Softer mids, silky top |
| **Golden Hour** | Round and bright at the same time |
| **Sheen** | Shiny and light |
| **Thick & Round** | Thick and dense |
| **Forward** | Up front and present |
| **Smile** | The classic smile curve |
| **Lina's Secret** | The one she kept for herself |
| **Smoke** | Dark and muffled |
| **Faded Print** | Dull, like an old photograph |
| **Deep Floor** | A big, assertive low end |
| **Old Wireless** | A small radio from another time. An effect |

The factory presets also appear in your DAW's own preset menu.

Each preset is a small file and each folder a real folder on your computer, easy to back up or share.

| OS | Preset folder |
|---|---|
| macOS | `~/Library/Audio/Presets/Studio Kozak/LINA` |
| Windows | `%APPDATA%\Studio Kozak\LINA\Presets` |
| Linux | `~/.config/Studio Kozak/LINA/Presets` |

In Reaper, your keys may go to Reaper instead of LINA when you type a value or a preset name. To fix this, click the **+** button at the top of the plugin window and choose **Send all keyboard input to plug-in**.

---

## Bypass

LINA has its own bypass, with a short fade, the delay of the oversampling taken into account, and TRIM kept active. It works like the ZASILANIE switch.

Not every DAW uses it.
* **Reaper** cuts the plugin out with its own bypass button, without a fade. You may hear a small click.
* **Cubase, Nuendo, Logic, GarageBand and Studio One** should use LINA's own bypass, so they should switch without a click.
* **Ableton Live, Bitwig and FL Studio** have not been checked.

For a clean before and after in any DAW, use the **ZASILANIE** switch, or automate LINA's **Bypass** parameter. TRIM stays applied in both cases, so you compare at the same level.

---

## Window size

Drag the lower right corner of the window to resize it, from 60 % to 200 %. LINA remembers the size in your project.

---

## Philosophy

LINA was not designed to be precise. The frequencies are fixed, there are no hidden menus, no complex routing options and no endless preset lists.
Just a handful of controls.
Turn them.
Listen.
Trust your ears.

---

## Typical Applications

LINA may work particularly well on

* Vocals
* Bass
* Acoustic instruments
* Drum buses
* Mix buses
* Synthesizers

And occasionally on sources where it probably shouldn't.

---

## System Requirements

### Windows
* Windows 10 or later, 64 bit
* VST3 compatible host

### macOS
* macOS 11 Big Sur or later
* Intel or Apple Silicon
* Compatible VST3 or Audio Unit host

### Linux
* Linux 64 bit, built on Ubuntu 22.04, should work on 22.04 or later
* Compatible VST3 or LV2 host

---

## Notes

LINA is intended as a musical tone shaping tool. If you are looking for transparent correction, there are many excellent equalizers available.
LINA was built for the moments when transparency is not the goal.
Like the engineer who may, or may not, have inspired it, LINA prefers character over perfection.

---

## License

LINA is **free** for personal and commercial use. Please don't sell it, include it in another product or share the download elsewhere without asking first. The full terms are in `LICENSE.txt`, inside the download.

VST is a registered trademark of Steinberg Media Technologies GmbH.

---

*Stéphan (Studio Kozak)*
