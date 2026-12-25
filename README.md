# AKAI MPK mini IV map for Ardour

This Generic MIDI map uses a **custom user preset**, not an assumed factory
mapping. Its eight knobs control the gains of the eight strips in Ardour's
current bank. Keys, pads, transport buttons, and other controls are not mapped.

## Configure the MPK mini IV

1. Load a User Preset (hold **SHIFT** and press **USER PRESETS**).
2. Open **Program Edit** (hold **SHIFT** and press **OCT -**). Set the knobs
   to absolute mode (`Abs`), with `LoVal` 0 and `HiVal` 127, and assign:

   | Knob | CC |
   | --- | --- |
   | 1 | 20 |
   | 2 | 21 |
   | 3 | 22 |
   | 4 | 23 |
   | 5 | 24 |
   | 6 | 25 |
   | 7 | 26 |
   | 8 | 27 |

3. In the Global menu (hold **SHIFT** and press **LOOP**), set `MidiCh` to 1.
4. Save the user preset (hold **SHIFT** and press **OCT +**). Load it when using
   this map.

These are assignments to configure, not claims about the factory preset. See
the [AKAI user guide](https://cdn.inmusicbrands.com/akai/mpk-mini-4/guides/MPK%20mini%20IV%20-%20User%20Guide%20-%20v1.4.pdf)
for editing and saving presets.

## Configure Ardour

1. Copy `AKAI_MPKmini_IV.map` into the `midi_maps` subdirectory of your
   [Ardour user configuration directory](https://manual.ardour.org/setting-up-your-system/files-and-directories/).
   Create the subdirectory if needed, then restart Ardour.
2. Enable **Generic MIDI** under **Preferences → Control Surfaces**, open its
   settings, and select **AKAI MPK mini IV (User Preset)**.
3. Connect the MPK mini IV **MIDI Port** to Ardour's Generic MIDI input. This
   is separate from connecting the keyboard to an instrument track.

The map uses Ardour's bank-relative strip IDs; change banks in the Generic MIDI
interface to reach other strips. There are no controller bindings for banking.
The [Ardour MIDI binding maps guide](https://manual.ardour.org/using-control-surfaces/generic-midi/midi-binding-maps/)
describes banking and MIDI input tracing. If a knob does not respond, trace its
input and check that it sends the configured CC on channel 1.
