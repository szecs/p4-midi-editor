# P4 Midi Editor

**[Open the editor](https://szecs.github.io/p4-midi-editor/)** (nothing to install)

An editor and simulator for the settings of the P4 MIDI controller, a home-built foot controller with six switches and a
touchscreen, based on the ESP32-P4. A Fractal VP4 picks the song, and the controller sends the right MIDI messages to all other pedals.

With the editor you can prepare songs and test them before the hardware is finished.

![Simulated controller screen with six footswitches and a log of all MIDI messages](images/test.png)

## What you can do

- **Open** a P4 JSON backup, or a profile export of the Pirate MIDI Bridge 6. The editor converts the export and lists everything it left out.
- **Edit** songs, presets, messages, setlists, devices and pedal buttons, with undo.
- **Check** your settings: mistakes such as a missing device or a doubly used channel are listed, and a click takes you there.
- **Test** without hardware: press the switches, let the VP4 change songs and scenes, and see every MIDI message with its bytes.
- **Save** everything as one JSON file.

## Quick start

1. [Open the editor](https://szecs.github.io/p4-midi-editor/) and click **Open a JSON file** or **Open the example**.
2. Choose a song and edit its four presets.
3. Click **Test this song** and press the switches.
4. Click **Save as JSON file** to keep your work.

## Songs

Each song has a tempo, four presets, and optional messages for when the song loads and when you leave it.
The list on the right shows the order in which they are sent.

![Song page with the messages of one preset](images/songs.png)

## Devices

Give each MIDI channel a name and a colour, and name its presets and controls. Those names then appear in the song page and in the MIDI log.

![Device page with channels, colours and preset names](images/devices.png)

## Test

The simulator follows the rules planned for the controller: tuner, tap tempo, previous and next song, and protection against MIDI echoes.
No MIDI leaves the page. The Pedals view shows the state of every pedal. Light and dark mode are available on all pages.

![Pedals view of the simulator in dark mode](images/test-dark.png)

## Offline use and privacy

- The editor is one HTML file without dependencies. Download [index.html](index.html) and open it in a browser to work offline.
- Your files are not uploaded. Changes are kept in your browser until you open another file, so save a JSON file as a backup.

## Status

- The controller is still being built. Its firmware cannot read these files yet.
- **Read from P4** and **Save to P4** need firmware with Wi-Fi support, which does not exist yet.
- How the simulated VP4 answers is an assumption that still has to be checked against a real one.

Product names belong to their owners. This project is not affiliated with them.
