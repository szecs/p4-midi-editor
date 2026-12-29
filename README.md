# P4 Midi Editor

**[Open the editor](https://szecs.github.io/p4-midi-editor/)** (nothing to install)

An editor and simulator for the settings of the P4 MIDI controller, a home-built foot controller with six switches and a
touchscreen, based on the ESP32-P4. A Fractal VP4 picks the song, and the controller sends the right MIDI messages to all other pedals.

You can prepare songs and test them here without the hardware. The controller itself serves this same editor over its own Wi-Fi.

![Simulated controller screen with six footswitches and a log of all MIDI messages](images/test.png)

## What you can do

- **Open** a P4 JSON backup, or a profile export of the Pirate MIDI Bridge 6. The editor converts the export and lists everything it left out.
- **Edit** songs, presets, messages, setlists, devices and pedal buttons, with undo and redo.
- **Check** your settings: mistakes such as a missing device or a doubly used channel are listed, and a click takes you there.
- **Test** without hardware: press the switches, let the VP4 change songs and scenes, and see every MIDI message with its bytes.
- **Save** everything as one JSON file, or directly to the controller.

## Quick start

1. [Open the editor](https://szecs.github.io/p4-midi-editor/) and click **Open a JSON file** or **Open the example**.
2. Choose a song and edit its four presets.
3. Click **Test this song** and press the switches.
4. Click **Save as JSON file** to keep your work.

## Songs

Each song has a tempo, four presets, and optional messages for when the song loads and when you leave it.
The list on the right shows the order in which they are sent.

![Song page with the messages of one preset](images/songs.png)

The position in the song list decides which PC from the VP4 calls the song: position 1 is PC 0. To change the order, drag a song (on a phone
by the handle on the left), or use the arrows, **Move to position...** or **Swap with...**. Setlists follow the songs.
Songs and presets can be copied and pasted.

After a move, **Change on the VP4** lists the presets that you have to move on the VP4 too. You see the list again before **Save to P4**.

## Devices

Give each MIDI channel a name and a colour, and name its presets and controls. Those names then appear in the song page and in the MIDI log.
The order of the list is the order of the pedals on the controller's screen. Clear **Show on Live** for a device that needs no tile there.
Names can have accented Hungarian letters.

![Device page with channels, colours and preset names](images/devices.png)

## Test

The simulator follows the rules planned for the controller: tuner, tap tempo, previous and next song, and protection against MIDI echoes.
No MIDI leaves the page. The Pedals view shows the state of every pedal. Light and dark mode are available on all pages.

![Pedals view of the simulator in dark mode](images/test-dark.png)

## With the controller

1. Switch on the controller's Wi-Fi and connect your computer to its network.
2. Open `http://192.168.4.1`. The controller shows this same editor with its current settings.
3. Edit, then click **Save to P4**. The controller checks the settings, stores them and uses them at once.
4. **Send now** on the song page sends the messages of the open preset to the pedals, also before you save.

To move work between this page and the controller, use **Save as JSON file** and **Open a JSON file**.

## Offline use and privacy

- The editor is one HTML file without dependencies. Download [index.html](index.html) and open it in a browser to work offline.
- Your files are not uploaded to the internet. Changes are kept in your browser until you open another file, so save a JSON file as a backup.

## Status

- The controller is still being built. Reading, saving and sending work with its current firmware.
- **Read from P4** and **Save to P4** on this online page depend on your browser: it must allow a website to reach your local network,
  and this has not been tested. The page on the controller always works.
- **Main controller** (Devices > MIDI settings): with VP4, the controller waits for the VP4's answer when you choose a song. With P4, songs load at once and the
  last song loads after power-up. This needs the firmware of 29 December 2026 or later; older firmware ignores it.
- The simulated VP4 answers as measured on a real one. Set what your VP4 scenes send under Devices > MIDI settings > "Scenes from the VP4": channel, CC number and the value of scene 1.

Product names belong to their owners. This project is not affiliated with them.
