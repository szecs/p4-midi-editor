# P4 Midi Editor

**Open the editor: https://szecs.github.io/p4-midi-editor/**

Edits and tests the settings of the P4 MIDI controller, a six-switch foot controller based on the ESP32-P4.

- Opens P4 JSON backups and Pirate MIDI Bridge 6 profile exports.
- Edits songs, presets, messages, setlists, devices and pedal buttons.
- Simulates the controller's screen, switches and MIDI output. No MIDI leaves the page.
- Saves a JSON backup. Files are not uploaded; changes are kept in your browser.

To work offline, download `index.html` and open it in a browser. It is one file without dependencies.

Reading from and saving to the controller over Wi-Fi needs firmware that does not exist yet.
