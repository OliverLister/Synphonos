<div align="center">

<img src="docs/banner.png" alt="" width="560">

# Synphonos

**A timecode generator that plays the show.**

Synphonos plays your audio and sends SMPTE timecode, as LTC, MTC or both, locked to
where that audio has got to. Press Play, and the console follows. It also holds your
cues: place them on the song, and export them to grandMA2 or grandMA3.

[**Download for Windows**](../../releases/latest) · [New in 1.2](#new-in-12) · [Quick start](#quick-start) · [Videos](#see-it-run) · [What it does](#what-it-does) · [Programming a console](#programming-a-console) · [Coming from 1.1](#coming-from-11) · [If something goes wrong](#if-something-goes-wrong)

Windows 10/11 · 64-bit · one file · free

</div>

---

## Download

**[Get the latest release](../../releases/latest)**: one zip,
`Synphonos-1.2.0-windows-x64.zip`, about 32 MB, holding three files:

| File | What it is |
|---|---|
| `synphonos.exe` | The program. One self-contained file, about 37 MB. |
| `LICENCE.txt` | The licence, terms and privacy notice. Keep it with the exe: its own section 2 asks anyone passing the program on to include it. |
| `Synphonos - How to use.pdf` | The manual: 183 pages, from a ten-step quick start to what every line of an exported macro does, with every picture taken from the running program. |

There is no installer. Unzip it into a folder of its own (a folder on the show
machine's desktop is fine) and double-click the program. No runtime is needed and no
registry keys are written. Deleting the folder removes the program; its settings and
your shows are kept apart from it.

> **SmartScreen.** The program is not code-signed yet, so Windows may warn you the
> first time you run it. *More info* → *Run anyway*. To be sure the zip is the one
> published here, check its SHA-256 first: the release page gives it, with the one
> command that prints it.

The first start shows the licence, terms and privacy notice, under a notice that
Synphonos is still being developed. *I accept* works once you have scrolled to the end.
You are asked once, and again only when a later version changes the terms, as 1.2 does.

**Coming from 1.1 or 1.0?** Read [Coming from 1.1](#coming-from-11) or
[Shows from 1.0](#shows-from-10) before you open a show on the new version.

## New in 1.2

- **Tempo that follows the song.** *Detect* listens with a beat-tracking model built
  into the program, and finds the tempo, the bars and any tempo change that holds for
  eight bars or more. Nudge the grid by a millisecond, or drag it on the waveform.
- **Rehearse a song.** In Program mode: a metronome on the song's beats, a pre-roll of
  one, two or four bars, and a loop drawn with Shift+drag across the stems.
- **Keys and pads.** Any sequence can have a key that puts a mark in it as the song
  plays. The pads and buttons of a MIDI controller can do whatever a key does.
- **A cue list that keeps up.** It can keep the current cue in the middle, and a line
  above it says which cue is current and which is next, counting down while it plays.
- **An Export window laid out like the console.** Tiles for the page, sequence, macro
  and timecode, then the song's page with each sequence on its executor: drag one to
  move it. On grandMA2, Flash and Go- sequences now fire; on grandMA3, a Release cue now
  turns its sequence off.
- **Sound first.** The sound and the timecode come before everything else on the
  computer, and at rest the window uses a small part of one processor core, where it
  could keep a whole one busy. A stem whose drive stops answering falls silent by itself
  and comes back in the right place. The playhead now shows where the sound is heard: it
  ran about 45 ms ahead.
- **More ways in and out.** Many more audio files open, among them Opus, Apple Lossless,
  WMA and the sound of videos. A MIDI file can become marks, *Cue sheet…* writes the
  marks out for a spreadsheet, Reaper, Audacity or Resolve, and *Export show…* puts a
  show and all its audio in one folder to zip and send.
- **Harder to lose work.** The show keeps its ten newest backups, restored from the
  *Files* window. Ctrl+Z brings back a stem taken out by mistake, and works in Show mode
  too.
- **Claude can help, if you let it.** *Let Claude in…* in *Settings*, *General* lets
  Claude, Anthropic's AI assistant, read the open show and, only if you tick it, change
  marks, sequences and tempo, or play. It is off until you switch it on; switch it off
  before a show. What it reads goes to Anthropic, while Synphonos itself still connects
  to nothing.

Every change, fix and known issue is in [CHANGELOG.md](CHANGELOG.md).

## Quick start

1. **Run it.** Click the start-up animation away, scroll the terms to their end and
   accept them.
2. **Load a song:** drop an audio file on the window, or press *Load…*.
3. **Open the output settings:** the cog in the bottom right corner, then *Output*.
   Pick your audio interface under *Device*, and leave *LTC* ticked. Until you choose
   channels yourself, a two-channel device plays the song on channel 1 and LTC on
   channel 2; one with more channels plays the song on 1 and 2 and LTC on 3. Patch the
   LTC channel into the desk's timecode input.
4. **Set *Rate* and *Starts at*.** The rate must match the desk's (24, 25, 29.97 NDF,
   29.97 DF or 30). *Starts at* is the timecode at the first sample of the song:
   `01:00:00:00` is a common choice.
5. **Press Play.** The readout turns gold and runs, and the desk should lock.

For MTC instead of LTC, see [MTC on Windows](#mtc-on-windows-loopmidi).

LTC is a harsh buzz. Keep its channel out of the PA and out of your headphones.

> **Before the doors open:** play a song, watch the desk take the timecode, lock the
> show. That three-step check catches the rate, the routing and the port, which between
> them are almost every problem anyone has.

## See it run

Two short videos, recorded on earlier versions, so the window looks a little different
from 1.2's.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=IdgJ8q4Xi3k"><img src="docs/demo-video-1-1.jpg" alt="The Synphonos 1.1 video on YouTube: place cues on the song and send them to grandMA2 (3:31)"></a>
<p><b>Recorded on 1.1</b> · 3:31<br>
Place the cues on the song, then send them to the desk: sequences, marks and BPM
paste, then the export. One command pasted into grandMA2 onPC, and it runs the cues
with the music. 1.2's Export window is laid out anew.
<a href="https://www.youtube.com/watch?v=IdgJ8q4Xi3k">Watch on YouTube</a></p>
</td>
<td width="50%" valign="top">
<a href="https://www.youtube.com/watch?v=pcTgkhOVEvU"><img src="docs/demo-video.jpg" alt="The Synphonos demo on YouTube: download it, set up timecode in grandMA2, press Play (2:59)"></a>
<p><b>Recorded on 1.0</b> · 2:59<br>
Download it, load a song, set up the timecode in grandMA2, and press Play. The output
settings have since moved behind the cog in the bottom right corner.
<a href="https://www.youtube.com/watch?v=pcTgkhOVEvU">Watch on YouTube</a></p>
</td>
</tr>
</table>

## What it does

A lighting or video desk that runs from timecode needs something to tell it what time
it is. Synphonos is that something, and it is also the thing playing the music, which
is the point. The timecode is not synchronised to the audio; it is **counted from it**,
one sample at a time, in the same audio callback that fills the output buffer. There is
nothing to line up and nothing that can drift.

It sends timecode two ways, and you can use either or both at once:

- **LTC**: longitudinal timecode, as audio, on a channel of the same output device.
  Plug that channel into the desk's timecode input.
- **MTC**: MIDI timecode, as quarter-frame messages, out of a MIDI port. On Windows
  that usually means a virtual port such as loopMIDI, to another program on the same
  machine.

<div align="center"><img src="docs/window.jpg" alt="The Synphonos window in Show mode: a gold timecode readout, three stems drawn as glowing grains, the transport and the set list" width="640"></div>

The window has two modes, and timecode goes out the same way in both:

- **Show** runs the show: the set list, your own marks to find your way, the transport.
- **Program** places the marks a console fires as cues, in sequences, and exports them.

### What it is not

Synphonos is a **generator only**. It will not chase timecode coming in from somewhere
else, it will not free-run without a file, and it will not loop the show (Program mode
loops a part of a song while you work on it). If you need a machine that follows another
machine, this is the wrong tool, and [what it won't do](#what-it-wont-do) is an honest
list of the rest.

### What you need

- A Windows 10 or 11 machine, 64-bit.
- An audio output with a spare channel for LTC, or a MIDI port for MTC.
- A desk that reads timecode, set to the same frame rate.
- Your show's audio, in any ordinary format.

No installer, no runtime, no licence key, no internet connection.

## Running a show

**The set list.** A *show* is the whole evening: an ordered list of songs, each with its
own stems, its own start and its own marks. Click a song's number to load it, or
give *Previous song* and *Next song* keys and run the set from the lighting console.
*An hour each* puts song 1 at `01:00:00:00`, song 2 at `02:00:00:00` and so on, so one
song's cues can never match another's. *Duplicate* puts a copy of the loaded song,
with its stems, marks and tempo, just below it.

<div align="center"><img src="docs/setlist.png" alt="The set list: eight songs, an hour apart" width="560"></div>

**Show files.** *Save as…* writes a `.synshow`: the set list, the stems, the starts,
the marks, the sequences and the cues, with each sequence's key or pad. The device, the
port, the keys for actions and the look stay in the machine's own settings, so a show
copies to a **backup rig** without dragging the first machine's device names with it.
Each stem is stored as an absolute path *and* relative to the show file, so a show
folder copied to another drive finds its own audio. Every change is saved within a
second. Before a save writes over the file, at most once a minute, the file as it was is
kept in a *Backups* folder beside it: the ten newest, put back with *Restore…* in the
*Files* window. *Export show…* copies a show and every stem it plays into one folder, to
zip and send.

**Stems.** Up to 8 files play together as one song: the instrumental, the BVs, the MD
track. They share a transport, a position and one set of timecode, so there is nothing
to line up. Each gets a mute, a level and its own channels, so a stem can go to the desk
separately. Different lengths are fine. Each is read by itself, so one on a drive that
stops answering falls silent alone, and the status bar names it. A stem whose file has
gone missing stays in the show as *not found*: put the file back and press *Look again*.

**Marks.** Named points in the song (*verse 1*, *last chorus*), saved with it and back
when it loads. Page Up and Page Down step between them, and any mark can be given a key
that goes straight to it. These are Show mode's own marks, for finding your way; the
marks a console fires live in Program mode.

**The waveform.** Every stem, drawn as fine glowing grains: what has played is gold,
what is to come is ivory. Click to move the playhead. A zoom bar above the stems shows
the part of the song in view; Ctrl+scroll zooms in until one frame is 24 points wide,
Shift+scroll moves along, and Alt+scroll sizes one stem. *Follow* decides what a
zoomed-in view does while playing: *Page*, *Smooth* or *Stay put*. *Smooth* keeps the
playhead in the middle, or wherever you move the view to.

**Speed.** 10% to 200%, like a tape: the pitch moves with it. Timecode keeps to the
track: at 50%, one second of timecode takes two seconds, LTC comes out at half speed and
MTC quarter-frames half as often.

**Keys, including from other apps.** Every transport action can be given two keys. Turn
on *Ticked keys work from other apps*, tick a key, and it works while **another program
has the keyboard**, so the set runs from grandMA onPC without touching the timecode
machine. Ticked keys show in gold, and Synphonos hands them back whenever its own window
is in front. Pads and buttons on a MIDI controller can do the same: choose its port under
*MIDI in* in *Settings*, *Keys*, click a key's button, and hit the pad.

**The lock.** The padlock in the bottom right corner runs the show without letting
anything change it. Play, pause, jumps, going to a mark, *Next song* and the levels keep
working; stems, marks, starts, the frame rate, the output's Track and LTC channels, the
running order and every edit in Program mode are frozen. **Stop asks twice**, because
Escape is the key a hand reaches for by reflex. It survives a restart: a show machine
left locked comes back locked.

**The window remembers.** Its size and place, Show or Program, the show, the song and
the playhead. The *Files* window (the folder in the bottom right corner) says where the
show and the settings are kept, lists the last eight shows, and can move either
somewhere else.

**The look.** Six presets (Gold, Ember, Rose, Verdant, Moonlight, Mono), or set the
accent, ground and text yourself and everything else follows. Glow, scale, density and
waveform height are all adjustable, as is how much of the start-up animation plays.

## Programming a console

Since 1.1. Program mode keeps the readout, the stems and the transport, and turns the
lower half of the window into sequences, a cue table and the tools to edit them.

<div align="center"><img src="docs/program.jpg" alt="Program mode in a wide window: three stems, six sequences with their marks, and the cue table" width="820"></div>

**Sequences.** Each one stands for a sequence on the console: the main cue list, a
strobe button, the blinders. A sequence has a name, a colour, a function (Goto, Go+,
Go-, Top, Pause, Temp, Flash, Swop, Toggle, On, Off), an executor and a default hold.
A show holds up to 32, and every song of the show uses the same ones.

**Marks.** A mark is a moment the console does something: the next cue of a cue list,
or the press and release of a button. Press M at the playhead or double-click in a
sequence; drag to move, drag a box to select several. Marks land on timecode frames,
or on beats with *Snap* set to *Beats*.

**Cue numbers.** In a Goto sequence every mark is a cue with a number. A cue placed
between 2 and 3 becomes 2.5, and no number ever changes by itself. Type a number the
sequence already has and that mark fires the same cue again, so a second verse goes
back to the verse look.

**The cue table** lists the song's marks in time order: cue, name, sequence, time,
hold, fade and out. The selected row is edited in place, and with several rows selected a
change to the name, the sequence or the hold changes them all. While the song plays, the
table follows the playhead; *Cue list* in *Settings*, *General* can keep the current cue
in the middle instead, with a snap or a glide. In the medium and wide windows, one line
above the table says which cue is current and which is next, with a countdown while it
plays.

**Tempo and the beat grid.** *Set BPM* takes a typed tempo (20 to 400), a tapped one,
or detects it from a stem with a beat-tracking model built into the program, which also
finds the bars and where each one starts. A song can change tempo partway through: add
a change at the playhead, or let Detect find the ones that hold for eight bars or more.
The grid nudges by a millisecond, and with Set BPM open it can be dragged on the
waveform. Beat and bar lines run through the stems and the sequences.

**Copy, paste and BPM paste.** Marks copy from one song to another and keep their
spacing. *BPM paste* repeats the copied marks at a tempo (every quarter beat, beat, bar
and so on) for a number of beats, bars or seconds. Each copy is placed from the start,
never from the copy before, so bar 64 is as exact as bar 1. Undo goes back 200 steps.

**Rehearsing.** *Pre-roll* starts Play one, two or four bars before the playhead,
Shift+drag across the stems draws a loop, and the metronome clicks the song's beats,
higher on the first of each bar.

**Keys for sequences.** Give a sequence a key, and pressing it puts a mark in that
sequence where the song is heard, without selecting anything: a kick on one key and a
snare on another, along with the song.

**From a MIDI file, and out to other programs.** *Import MIDI…* turns a `.mid` file's
notes and markers into marks, each track into a sequence. *Cue sheet…* writes the marks
out as a spreadsheet, or as markers for Reaper, Audacity or Resolve.

**Cue times.** Each cue can have a fade, an out fade, a delay, an out delay, a mode
(Normal, Assert, X-Assert or Release), a command and an info line, and each sequence an
Off time. Leave a time empty and the console keeps its own. Fades are drawn as dashed
lines over the sequences, so you can see where the light is gone, and a Release cue has
a short bar where its sequence goes off.

### Export to grandMA2 and grandMA3

*Export…* writes the loaded song as two files: a macro, and the timecode it imports. A
switch at the top of the window picks **grandMA2** (3.9.60 or later) or **grandMA3**.

<div align="center"><img src="docs/export.png" alt="The Export window: the console switch at the top, the Page, Sequence, Macro and Timecode tiles, and the song's page with each sequence on its executor" width="560"></div>

- **Laid out like the console.** Four tiles, like grandMA's own pools, hold the page,
  sequence, macro and timecode numbers: drag one up or down, or click it to type one.
  Under them is the song's page as the console has it, ten faders at a time, with each
  sequence on its executor in its own colour. Drag a sequence to another executor, and
  one line beside *Export* says what the export will do and what goes where.
- **Where the files go:** straight into grandMA onPC on the same PC, onto a USB drive
  laid out for a console, or into a folder to copy over by hand.
- **Nothing reaches the console until you run the macro there.** The window shows the
  commands to type afterwards, with a button that copies them.
- **What the macro does:** stores each new cue of a Goto sequence, empty, for you to
  fill; labels the cues and the sequences; puts each sequence on its executor and sets
  the button to the sequence's function; imports the timecode; and deletes itself. On
  grandMA2 it makes the page first if the console does not have it; for grandMA3 that is
  *Create page* in the Page tile's menu.
- **Exporting again keeps your looks.** Synphonos remembers which cues it has stored.
  The next export stores only the new ones, relabels the rest and brings the time of
  every event up to date.
- **Cue commands go out only when ticked.** A command is something the console runs
  each time its cue fires, and a show from someone else can carry ones nobody at the
  desk has read. The window lists them in full, under a tick that is off every time it
  opens.
- **The timecode listens to the slot selected on the console** (*Link Selected*, or
  *&lt;Selected&gt;* on grandMA3), unless you choose another behind the gear.
- **It is one song at a time,** and it writes files: sending to a console over the
  network is not built.

> **Tried on onPC, not yet on a real console.** On grandMA3 the whole export, and
> playback from a timecode slot, were run on onPC 2.4.2 and 2.5.1, and on 2.4.2 with
> Synphonos's own MTC arriving through a loopMIDI port; 1.2's export was run again on
> 2.4.2. On grandMA2 the export was run on onPC 3.9.63 in a new show: the cues are made
> with their names, fades and Off time, every function fires, and with Synphonos's own
> MTC through loopMIDI the cues fired within 15 ms of their times. Cue modes, info,
> commands and colours have not been checked on grandMA2, and neither export has been
> tried from a USB stick. The manual says what is untried, chapter by chapter and in one
> table, and [CHANGELOG.md](CHANGELOG.md) lists it under *Known issues*. If you run an
> export on a console, please say how it went.

## MTC on Windows: loopMIDI

Windows has no built-in virtual MIDI ports. To send MTC to another program on the same
machine, install [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) (or a
similar virtual MIDI driver), create a port in it, then select that port in Synphonos and
as the MTC input in the receiving program. Hardware MIDI interfaces appear in the list
directly.

The program explains this itself: **Set up a MIDI port…** in *Settings*, *Output* walks
through the steps and opens the loopMIDI download page. loopMIDI's driver is not packaged
inside Synphonos, because its licence does not allow that, so it is installed separately.

grandMA3 onPC takes no MIDI from the PC until its *MIDI from wing* setting is switched
off. The manual's grandMA3 chapter has the steps.

## Specifications

| | |
|---|---|
| **Timecode out** | LTC (audio, −20 to 0 dBFS, default −10) and MTC (quarter-frames, trim −8 to +8 frames). Either or both, switchable while playing. |
| **Frame rates** | 24, 25, 29.97 NDF, 29.97 DF, 30. Not 23.976. |
| **Audio formats** | WAV (also over 4 GB, and Wave64), AIFF, CAF, FLAC, Apple Lossless, Ogg Vorbis, Opus, MP3, MP2, AAC (`.m4a`, `.mp4`, `.aac`), and the sound of MP4, MOV, MKV and WebM videos. With the decoders that come with Windows (an optional feature on its N editions): WMA and the sound of WMV videos, Dolby Digital (`.ac3`, `.eac3`) and an MP3 inside a WAV. Sample rates from 8 kHz to 768 kHz. |
| **Audio out** | WASAPI shared mode, at the device's default sample rate. Not ASIO. |
| **Limits** | 8 stems per song, 200 songs and 32 sequences per show. |
| **Speed** | 10, 25, 50, 75, 100, 125, 150 or 200%. |
| **Tempo** | 20 to 400 BPM, typed, tapped or detected, with tempo changes within a song. |
| **MIDI in** | Notes and controllers from one port, as keys. Not timecode: it never chases. |
| **Console export** | grandMA2 3.9.60 or later; grandMA3, tried on 2.4.2 and 2.5.1. Not at 29.97 DF: neither console's timecode has drop-frame. |
| **Settings** | `%APPDATA%\Synphonos`: the settings, with `crash.log` and `activity.log` in `Logs`. New shows go in `Documents\Synphonos\Shows`, each in a folder of its own. The *Files* window can move either. |
| **Network** | None: it connects to nothing. With *Let Claude in…* switched on, programs of your own Windows account on the same computer can connect to it; a page in a browser cannot. |

Up to 1.1 the settings were in `%APPDATA%\tcgen\config`. 1.2 moves them on its first
start and leaves a note there, so 1.1 still finds them; shows you already have stay where
they are. The MIDI port keeps the program's old name on purpose, so a grandMA2 patch
expecting the `tcgen MTC` port carries on working.

### Default keys

| Action | Key | | Action | Key |
|---|---|---|---|---|
| Play / Pause | Space | | Back to play start | Backspace |
| Stop | Escape | | Go to start | Home |
| Jump back / forward | Left / Right | | Add mark | M |
| Previous / next frame | `,` / `.` | | Previous / next mark | PgUp / PgDn |

*Play*, *Pause*, *Speed down*, *Speed up*, *Return on pause*, *Previous song*, *Next song*,
*Lock the show*, *Metronome on/off* and *Pre-roll on/off* have no default key: every
sensible key is already doing something, and which ones matter depends on the show. Give
them keys in *Settings*, *Keys*, and tick them if the set is to be run from the console.

Program mode adds editing keys of its own: Ctrl+C, Ctrl+X and Ctrl+V; Ctrl+Z to undo and
Ctrl+Y to redo; Delete; Ctrl+← and Ctrl+→ to nudge the selection a frame, with Shift a
second; and Ctrl+A for every mark in the selected sequence. Ctrl+Z and Ctrl+Y work in
Show mode too, for stems and Show marks. In Program mode Shift+drag across the stems
draws a loop and L turns it on and off, and a sequence can be given a key in its
right-click menu or in *Settings*, *Keys*.

### Command line

```
synphonos                                            open the window
synphonos --version
synphonos --help
synphonos --selftest                                 timecode core checks; exit 0 or 1
synphonos --render-ltc out.wav 01:00:00:00 25 30     30 s of LTC as a 48 kHz WAV
synphonos --tempo song.wav                           what Detect would find in a file
synphonos --mcp                                      for Claude to start, when Let Claude in… is on
```

All but the first run headlessly: no window, no audio device, no MIDI port.

## What it won't do

Better to read this now than to find out at the production meeting.

- Chase or slave mode: it generates timecode, it never follows it.
- Free-run without a file, or loop the show. Program mode loops a part of a song, for
  working on it.
- Audible scrubbing, and pitch-preserving speed change.
- 23.976 fps. ASIO. Split output devices.
- Changing song stops playback: it is a load, not a segue.
- Stems cannot be moved in time against each other, or reordered.
- Send to a console over the network, or export every song at once.
- Keys from other apps are Windows only.

**Worth knowing about files.** MP3 encoder delay and padding are removed from the LAME
header, and the lead-in of AAC in `.m4a`, `.mp4` and `.mkv` is skipped as the file says,
so `00:00:00:00` is the first real sample. Where nothing in the file says how long the
encoder's delay is, the music starts that much late: about 25 ms in an MP3 with no LAME
header or inside a WAV, 21 to 23 ms in a bare `.aac`, 10 ms in `.mp2` and 5 ms in `.ac3`.
Use WAV, FLAC or `.m4a` where that matters. Jumping to any point lands on its exact
sample, in every type.

## Coming from 1.1

- **The settings move on 1.2's first start,** from `%APPDATA%\tcgen\config` to
  `%APPDATA%\Synphonos`, and a note left behind means 1.1 still finds them. The device,
  the channels, the port and the keys come with them. Your shows stay where they are and
  open as before. New shows go in `Documents\Synphonos\Shows`, and the *Files* window
  offers to move the shows 1.1 kept beside its settings into folders of their own there.
- **You are asked to accept the terms once more,** so start 1.2 once before the day of a
  show. The privacy notice lists the new files 1.2 writes, and a new section 9 is about
  letting an AI assistant in.
- **1.1 can still open 1.2's shows.** A show with a tempo change in a song opens and
  plays in 1.1, which says changes are not being saved because the show is from a newer
  Synphonos, and never saves over it. A show that 1.1 saves loses its sequences' keys
  and pads.
- **Use one version on a machine where you can.** 1.1 saves the shared settings with
  only what it knows, so back in 1.2 its own settings are as they were at first: the
  metronome, the pre-roll, the MIDI in port (pads do nothing until you choose it again),
  the folder for new shows, what to do with stems added to a show, the *Cue list*
  choice, *Faders at once*, and *Keep on when Synphonos starts* for Claude. Going
  between the two also asks for the terms each time.
- **Update every machine before sharing a show,** the backup rig included.
- **Export again** any song with Flash or Go- sequences for grandMA2, or with Release
  cues for grandMA3: exported from 1.1, they do not do what they should on the console.
  A song set up on TC Slot 1 now listens to the slot selected on the console; choose the
  slot again behind the gear in Export if you want that one whatever is selected.
- ***Places* is gone from the Export window.** Every sequence keeps the executor it had
  in every song, now as its own.
- **Move marks set on an `.m4a` stem.** 1.1 played the encoder's lead-in as music, so a
  mark or a beat grid set on one in 1.1 is 23 to 48 ms late in 1.2.

## Shows from 1.0

- **1.0 cannot open a show saved by 1.1 or 1.2.** A show saved by 1.0 opens in 1.2 as it
  was: its marks stay Show mode's marks, and Program mode starts empty with one sequence,
  *Main cue*. From then on it is saved in the new format. Keep a copy of the 1.0 file for
  any machine still on 1.0.
- **1.0 refuses a newer show and leaves the file alone.** It says the file is not a
  readable show file and carries on without it.
- **Update every machine before sharing a show,** the backup rig included.
- **Use one version on a machine.** 1.0 does not find the settings 1.2 has moved, so it
  starts with fresh ones of its own, and *New* in 1.0 still starts its empty show over
  the default show in the old folder. Remove 1.0 once 1.2 is in use, and keep every show
  in a file of its own with *Save as…*.

## If something goes wrong

| What you see | What to do |
|---|---|
| The desk will not lock to LTC | LTC is sent only while the song plays. Check *LTC* is ticked in *Settings*, *Output*, that its channel is the one cabled to the desk's timecode input, and that the frame rate matches the desk. Raise the level a few dB from −10. |
| The second diamond is red | MTC is on with no working port. Click the diamond: the help window walks through installing loopMIDI and making a port. |
| The third diamond is red | Windows refused a ticked key, usually because another program holds it. The status bar says which; pick a different key. |
| Keys do nothing at all | A text field has the keyboard. Click the window background. |
| The first diamond is red | No audio device is open. Plug the interface back in and press ↻ beside *Device* in *Settings*, *Output*. |
| Your set list is not there when Synphonos starts | The show's drive was not there, and an empty show has opened under the same name. Change nothing: close Synphonos, plug the drive in, and start it again. If the empty show has been saved over yours, *Restore…* in the *Files* window brings yours back. |
| Audio stutters, timecode with it | The machine is not keeping up, though 1.2 puts the sound and the timecode before everything else on it. Close what else is running. |
| One stem falls silent and the rest play on | Its drive has stopped answering: a USB stick pulled out, a network folder gone, a disk going to sleep. The status bar names it, and the stem comes back in the right place when its drive does. |
| Cues drift through the night | The frame rate does not match the desk's. It is nearly always this. |
| A song says *not found* after its stems | A stem's file has moved or been renamed. The show keeps it: put the file back and press *Look again* in *Settings*, *Tracks*. |
| Every cue is early or late by the same amount after an export | *TC*, beside the gear at the top of the Export window, should be the song's *Starts at*. |
| Synphonos 1.0 says a show is not a readable show file | The show was saved by 1.1 or later. Update that machine. |
| Synphonos 1.1 says changes are not being saved, as the show is from a newer Synphonos | The show has a tempo change in a song. 1.1 plays it but will not save over it: update that machine. |
| It fell over | It writes what happened to `crash.log`, in `Logs` beside its settings, and tells you where. Send that, or **Save report…** from the About window: one text file with the diagnostics, the activity log and the crash log, to read over and attach. |

The manual in the download has a longer list, and a chapter on what is known to be
wrong. If you are still stuck, write to contact@synphonos.com, or
[open an issue](../../issues) with the output of *Copy diagnostics* in the About window.
Say which version you have: it is in the bottom row, at the right. Issues are public:
read what you paste first. The diagnostics name your audio device and MIDI port, and
the last message may name a file.

## Licence, privacy and donations

Synphonos is **free**. Install it on as many machines as you like, use it commercially,
and pass the unchanged program on to whoever you want, with `LICENCE.txt` alongside it.
It comes with no warranty: it is a tool for live work, and deciding whether to trust it
with a show, testing it first, and having a fallback if it stops, are yours to do.

It **makes no network connections and collects nothing**, about you or about your show.
If you switch on *Let Claude in…*, what Claude reads of the show goes to Anthropic, as
with anything you show Claude; sections 9 and 12 of the terms say so.

This repository is the download and the documentation. Synphonos is free to use but is
not open source, and the source is not published here. The full terms are in
[`LICENCE.txt`](LICENCE.txt), which is the same document that ships in the zip; the
documentation and the artwork in this repository are © 2026 the author of Synphonos, all
rights reserved. It is built from open-source components: every one of them, the licence
it is used under and that licence in full are listed in
[`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt), and under **Licences and
third-party notices** in the About window. The audio decoder,
[Symphonia](https://github.com/pdeljanov/Symphonia), is compiled in unmodified under the
MPL-2.0, and the notices carry the offer of its source at the exact version used.
What changed in each version is in [`CHANGELOG.md`](CHANGELOG.md).

If it saved your evening, [buy me a coffee](https://buymeacoffee.com/synphonos). Donations
are gifts, not purchases: nothing is unlocked and nothing is withheld.
