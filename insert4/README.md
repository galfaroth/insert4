# insert4

A fork of booboono1's [insert](../insert) (MIT) with **four effect slots on each tape track** instead of two, and a **live bounce**. Tracks 1 to 4, and 5 to 8 with `8 tracks` (18 or newer). The slots take the unit's own effects, the packs' effects (with their own pages, base 58 or newer) and insert's own low-pass and level.

Not beside `insert`: both change the same places of the firmware, so the loader runs only the one whose file comes first. Remove `insert.pack` when you put `insert4.pack` on.

## Controls

In tape mode, a short press of **help** opens the chain page of the selected track, and closes it. T1 to T4 pick the track as ever.

**The chain page:** the four knobs are slots A to D (blue, ochre, grey, red). The sound goes A, then B, then C, then D.

| Gesture | What it does |
| --- | --- |
| Turn | The slot's amount (shift: fine) |
| Click | The slot's own page (help: back) |
| Shift + click | Bypass on and off |
| Press and turn | The list of effects; a click of that knob picks, help closes it |
| Shift + press and turn | The slot moves one place left or right in the chain |

**Shift + help** on the chain page shows the chain's controls (help goes back to the slots):

| Knob | What it does |
| --- | --- |
| Blue | Turn: the chain's amount. Click: the chain on and off |
| Ochre | Click: every amount back to 100 |
| Grey | Shift + click, then shift + click again within 4 s: **print** the chain into the track's audio (tape undo brings the old audio back) |
| Red | Click: **live bounce** on and off |

## Live bounce

With live bounce on, the track's sound after its chain leaves the tape's mix and goes where the tape records the instrument. Arm another track and record: it takes the processed track, with every knob move you make meanwhile. LIVE BOUNCE shows on the page while it is on. It runs only while the tape plays, and it can be on for more than one track at once.

## Kept with the tape

The chains are kept in the tape under `insert4_fx` and `insert4_kept`, apart from insert's: a tape made with insert opens with empty chains in insert4.

## Tested

In op1emu (open-field 0.48, base 72), beside 8 tracks, trackfx and veffbode: it loads with no pack left out. Picking DELAY into slots A and C from the list, the chain controls and live bounce on track 1 were tested: 4,912 blocks went to the recording during 4,912 played. Not on a unit yet.
