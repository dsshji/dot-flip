# dot-flip

A flip-dot display that plays music with its mechanical clicks.

Flip-dot displays were built for train stations and airport boards. This one follows a song instead, each disc turning over with the melody, black face to white face, by electromagnet. Every click is both the image and the sound of music, even though nothing in it was built to play.

**43 × 43 cm** · 28 × 28 discs · Raspberry Pi 3 B+ · speaker

[![Both Sides – flip-dot Persona piece](https://img.youtube.com/vi/jxHpeLITDCo/maxresdefault.jpg)](https://youtu.be/jxHpeLITDCo)

## Digital prototype

The piece started as a p5.js sketch, with a synthesized click sound made to imitate the real discs:

- [preview](https://editor.p5js.org/dsshji/full/OJB_bCk_a)
- [code](https://editor.p5js.org/dsshji/sketches/OJB_bCk_a)

From there it was translated to Python, then to serial frames sent to the real board, and finally moved onto a Raspberry Pi.

## How the music becomes a drawing

A "pen" moves across the board column by column, one lap every 4 bars of the song. Each note it meets leaves a mark:

- **position**: the row comes from the note's pitch (high notes at the top, low at the bottom)
- **thickness**: lower notes draw thicker strokes
- **length**: louder notes (higher velocity) flip more discs
- **long notes** keep flipping continuously instead of holding still
- **jumps** from one note to the next are drawn as connecting lines across rows and columns, using Bresenham's line algorithm

Some instruments (MIDI numbers 0 and 118: Acoustic Grand Piano and Melodic Tom) are only heard and not drawn, so the board doesn't fill up with accompaniment. Long silences are shortened, and between songs a swoosh wipes across the board before the next one starts.

## Hardware

- Raspberry Pi 3 B+
- JBL speaker on the Pi's AUX (3.5 mm) output
- 2 flip-dot panels (Alfa-Zeta XY5, 14 × 28 discs each), stacked to 28 × 28
- USB-to-RS485 adapter, with its A/B signal wires connected to the display (57600 baud)

### Panel addresses

Each panel's address is set with its DS1 DIP switches. From top to bottom the addresses are `4, 3, 1, 2`:

| Panel (top → bottom) | Rows  | Address | DS1 switches 1–8                |
| -------------------- | ----- | ------- | ------------------------------- |
| B1                   | 0–6   | 4       | OFF OFF ON  OFF OFF OFF OFF OFF |
| B2                   | 7–13  | 3       | ON  ON  OFF OFF OFF OFF OFF OFF |
| B3                   | 14–20 | 1       | ON  OFF OFF OFF OFF OFF OFF OFF |
| B4                   | 21–27 | 2       | OFF ON  OFF OFF OFF OFF OFF OFF |

## Running it

```bash
pip install -r requirements.txt
python main.py
```

The serial port is picked automatically: `COM3` on Windows, `/dev/ttyUSB0` on Linux (see [board.py](board.py)).

**Without the board:** in [main.py](main.py), replace `import board` with `import preview as board`. The display is then drawn in the terminal instead.

**Sound:**
- Windows uses its built-in MIDI synth, so there's nothing extra to install (sounds not the best though)
- On the Pi, notes are played by FluidSynth through the headphone jack:
  ```bash
  sudo apt install fluidsynth fluid-soundfont-gm
  ```

### On the Raspberry Pi

[dotflip.service](dotflip.service) starts the piece on boot and restarts it if it crashes, for example when the board's USB is unplugged. The last song played is saved in `last_song.txt`, so after a restart it picks up from that song.

```bash
sudo cp dotflip.service /etc/systemd/system/
sudo systemctl enable --now dotflip

journalctl -u dotflip -f        # watch the logs
sudo systemctl stop dotflip     # stop it
```

The service expects the project in `/home/dasha/dot-flip` with a virtualenv in `.venv`

## Project structure

| File                       | What it does                                             |
| -------------------------- | -------------------------------------------------------- |
| [main.py](main.py)         | main loop: songs → pen → display                         |
| [songs.py](songs.py)       | loads the MIDI playlist into notes and per-song stats    |
| [pen.py](pen.py)           | the pen: marks, thick strokes, Bresenham lines           |
| [board.py](board.py)       | turns the grid into serial frames for the 4 panels       |
| [preview.py](preview.py)   | the same interface, drawn in the terminal (no hardware)  |
| [sound.py](sound.py)       | plays the notes out loud (Windows MIDI / FluidSynth)     |
| [dotflip.service](dotflip.service) | systemd service for the Pi                       |
| [music/](music/)           | the MIDI files                                           |
| [test/](test/)             | early board tests                                        |
| [frame/](frame/)           | SVG sketch for updating the backframe of the display. WIP to be cut out on the laser cutter|

## Playlist (Persona)

MIDI files from [Online Sequencer](https://onlinesequencer.net):

1. [Rivers In The Desert (Persona 5)](https://onlinesequencer.net/3984214)
2. [It's Going Down Now (Persona 3 Reload)](https://onlinesequencer.net/3966309)
3. [Last Surprise (Persona 5)](https://onlinesequencer.net/4203312)
4. [Beneath The Mask (Persona 5)](https://onlinesequencer.net/3942363)
5. [A Way Of Life (Persona 3 Portable)](https://onlinesequencer.net/4682602)
6. [Color Your Night (Persona 3 Reload)](https://onlinesequencer.net/4018514)
7. [Full Moon Full Life (Persona 3 Reload)](https://onlinesequencer.net/4368919)
8. [Heaven (Persona 4)](https://onlinesequencer.net/4142018)
9. [Take Over (Persona 5 Royal)](https://onlinesequencer.net/4086750)
10. [When the Moon's Reaching Out Stars (Persona 3 Reload)](https://onlinesequencer.net/4211463)
11. [Pull The Trigger (Persona Q2: New Cinema Labyrinth)](https://onlinesequencer.net/4317522)
12. [Wake Up, Get Up, Get Out There (Persona 5)](https://onlinesequencer.net/4040829)

## Credits

[sound.py](sound.py) and [dotflip.service](dotflip.service) was written with Claude. Everything else is mine.


## Note
First time ever using most Raspberry Pi, doing physical computing with Python serial communication, and working with flip-dot display. Learnt a lot on the hardware side, and physical debugging, and for setting up systems bigger than ever before in class!
