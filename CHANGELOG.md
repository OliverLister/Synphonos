# Changelog

What has changed in Synphonos, newest version first. Each entry says what changed for
someone using the program, and ends with the date it was made.

## 1.2.0 (2026-12-25)

Everything built on top of 1.1.0 since 2026-10-12. Version 1.2 starts with
the tempo work (2026-10-19).

### In short

- **Tempo that follows the song:** Detect now listens with a beat-tracking
  model built into the program, and finds the tempo, the bars and where each
  bar starts. A song can change tempo partway through, and Detect finds a
  change that holds for eight bars or more. Nudge the grid by a millisecond,
  or drag it on the waveform. The playhead now shows where the sound is
  heard: it ran about 45 ms ahead.
- **Sound and timecode first:** they now come before everything else on the
  computer, so a busy or stuck window does not stop them. Each stem is read
  by itself: one whose drive stops answering falls silent alone, and comes
  back in its place.
- **Rehearse a song in Program mode:** a metronome on the song's beats, a
  pre-roll of one, two or four bars, and a loop drawn with Shift+drag across
  the stems.
- **Keys and pads:** any sequence can have a key that puts a mark in it as
  the song plays, and the pads and buttons of a MIDI controller can do
  whatever a key does.
- **A cue list that keeps up:** it can keep the current cue in the middle,
  with a snap or a glide. A line above it says which cue is current and
  which is next, counting down while it plays, and a Release cue is marked
  where its sequence goes off.
- **An Export window laid out like the console:** tiles for the page,
  sequence, macro and timecode, then the song's page as the console has it,
  with each sequence on its executor. Drag a sequence to move it, and one
  line says what the export will do. The timecode now listens to whichever
  slot is selected on the console. On grandMA2, Flash and Go- sequences now
  fire; on grandMA3, a Release cue now turns its sequence off.
- **More ways in and out:** many more audio files open, among them Opus,
  Apple Lossless, WMA, Dolby Digital and the sound of MP4, MOV, MKV and WebM
  videos. A MIDI file's notes and markers can become marks. *Cue sheet…*
  writes the marks out for Excel, Reaper, Audacity or Resolve, and *Export
  show…* puts a show and all its audio in one folder to zip and send.
- **Claude can help, if you let it:** *Let Claude in…* in Settings, General
  lets Claude, Anthropic's AI assistant, read the open show and, only if you
  tick it, change marks, sequences and tempo, or play. It is off until you
  switch it on, and can stay on between starts if you tick that, and every
  change it makes is one Ctrl+Z. What it reads
  goes to Anthropic, as with anything you show Claude; Synphonos itself
  still connects to nothing.
- **Harder to lose work:** the show keeps its ten newest backups, restored
  from the Files window. A stem taken out by mistake comes back with Ctrl+Z,
  which now works in Show mode too, and removing a song asks first.
- **Its own folders:** the settings move to `%APPDATA%\Synphonos` on 1.2's
  first start, and 1.1 still finds them there. New shows go in
  `Documents\Synphonos\Shows`, each in a folder of its own, with its stems
  copied in beside it if you like.
- **And:** duplicate a song, move a sequence up or down, an activity log and
  *Save report…* for when something goes wrong, far less work for the
  computer at rest, and .m4a songs that are no longer 23 to 48 ms late.

### Added

- **Claude can work with the open show.** *Let Claude in…* in Settings,
  General lets Claude, Anthropic's AI assistant (or another one that uses the
  same way in), read the open show and help with it: list and add marks at
  bars, times or timecodes, number and name cues, set fades and holds, add
  sequences, listen for the tempo and set it, look at how loud a stem is, and
  say what an export would write. It is off until you switch it on, and
  off again each time Synphonos starts unless you tick *Keep on when
  Synphonos starts* (in the card, or in Settings, General; it counts for your
  Windows account on this computer, and nowhere else): then it
  is let in again at each start with the same ticks, once the terms are
  accepted, and the status line says so; *Switch off* unticks it. A card
  first says what it can and cannot do, and reading is all it may do
  until you tick *Change marks, sequences and tempo* or *Play, pause and move
  the playhead*. While it is on, a bar at the bottom says who is connected,
  what they may do and what they did last, with *Switch off*. Everything it
  changes in one go is one Ctrl+Z, the show goes into Backups before its
  first change (and that backup stays for as long as the program runs,
  however many newer ones there are), and it can undo only its own last
  change. What you stop in Claude before Synphonos has begun it is not done
  afterwards. It can never
  export, open, save as or delete a show or a song, write a cue's console
  command, move stems or change your settings, and it can change and play
  nothing while the show is locked or in Show mode.
  Settings shows the line that connects Claude Code and the lines for Claude
  Desktop. Synphonos itself still connects to nothing: only programs of your
  own Windows account on the same computer can come in, and not a page in a
  browser. (2026-12-22, 2026-12-23)
- **Many more types of audio file open.** Opus, Apple Lossless, CAF, MP2,
  Wave64 (.w64) and WAVs over 4 GB now load, play and feed Detect. So do WMA,
  Dolby Digital (.ac3, .eac3) and an MP3 inside a WAV, with the decoders that
  come with Windows (its N editions have them only as an optional feature),
  and the sound of an MP4, MOV, MKV, WebM or WMV video. Every one of them
  starts and jumps to the exact sample, checked against the WAV each was made
  from. If Windows' own decoder stops answering, which it can on a busy
  computer, mostly with a WMA or WMV, Synphonos opens the file again where it
  was, in about two of the four seconds of sound it keeps ready. (2026-12-22,
  2026-12-24)
- **A file that cannot be played says what it is and what to do.** WavPack,
  Monkey's Audio, True Audio, AVI and the others are named, with what to
  convert them to. (2026-12-22)
- **A MIDI file can become marks.** *Import MIDI…* (*MIDI…* in the wide
  window, and in the *…* menu of the small one) reads a .mid file's notes
  and markers. Each track goes into a sequence of the same name, another one
  you pick, a new one, or nowhere, and a drum track can be split so that
  each note gets a sequence of its own. The window says how many marks it
  will make, what it leaves out and why, and shows where they fall, before
  anything is made. Markers become cues with their names. The file can start
  anywhere in the song, or before it; a mark can be held for as long as its
  note; and a song with no tempo can take the file's. Importing the same
  file again adds only what is not there yet, and one undo takes the whole
  import back. In Program mode a .mid file can also be dropped on the
  window. (2026-12-22)
- **A song can change tempo.** Set BPM has a Sections row: *+ Change at
  playhead* starts a new tempo section at the beat nearest the playhead, at
  the tempo it is in now. With two or more sections they are listed (number,
  where it starts as a bar and a time, tempo, beats to a bar, and a × to take
  a change out) and a click on a row selects it. Tempo, Tap, ×2, ÷2, the
  first beat (*Starts at*, for a change), the nudge buttons and Bar all act
  on the selected section, and a change of tempo keeps the beat nearest the
  playhead where it is, as before. Every section starts at beat 1 of a bar,
  and the bar numbers count on across it; the bar before it may be short and
  keeps its number, and the last beat before a change is a little longer or
  shorter than the others. The stems show each section's tempo after its
  bar number (*126 BPM*, with *3 beats* when the bar changed), the tempo
  button shows the tempo at the playhead, Snap: Beats lands on the beats of
  whichever section it is in, and Apply is one step in Undo. Clear tempo
  takes the changes with it. A show with a tempo change is saved so that
  Synphonos 1.1 will open it but never save over it. (2026-10-19)
- **Detect finds tempo changes.** When the beats it hears step to another
  tempo by a BPM or more and hold it for eight bars, Detect fills the list
  with a section for each (*3 sections found: 120 → 126 → 120*), each change
  on a bar line where the downbeats are clear (otherwise on the beat nearest
  the one before's bar line), each tempo a whole number where one fits, and
  the beats to a bar of each stretch where the downbeats say. It replaces
  every section in the window, including ones you added by hand; Cancel
  throws the answer away. (2026-10-19)
- **BPM paste can follow the song's tempo changes.** In a song with tempo
  changes the BPM paste window has a *Follow the song's tempo changes* tick,
  on at first, which greys the tempo: the copies land on the song's beats
  wherever its tempo has taken them (every ½ beat stays on the beats you see
  across a change). Without the tick, or in a song with one tempo, the copies
  are one typed tempo apart, as before. The tempo opens on the song's tempo at
  the playhead. (2026-10-19)
- **Nudge the grid by a millisecond.** Set BPM has a Nudge row: -10, -1, +1
  and +10 move the whole grid (the selected section, in a song with tempo
  changes; hold Ctrl to move the sections after it too), first beat
  included, by that many milliseconds, and the row says where the first beat
  is to a thousandth of a second. The first beat is no longer held to whole frames; typing it as
  M:SS:FF still works, and a first beat between two frames is kept until you
  type a new one. Nudged earlier than the start of the song, the first beat
  goes on by whole bars, so every bar line stays where you put it.
  (2026-10-19)
- **Drag the grid on the waveform.** With Set BPM open, drag a beat line in
  the stems or in the sequences and its whole section moves with it, so that
  beat follows the pointer (hold Ctrl to move the sections after it too).
  Hold Shift to change the tempo instead: the beat nearest the playhead
  stays where it is (if the playhead is not in that section, its first beat
  does) and the beat you hold follows the pointer. A move that
  would squeeze a section out is not made: the drag keeps the last place that
  was allowed. The grid on screen shows the change as you drag, Apply keeps it
  and Cancel throws it away. A drag that starts on a mark's diamond or flag
  still moves the mark, and with Set BPM closed the grid cannot be moved, so
  it is never shifted by accident while you are marking. While it can be
  dragged the lines are drawn stronger, so they can be seen over a loud
  waveform. (2026-10-19, 2026-12-22)
- **Set tempo and Clear tempo can be undone.** Applying a tempo in Set BPM is
  one step in Undo, however many nudges, drags and typed changes led to it,
  and BPM paste's tempo goes back with its marks. (2026-10-19)
- **Export show: send a show with its audio.** *Export show…*, beside
  *Save as…* on the show line and in the Files window, asks for a folder and
  makes a folder there named after the show, holding a copy of the show and
  an *Audio* folder with every stem of every song. Zip that folder and send
  it: unpacked anywhere, on any computer, the show opens with every stem
  found. A file played by several songs is copied once, two files of the
  same name both go (the second as *name (2)*), and a stem whose file is
  missing is not copied (the status line says how many). When the show plays
  the sound of a video, it names the video and asks first, since the whole
  of it would go along, picture and all. The show you have open
  is not changed and stays where it is. The copying runs while you carry on
  working; the Files window shows how far it has got, with Stop (which
  takes effect at once, also inside a large file), and Open folder when it
  is done. Only sound and video files go along, whatever a show from someone
  else names as its stems: anything else, and a link that leads to another
  file, stays out, and the line at the end names it. The show in the folder
  says nothing of where your files were on this computer, also after you
  open it there to check it. (2026-10-22,
  2026-12-22, 2026-12-24)
- **Undo brings back a stem removed by mistake.** Taking a stem out of a
  song (its ×, a loaded one or one marked *not found*) is a step in Undo,
  and so are Add…, Load… and dropping files onto the window. Ctrl+Z puts the
  stems back as they were, each with the level, mute and channels it had,
  and Ctrl+Shift+Z or Ctrl+Y takes it out again. Like every Undo, it reaches
  back as far as the last time you loaded another song or changed the set
  list. While a song plays, an Undo that reaches a change to the stems says
  *Pause first*, as taking one out does, and Undo waits until stems that are
  still loading are in. (2026-10-22, 2026-12-24)
- **Ctrl+Z works in Show mode too.** Undo and Redo were only on the keys in
  programmer mode; they now work in Show mode as well, for stems and for
  Show marks (adding, renaming, moving and deleting them). A key you have
  set to one of these combinations in the keys list still does what you set
  it to. (2026-10-22)

- **Move a sequence up or down.** Hold a sequence by its name in the
  sequences under the stems and drag it up or down: a gold line shows where
  it will land, and it lands when you let go. In the Sequences tab, select a
  sequence and use the two triangles beside *+ Add sequence*. A sequence
  keeps its marks, its height and everything set on it, the show is saved
  with the new order, and a move is a step in Undo. A move changes only the
  order in the window: nothing moves on the console, because each sequence
  has its executor whatever order the window shows them in. The hint over the
  sequences says how. (2026-10-30, 2026-12-22)
- **Duplicate a song.** *Duplicate*, between *Add song* and *An hour each*
  in the set list, puts a copy of the loaded song straight below it, named
  "&lt;name&gt; (copy)": its stems with their levels, mute and channels (stems
  not found too, to be looked for again), its marks in every sequence and
  its Show marks with their names, cues, holds, times and keys, its tempo
  and tempo changes, and its start. What the consoles hold for the song is
  not copied, so the copy exports as a new song with numbers of its own.
  You stay on the song you were on. The copy starts at the same timecode as
  the original, and two songs on one timecode fire each other's cues on a
  console, so the status line says so and suggests a start of its own or
  *An hour each*. Greyed, saying why, while the show is locked, while
  stems are still loading, and when it already holds 200 songs.
  (2026-12-17)
- **Backups of the show.** The show already saves itself a second after
  every change; now, before a save writes over the file, the file as it was
  is kept in a *Backups* folder beside the show (`<show> <date> <time>.synshow`),
  at most once a minute and only when the show itself changed: changing
  song alone does not count. The ten newest of each show are kept and older
  ones removed; nothing else in that folder is touched. The Files window
  has a *Backups* line: pick one by its date and time, and *Restore…* asks,
  keeps the show as it is now as a backup of its own (so a Restore can be
  undone the same way), puts the chosen one back and opens it. Not while the
  show is locked, and never over a show saved by a newer Synphonos, which
  is never backed up either. If a backup cannot be made (a full disk, a
  folder that cannot be written), the status line says so once and the show
  is still saved. *Export show* leaves the backups out. Backups that came
  with someone else's show, dated years ahead, are listed last and never
  push your own out, and neither do those made before you flew west and put
  the clock back. (2026-12-17, 2026-12-24)
- **Sequence keys.** Any sequence can have a key. In Program mode, pressing
  it puts a mark in that sequence where the song is heard, as M does for the
  selected sequence, but without selecting anything, so you can tap a kick
  on one key and a snare on another along with the song and the rows stay
  still. The mark lands on a frame and takes the sequence's hold and, in a
  Goto sequence, the next cue number, as M's does; each is one step in Undo,
  and none is made while the show is locked. Set a key in the sequence's
  right-click menu (a *Key* row at the top) or in Settings, Keys, under the
  new *Sequences* heading, which lists every sequence of the show with its
  colour, name and key. The key shows after the sequence's name in its row
  (*snare  1*). A key does one thing: given to a sequence, it is taken from
  the action, mark or other sequence that had it, and the status line says
  which. Ticked to work from other programs, a sequence's key is taken from
  them only while Synphonos is in Program mode. Holding the key adds one
  mark. Sequence keys are kept in the show, with the sequence: moving a
  sequence keeps its key and deleting it frees it. Undo leaves keys as they
  are, as it always has for marks' keys: it puts a sequence back, but not
  which key it had, and a deleted sequence brought back by Undo has its own
  key again. In Show mode they do nothing. A show saved by Synphonos 1.1
  loses its sequences' keys. (2026-12-17, 2026-12-18)
- **A metronome.** In Program mode, a small metronome after the tempo button
  clicks on every beat of the song's tempo while it plays, higher on the
  first beat of each bar. It follows tempo changes and the beats to a bar,
  and the speed: at 50 % it clicks half as often, at the same pitch. Click
  it to turn it on or off, or give *Metronome on/off* a key in Settings,
  Keys (it has none until you do). It is gold while on, and greyed, saying
  *Set a tempo first*, in a song with no tempo, which turns it off. While
  Set BPM is open it follows the grid being set, so the grid can be lined up
  by ear, and Cancel puts the song's own back. It clicks through a pre-roll,
  as a count-in, and while looping only the beats inside the loop. Settings,
  Output has a Metronome row under Track: *Mix*, at first, puts the click
  with the stems on the Track row's channels; or give it channels of its
  own, as for a stem, but never LTC's (turning LTC on, or moving it, onto
  them puts the metronome back with the stems, and says so). Its level
  starts at -12 dB, from -40 to 0 dB, and the window's Vol turns it down
  with the stems. Show mode never clicks: leaving Program mode turns it off,
  and it is off whenever Synphonos opens. At Small it is in the … menu.
  (2026-12-17)
- **Pre-roll.** In Program mode, the row under the stems has *Pre-roll*
  after the tempo button: *Off*, *1 bar*, *2 bars* or *4 bars*. With it on,
  Play (the button or a key) from a pause or a stop starts that many bars
  before the playhead, counted in the song's tempo where the playhead is
  (with no tempo set, a bar counts as two seconds), and never before the
  song's start. The play start stays where the playhead was, so *Back to
  play start*, and a pause with *returns to play start* ticked, go back to
  the spot you were checking, not to where the pre-roll began. The console
  sees a jump to the pre-roll's start, as for any jump. A jump, Go to or a
  mark while playing has no pre-roll, and Show mode never has one. The new
  key *Pre-roll on/off* (no key until you give it one) switches between Off
  and the last length chosen, and the length is kept in the settings. At
  Small it is in the … menu. (2026-12-17)
- **Loop a part of the song.** In Program mode, Shift+drag across the stems
  to draw a loop: two gold lines through the stems and the sequences, with
  the waveform outside them dimmed, and a faint band in the zoom bar. Its
  ends land on frames, or on beats with Snap on Beats. Playing from inside
  the loop, reaching its end goes back to its start; playing from outside
  it plays on through. Drawing the loop or turning it on round the music
  that is playing catches it; behind the music, it lets it play on. Dragging
  the start line past the music while it goes round keeps it going round,
  from the new start. Each turn is a jump, with the short gap any
  jump has, and the console gets a clean relocate every pass. With the
  pre-roll on, Play starts before the playhead as set, and each turn goes
  back to the loop's start. A loop that reaches the end of the song turns
  a frame before it. *Loop*, after Pre-roll, is lit while looping: click it,
  or press **L** (*Loop on/off*), to turn looping off and on; off, the lines
  go quiet, nothing is dimmed, and the loop stays for next time. Drag
  either line to move that end; Shift+click in the stems clears the loop.
  Each song keeps its own loop until Synphonos closes; it is not saved in
  the show. Not while Set BPM is open, where Shift+drag changes the tempo.
  In Track view, Shift on a flag still adds it to the selection. Leaving
  Program mode turns looping off, and in Show mode L does nothing, so it is
  free for a Show mark. A Show mark given L before 1.2 keeps it, as does a
  sequence keyed L in a show from another computer: in that song Loop has
  no key until you give it one in Settings, Keys. Pre-roll
  and Loop's rows there say they work in Program mode only. (2026-12-17)
- **MIDI in: pads and buttons on a controller work as keys.** Settings,
  Keys has a *MIDI in* choice at the top: a MIDI port, or *No port*, as it
  starts. With a port chosen, every key button also learns MIDI: click it
  (it says *Key or pad*), then hit a pad or press a button on the
  controller, and it reads `Note 36/10` or `CC 20/1` (the note or
  controller number, then the channel). A pad then does what that key does:
  an action, a Show mark, or in Program mode a sequence, so marks can be
  tapped into sequences from drum pads along with the song. It works
  whatever has the focus, another program included, so it has no tick for
  that. A note fires each time it is hit; a controller fires as it goes past
  halfway, and again only after it has come back down, so a held button or
  a fader pushed up fires once. Note Off, clock, timecode and the rest are
  ignored, so the port MTC goes out on can be chosen too. A mark made from a
  pad lands where the song was heard when the pad was hit, however busy the
  window was: hit while a file dialog or a question is open, it is still
  made there once the dialog closes. Anything else a pad does (Play/Pause,
  a jump, the next song) is left out when Synphonos gets to it more than a
  quarter of a second late, so pads hit behind a dialog do not all go off
  at once, and the status line says so. A pad given to one thing is taken
  from whatever had it, as a key is, and the status line says which; hit
  again straight after it was learnt, it counts as the same hit. The port is
  kept in the settings and opened whenever Synphonos starts; the list of
  ports is read again each time it opens; one that is not there or will not
  open shows as *(not open)*, and the status line says why. Pads for
  actions are kept with the keys in the settings; a sequence's or a Show
  mark's in the show. 1.1.0 leaves a pad it cannot read alone, and a show
  saved by 1.1.0 loses its sequences' pads, as it loses their keys.
  (2026-12-18)
- **A cue sheet, for other programs.** *Cue sheet…*, beside *Export…* in
  Program mode (at Small, in the … menu), writes the marks out as a file.
  *Format*: *Spreadsheet*, a .csv for Excel, Google Sheets or Numbers (song,
  sequence, function, cue, name, timecode, seconds, hold and the cue's
  times, to print or hand on); *Reaper*, Reaper's marker file, written
  exactly as Reaper writes it, with a region for each song and a marker for
  each mark, for Reaper's Region/Marker Manager and the desks that import
  it; *Audacity*, its labels, a held mark as a stretch of the song; and
  *Resolve*, timeline markers for a video team cutting to the same song.
  *Songs*: this song, or every song in set-list order (Spreadsheet and
  Reaper). *Times*: the song's timecode or from the song's start (Reaper and
  Resolve). Each sequence has a tick, all on at first, and the window says
  what the file will hold (*10 cues from 2 songs*, naming a song with no
  marks in the ticked sequences) before *Save…* asks where, offering a name
  made from the show and the song. *Copy* puts the spreadsheet's rows on the
  clipboard, to paste into a sheet. Every time is the start of the frame the
  mark fires in, as the console gets it. A text that begins like a formula
  (`=`, `+`, `-`, `@`) is written with an apostrophe in front, so the
  spreadsheet shows it rather than working it out. A choice a format does
  not have is greyed, saying why, and what cannot be written is said by
  name: songs that overlap in timecode, a song that runs past midnight
  (Reaper and Resolve), more than 999 marks (Resolve). It edits nothing, so
  it works while the show is locked. (2026-12-18)
- **An activity log, and a report to send.** Synphonos now keeps
  `activity.log` in the `Logs` folder beside its settings, with
  `crash.log`: one line, with the time, for every message in the status
  line, the audio device and MIDI
  port it opens, the graphics adapter it draws with, and every show and song
  it opens, backs up and exports. The show saves itself after every change;
  the log notes that once a minute. It keeps about the last 512 KB.
  About has *Save report…*: one text file with the diagnostics, the
  activity log and the crash log, to read over and attach to an email.
  Paths in the logs and the report have the account's own folders written
  as `%USERPROFILE%` and `%APPDATA%`, so the account's name is not in them.
  About lists the activity log under Files. (2026-12-17, in Logs 2026-12-18)
- **Copy diagnostics says more.** It now gives the Windows version and
  build (Windows 11 named as such) and the graphics adapter and driver,
  and the build id. (2026-12-17)
- **The program file says what it is.** In Explorer, Properties, Details,
  `synphonos.exe` now shows its name (Synphonos), its version and the
  licence's copyright line, as Task Manager and Windows' own dialogs do.
  (2026-12-17)
- **Stems can be copied into the show's folder.** When you add stems to a
  show that sits in a folder of its own, a bar above the status line asks
  *Copy these stems into the show's folder?* Copy puts them in an `Audio`
  folder beside the show and plays them from there once they are copied, so
  the folder holds the whole show; Leave plays them from where they are, as
  before. Tick *Always* to stop the question: the choice is kept in Files,
  under *New shows*, as *Adding stems* (Ask, Copy into the show's folder,
  Leave where they are). The copying runs in the background with a count and
  Stop; the stems play from where they were until it is done, and the files
  you added them from are never touched. A stem already in `Audio` is not
  copied twice, and Undo keeps to the copies. Set BPM, a loop and the zoom
  stay as they are when the stems go over to their copies. While the show is
  locked, Copy is greyed, and copies finished meanwhile are used once it is
  unlocked. (2026-12-18)
- **The shows 1.1 kept beside its settings can be moved into folders of
  their own.** Synphonos 1.1 saved shows in its settings folder. When some
  are still there, Files says so under *New shows* (*12 shows are still in
  the old settings folder*), with *Move them…* and *Leave them*. *Move
  them…* lists them, each with where it will go (a folder of its own in the
  shows folder), ticked, or why it stays, greyed: a folder or a show of that
  name is already there, another show in the list takes that name, it was
  saved by a newer Synphonos, it names stems on another computer, work
  recovered from it is beside it (the list says how to rename that so both
  can move), or it cannot be read. Each show
  is saved at its new place with its backups, read back and checked, and
  only then taken out of the old folder; one that cannot be checked or
  removed stays where it was. The open show carries on from its new place,
  and Recent shows names the new places in the same order. A tick, *Also
  copy their stems into each show's folder*, says how much it would copy,
  and copies each show's stems into an `Audio` folder beside it one show
  after another, with the count and Stop, as adding stems does; the stems
  where they are now are left as they are. It starts ticked when *Adding
  stems* is set to copy. Once the last show's stems are copied, the status
  line sums it up: how many shows went over to their copies, and any show
  that stayed or whose stems could not be copied. *Leave them* stops the offer for
  good; the shows still open from Recent shows and *Load show…*. Moving is
  greyed while the show is locked, an export runs or stems are being
  copied. (2026-12-21)
- **The cue list can keep the current cue in the middle.** Settings,
  General, *Cue list*: *Keep in sight* scrolls only when the cue that fires
  is out of sight, as before; *Middle, snap* keeps the current cue (the last
  one at or before the playhead) on a faint band in the middle of the list,
  jumping there as each cue fires; *Middle, smooth* glides there. The next
  cue is always the row under it, and there is room above the first cue and
  below the last so every cue can reach the middle. It follows while the
  song plays and when the playhead is moved, not when a row is only
  selected, nor while you type in a row. Scroll the list yourself and it
  stops following until you next press Play or pick the choice again; the
  band is only there while it holds the current cue, so it going says the
  list has stopped following. (2026-12-23)
- **Release cues can be seen.** A cue set to Release (right-click it, Mode)
  has a short upright bar in its sequence where the sequence starts to go
  off, once the cue's fades are done, and the same bar after its number in
  the cue list. A sequence set to Release for all its cues shows it on
  every one. (2026-12-23)
- **Now and next above the cue list.** One line says which cue is current
  and which comes next, each in its sequence's colour, and while the song
  plays how long until the next fires (*in 3.2 s*, or *in 1:05* past a
  minute). Not at the Small size, where there is no room. (2026-12-23)
- **The version is in the bottom row,** beside the buttons at its right-hand
  end. (2026-12-25)
- **A notice that Synphonos is still being developed,** over the terms on the
  first start and whenever the book opens them: some things may not work as
  they should, run your show all the way through first, and where to write
  when something goes wrong. A click copies the address. (2026-12-25)

### Changed

- **Follow: Smooth stays where you put it.** It kept the playhead in the
  middle, and moving the view while the song played stopped it following
  until the next Play. Now it goes on scrolling with the song from wherever
  you move the view to, by Shift+scroll or the zoom bar: put the playhead a
  quarter of the way across and it stays there, or look further ahead and
  the view keeps that far ahead. It is kept over a pause. If you had moved
  right off the playhead, the next Play, or a click that moves the playhead,
  brings the view back to it. Choose *Smooth* again for the middle.
  (2026-12-25)
- **The terms have to be scrolled through before *I accept* can be pressed,**
  with the wheel, the bar beside them or the arrow and Page Down keys. Your
  place in them is kept when the window changes size. When the terms have
  changed, what is new comes first in the same text.
  (2026-12-25)
- **The Export window is laid out anew.** The console switch is in the middle
  of its top, with × beside it, and Escape closes it without stopping what is
  playing. Under it, in one row: a gear with the song's Timecode Options
  (grandMA2) or Settings (grandMA3), where the song starts on the console's
  timecode, how long it runs, and where the files go. Below them, four tiles
  like grandMA's own pools: Page, Sequence, Macro and Timecode, each with its
  number and the name the console gets. Drag one up or down to change its
  number (Escape puts it back), or click it to type one; right-click it for its name and the rest (ClearAll, *Delete the macro when
  it has run*, *Store every cue again*, *Create page*). Then the song's page
  as the console itself has it, ten faders at a time, or 5 to 30 of them
  (*Faders at once* in Settings, General): grandMA2's faders
  with their buttons and the button executors under them, grandMA3's knobs,
  keys, faders and X-keys. Each sequence is on its executor in its own
  colour, with its number, its cues or marks and what its button does. One
  the macro will put there anew is dashed, and executors another song has are
  striped with that song's name. *Colours…*, or a right-click between the
  executors, has the console's colours.
  Drag a sequence to another executor to move it there, in every song; dropped
  on another sequence, the two change places, and the line beside *Export*
  names everything that will move before you let go. Where it may go is lit
  while you hold it: a cue list goes on a fader, the rest on buttons, and
  nothing goes where another song's sequence is. A sequence with no marks in
  this song is faint on its executor. Hold one over ◂ or ▸ to turn the page.
  Dropped on *Not exported* it is left out, and dragged back it goes in again.
  Ctrl+Z takes any of it back.
  Right-click a sequence, or the ⋯ on it as the pointer passes, for its name,
  its colour, what its button does, its number in the console's pool, its
  executor (and *Only this song*, to give this song one of its own), and which
  of its marks go.
  One line beside *Export* says what the export comes to and what it puts
  where, or why there cannot be one, and the tile or the sequence that stops
  it is marked. If the page you type is one where another song already has
  something on the same executor, it says which song and what. After an
  export, the window says what to do at the console.
  *Places* is gone: the lists of faders and buttons that sequences filled in
  order. In a show that used them, every sequence keeps the executor it had in
  every song, now as its own, and Ctrl+Z past that point puts them back where
  they were. (2026-12-22, 2026-12-23)
- **Far less work for the computer.** The window was drawn again at every
  refresh of the screen, even with nothing on it changing: on a 240 Hz
  screen that kept a whole processor core busy just by being open. It is now
  drawn ten times a second at rest and about seventy while playing (at every
  refresh on a 60 Hz screen), and at once for a key, a click, a pad or a
  change in the song. A song with 300 marks and 8 stems open in Program mode
  went from a whole core to about a fortieth of one at rest, and to about a
  sixth while playing. The cue list and the sequences are also worked out
  about four times as fast, which matters most in songs with many marks.
  (2026-12-22)
- **An exported timecode listens to the slot selected on the console.** The
  slot is *Link Selected* (*&lt;Selected&gt;* on grandMA3) unless you choose
  another behind the gear in Export; it was TC Slot 1, and
  nothing fired when the console had its timecode on another slot. A song
  set up before and left on TC Slot 1 moves to the new default too: choose
  the slot again if you want that one whatever is selected. (2026-12-20,
  2026-12-22)
- **A name can only hold what grandMA2 takes.** The fields for show, song,
  sequence and cue names, and the names in Export, do not take
  `? ! & , ; $ | \ [ ] { } ^ ~` or emoji, typed or pasted, and the status line
  says what was left out: grandMA2 refuses a whole name for one of them. The
  name patterns in Export keep the brackets of their fill-ins. A cue's
  Command and Info leave out the few a macro cannot carry. A name that came
  from a file or an older show stays as it is here, and Export changes it for
  the console: *R&B, live?* arrives as *R+B live*. The names in the Export
  window are shown as the console will have them. (2026-12-20)
- **The terms are version 1.2.** On its first start 1.2 shows the terms
  once more, saying what is new: the privacy notice now lists everything
  1.2 writes (the show's backups, the folder *Export show* makes, a saved
  cue sheet, the activity log, a saved report and stems copied into a
  show's folder), what a crash log now holds, and where the settings, the
  logs and new shows are now kept, and what the settings hold when Claude is
  kept on. A new section 9 is about letting an AI
  assistant in: it is optional, it is somebody else's product, what it reads
  goes to whoever makes it, and checking its work is yours to do. Synphonos
  itself sends nothing anywhere, as before. (2026-12-17, the cue sheet and
  the new folders 2026-12-18, the assistant 2026-12-22, 2026-12-25)
- **The settings are kept in a folder called Synphonos.** On its first start
  1.2 moves `settings.toml` from `%APPDATA%\tcgen\config` to
  `%APPDATA%\Synphonos` and says so in the status line. It leaves a note in
  the old folder, so Synphonos 1.1 still finds the same settings. The shows
  you already have stay where they are and open as before, from Recent
  shows or Load show. If the settings cannot be moved, 1.2 goes on using
  them where they are and tries again next time. A settings folder you chose
  yourself in Files stays where it is. (2026-12-18)
- **New shows go in Documents\Synphonos\Shows, each in a folder of its
  own.** New show… and Save as… start there, and a show saved straight into
  that folder gets a folder of its own, named after it. Files has a *New
  shows* part to open that folder, choose another, or go back to the
  default. The default show, the one open before any show is saved, is
  there too on a new computer; one an earlier version left beside its
  settings is still used. (2026-12-18)
- **The crash log is in a Logs folder.** `crash.log` is now kept in
  `%APPDATA%\Synphonos\Logs`, beside the activity log, moved there once from
  beside the settings, and moves with the settings if you move them in
  Files. (2026-12-18)
- **Export lists every cue command.** The Export window showed the first
  twelve commands the ticked cues carry and counted the rest; it now lists
  them all in the same box, which scrolls. (2026-12-17)
- **Changing the tempo keeps the beat nearest the playhead where it is.**
  Typing a tempo, dragging the number, tapping, x2 and ÷2 in Set BPM no
  longer pivot on the first beat, so a grid you lined up in the middle of the
  song stays lined up there. Before the first beat, or with the playhead at
  the start, the first beat stays put as before. When the change would put
  the first beat before the start of the song, it goes on by whole bars.
  Bar 1 stays where the music starts: it goes on the new grid's beat nearest
  where it was, so x2 and ÷2 leave it exactly where it was and a small change
  moves it by less than half a beat. (2026-10-19)
- **Set BPM draws the grid you are working on.** Once you change anything in
  the window, the stems and sequences show the grid as it would be, not the
  last one applied. Snap: Beats, BPM paste and the export still use the
  applied one until you press Apply. (2026-10-19)
- **Detect listens with a beat-tracking model.** It finds the tempo, how many
  beats make a bar, and which beat is the first of a bar, so bar 1 now lands
  on a downbeat where the music starts, instead of on whichever pulse was
  strongest. Songs it could not read before, where the beat is slow or
  sparse, now get a tempo (a slow, sparse song came out at 73). The tempo is read to a hundredth
  of a BPM or better, and is a whole number when the song is set in one; the
  first beat is lined up with the sound to a few milliseconds. It also fills
  in Bar when the bars are clear (otherwise Bar is left as you had it). It
  works through the song once, on a thread of its own that uses about a
  quarter of the processor, so the window and the sound carry on; on a fast
  computer a song takes a few seconds, on an older one longer; if it stops
  without an answer the window says so. If the model cannot answer
  (too few beats, or it fails), the older method runs instead and the window
  says "older method" beside its answer. The model is part of the program,
  nothing is downloaded, and nothing leaves the computer. (2026-10-19)

- **What a cue command may do on grandMA3 is said in the window.** A grandMA3
  timecode runs cue commands as the console's user *Guest*, who can play
  things (*Go+ Macro 5*) but not store, label or delete. The tip on *Write
  cue commands* says so when the export is for grandMA3, and so does the
  manual. (2026-12-22)
- **The manual is written for 1.2:** 183 pages, where 1.1's had 132, with
  every picture of the program taken again from 1.2. New chapters cover
  rehearsing a song (the metronome, pre-roll and looping a part), cue sheets
  and letting Claude in; the Export chapters follow the new window, tile by
  tile; and 72 more questions are answered from its text. It says of
  each part of an export what has been tried on onPC and what has not.
  The pictures of the bottom row and of the first start are of the program
  in the download.
  (2026-12-23, 2026-12-24, 2026-12-25)

- **Big shows draw faster.** With thousands of marks and two dozen sequences,
  a frame of the window takes about half the time it did, and a fifth of it
  or less when you are zoomed in. The files of a song are gone through for
  their waveforms two at a time, so they no longer all pull at the drive the
  song is playing from. (2026-12-24)

### Fixed

- **Picking an audio interface puts the timecode where the manual says.**
  Until you choose channels yourself, each device gets the layout that suits
  it: the song on 1 and LTC on 2 on a stereo output, the song on 1 and 2 and
  LTC on 3 where there are more. Before, the layout of the computer's own
  output was kept from the first second on, so a new user who then picked an
  interface had LTC on 2. Channels you have chosen stay as they are, and so
  do those 1.1 saved. (2026-12-25)
- **Nothing stops a song that is playing but you.** Dropping a file on the
  window, *Add…*, *Load…*, taking a stem out, *Look again*, removing the song
  itself, *Add song*, removing a song higher up the set list, and picking the
  output device that is already in use all stopped the song. Now the last
  three leave it playing (a song added waits below, not opened), and the
  others say *Pause first*, before they ask you anything. (2026-12-24)
- **A stem that is there but cannot be played is no longer called *not
  found*.** Settings, Tracks says *cannot be played*, with the reason when
  the pointer is over its name. (2026-12-24)
- **If the graphics cannot be started, Synphonos says so** and why.
  (2026-12-24)
- **A computer that freezes or sleeps for a moment is not taken for a lost
  audio device.** (2026-12-24)
- **Muting a stem or moving its level while it plays no longer clicks.** It
  gets there across one buffer, as the main volume does. (2026-12-24)
- **A show named like one of Windows' devices gets a file of its own.** One
  named *NUL* would have been saved nowhere at all. (2026-12-24)
- **The show opened as Synphonos starts says what it brings.** Keys in it that
  work from other apps are named in the status bar, as when a show is opened
  by hand. (2026-12-24)
- **Synphonos no longer loads a library that lies beside it.** Windows looks
  in the program's own folder first, so a file that a web page had left in
  Downloads under the right name would have run inside it; 1.0 and 1.1 do
  this. Now only Windows' own folder counts. (2026-12-24)
- **The sound and the timecode come before everything else on the
  computer.** Windows was running the part of Synphonos that hands over the
  sound like any other program, in 1.0 and 1.1 too, so a computer with too
  much to do could break up the song, and MIDI timecode lost quarter frames
  every time the processor was full: 30 breaks in four seconds in a test. The
  sound and MTC now run in Windows' own class for audio, four seconds of
  every stem are kept ready where it was two, and Windows is asked not to
  slow Synphonos down while it is minimised. With the processor full the same
  test has no gap in the sound and no break in the MTC. (2026-12-24)
- **A stem that is late holds up nothing but itself.** When the drive of one
  stem stopped answering (a USB stick pulled out, a network folder gone, a
  disk going to sleep), every stem fell silent with it, and the timecode
  stood still. Each stem is now read by itself: the others and the timecode
  play on, that one is silent, the status bar names it, and when it is back
  it comes in at the right place. If every stem's drive goes, the timecode
  still runs to the song's end, and the song keeps its length. (2026-12-24)
- **Opening another show no longer stops a song, or spoils the show it
  opens.** Opened while a song played, a show took on the frame rate of the
  one before it, and was saved that way with its start time lost; 1.0 and 1.1
  do this. *Open…*, *New…*, the recent shows and *Restore…* now say *Pause
  first*. (2026-12-24)
- **Changes that could not be saved are not dropped by opening another
  show.** With the drive of the open show gone or full, opening another lost
  them without a word, in 1.0 and 1.1 too. Now it is refused until *Save as…*
  has kept them. (2026-12-24)
- **A power cut just after a save cannot leave an empty show.** The new file
  is on the drive itself before it takes the old one's place. (2026-12-24)
- **After a jump that fails, a stem is silent** instead of playing on from
  where it was before the jump. (2026-12-24)
- **The graphics can fail without stopping the show.** When the graphics
  driver stopped (a reset, an update, or a computer so busy that one frame
  took over a second), a message came up and pressing OK closed Synphonos,
  mid-song. Now the window opens again by itself, where it was, and the
  sound, LTC and MTC play on untouched, and pads and keys that work from
  other apps still do. The status bar says it happened.
  (2026-12-24)
- **Plugging in headphones no longer stops the song.** When Windows changed
  its default output while Synphonos played through *System default*, the
  song stopped as if the device had gone. It plays on where it is, and the
  status bar says how to move it. (2026-12-24)
- **A damaged audio file is refused, whatever is wrong with it.** A file made
  to do harm could close the program, or stop every song from loading until
  the next start. Now that file is named and left out, and the rest play.
  (2026-12-24)
- **A stem shorter than its song is drawn where you hear it.** Its waveform
  was stretched over the whole song, so a 30-second stem in a four-minute
  song looked four minutes long, and nothing on it lined up with the sound;
  1.0 and 1.1 did the same. Now it stops where the stem does, over the
  stems, behind the sequences and in Set BPM. (2026-12-24)
- **The manual has no pink in it on a phone.** In some PDF viewers, on phones
  and in browsers, the foot of the picture that opens each part and chapter
  was bright pink, and a part's title page was pink from the middle down; the
  1.1 manual has the same fault. The fade there is now part of the picture, so
  every viewer shows it the same. (2026-12-24)
- **The names in Timecode Options and Timecode Settings stand level.** The
  ones in a row were up to five pixels apart in height, as in 1.1.
  (2026-12-24)
- **Going to the very end of a song with a shorter stem no longer says
  *cannot seek*.** A jump past where one stem ends now leaves that stem
  silent, as playing past its end always did, where 1.0 and 1.1 stopped to
  say the file could not seek. (2026-12-22)
- **Reset keys is refused while the show is locked.** The 1.1 manual said
  the lock froze it, but a click on it still put every action's keys back
  to the defaults. Now the status bar says *Locked: keys cannot be reset
  while the show is locked*, as it does for every other change to the
  keys. (2026-12-23)
- **A name in a show file cannot hide what is under it.** A show file someone
  sends you could have line breaks, or marks that turn the writing round, in
  the name of a song, a sequence or a mark, and so push a cue command out of
  sight in the Export window. Names are now one line, read the way they are
  written. (2026-12-22)
- **A jump in an ADPCM WAV goes to the right place**, and the first moment
  after a jump in some low-rate MP3s is right too. (2026-12-22)
- **A float WAV with rubbish in it cannot upset the waveform or Detect.**
  Samples that are not numbers at all were made silent for playback only;
  now they are silent everywhere. Detect also listens to no more than the
  first two hours of a stem, so a very long file cannot use up the
  computer's memory. (2026-12-22)
- **A Release cue now turns its sequence off on grandMA3 too.** The console
  has no cue mode that does it: what 1.1 set there only drops tracked
  values, and the sequence stayed on. The timecode now turns it off once the
  cue's fade is done, over the Off time, as grandMA2 does by itself; if the
  next cue comes before the fade is done, the sequence stays on. Export the
  song again to put it right on the console. (2026-12-22)
- **Saving in a folder from someone else cannot touch your other files.** A
  folder or a USB stick could have had a link waiting under the name
  Synphonos saves by, and a save, a restored backup, a cue sheet or an export
  would have written over whatever it led to. Each is now written as a new
  file and put in place whole. (2026-12-24)
- **A show file cannot use up the computer's memory through its export
  settings.** A few megabytes of page numbers would have grown to gigabytes
  when the Export window opened. Every text in a show file has a limit now.
  (2026-12-24)
- **The Play row could slip under the status bar** in the wide window with
  six sequences or more; the sequences now give way and scroll. (2026-12-22)
- Undoing a BPM paste says *Undid BPM paste*, not *bpm paste*. (2026-12-22)
- **Opening a show now also counts its sequences' keys** when it says that
  keys in it work from other apps; it counted only its marks'. A show from a
  newer version says it too. (2026-12-22)
- **Copy diagnostics no longer gives your Windows account's name** in its
  last message, such as the folder of an export; the rest of it already had
  the folder's Windows name (*%USERPROFILE%*) instead. (2026-12-22)
- **Flash and Go- sequences did nothing on grandMA2.** Their events reached
  the console's timecode with no function, because it calls the two *Flash
  Up* and *Go Back*. They fire now, and a Flash goes off at its release. A
  song exported before needs exporting again. With this every function
  (Goto, Go+, Go-, Top, Pause, Temp, Flash, Swop, Toggle, On, Off) has been
  through grandMA2 onPC 3.9.63. (2026-12-20)
- **Exporting to a page grandMA2 did not have left the song silent.** The
  sequences were made but went on no executor, and the timecode arrived with
  events that fired nothing. The macro now makes the page first. A page that
  is already there keeps its name, its executors and whatever is running on
  them. (2026-12-20)
- **Export did not make a sequence again once a song had been exported.**
  The macro left out every cue an earlier export had
  stored and only put the sequence on its executor, so a sequence the
  console no longer had (a new show, or one deleted) was never made. *Put it
  on* its executor in a sequence's menu (*Create sequences* before, which the
  Page tile's menu has for all of them) now stores every cue of the sequence
  again, clearing the
  programmer first whatever the ClearAll tick says, so cues the console
  already holds are left as they are. On grandMA2 and grandMA3. Tried on
  grandMA2 onPC 3.9.63 in a new show: every cue was made, and levels
  already stored in three of them stayed as they were.
  (2026-12-18, tried 2026-12-20, 2026-12-22)
- **Detect put bar 1 a bar late (or the first beat a beat late) on a stem
  that starts right on the beat.** A hit in the first five milliseconds of a
  file was never seen, so a click or kick at 0 s counted as silence, and a
  quiet first hit beside a much louder chorus later was passed over too. The
  first hit now counts, and where the music starts is judged against the
  loudest hit of its first eight beats, not of the whole song. (2026-10-19)
- **Detect put the first beat about 2 ms early.** It counted each 5 ms step
  of the sound from its start instead of its middle. Detect's first beat now
  lands on the beat on average, to a few milliseconds. (2026-10-19)
- **While a song plays, the playhead, the timecode shown and everything you
  mark or go to by it are where the sound is heard.** They ran about 45 ms
  ahead of what comes out of the speakers (the audio buffer and the output
  device's own delay, measured through a virtual cable), while the timecode
  sent to the console was already lined up with the sound. Now the drawn
  playhead, the big and small timecode readouts, a mark added with a key or
  the button (in Show and Program mode), Go to and the next and previous
  mark, the jump and frame-step keys, the marks flashing as they fire, the
  view following the playhead, and Tap and At playhead in Set BPM all take
  the time that is heard. The readout is worked out from the same buffer
  timing the console's timecode uses (shown only in a simulation so far, not
  measured with a real device or console). Pausing, playing again and
  jumping to another place move the playhead smoothly or straight to the new
  place, and never show the old one. A first beat set by tapping along or pressing
  At playhead in time with the music used to come out that much late.
  (2026-10-19)
- **The playhead no longer steps back a few milliseconds when the sound
  hiccups.** A gap in the audio shorter than a frame of the window (about
  16 ms) could make the timecode and playhead show up to the device's delay
  backwards. While a song plays, the position shown now only waits for the
  sound to catch up. A jump or a change of speed still moves it at once.
  (2026-10-19)
- **Songs in .m4a (AAC) files are no longer 23 to 48 ms late.** The encoder's
  lead-in at the start of the file, which the file says to skip, was being
  played as music, so the sound, the waveform, the timecode and Detect all
  ran that much behind other players. The song is also that much shorter now.
  A mark or beat grid set on an .m4a stem before this is that much late and
  needs moving. (2026-10-19)
- **A song no longer fades in over its first few milliseconds after Play or
  a jump.** Every file type (MP3 and the others, not only .m4a) starts a
  little early after a jump, so the sound starts at full level, as the
  waveform and Detect already saw it. In 1.1.0 a jump into the middle of any
  song faded in the same way. (2026-10-19)
- **Changing the frame rate keeps every song's start.** Only the loaded
  song's start was written again at the new rate. A start that did not read
  at the new one (a drop-frame `;` at 30 or 25, say) was ignored when its
  song loaded, so that song played from 00:00:00:00 and fired the wrong cues
  or none. Now every song keeps its start. Where the new rate has no such
  frame, the start moves to the nearest one there is and the status line
  names the song. In 1.0 and 1.1.0 too. (2026-12-22)
- **Removing a song asks first.** The × beside a song in the set list took
  the song out at once, with its stems and marks, and Undo does not bring a
  song back. It now asks, naming the song and saying how many stems and
  marks go with it; a song with nothing in it still goes without asking.
  (2026-12-22)
- **LTC over a stem says so.** Turning LTC on, or moving it, onto a channel
  a stem has as its own takes that channel over, and nothing said so. The
  status line now names the stem, and Settings, Tracks says it for as long
  as it is so. The stem is not moved: give it other channels there. In 1.0
  and 1.1.0 too. (2026-12-22)
- **Marks keep their times when a stem is missing.** With no stem loaded,
  every mark in the lists showed 0:00:00, and with only a short stem loaded
  every mark past its end showed that end, which is also the time an export
  would have given the console. Marks now show, and export, their own times
  whatever is loaded. In 1.1.0 too. (2026-12-22)

### Known issues

- **A show that is missing when Synphonos starts is started afresh, and
  nothing says so.** If the show last open is on a USB stick or a network
  folder that is not there, an empty show opens under the same name. Change
  something in it, plug the stick back in, and the next save writes the
  empty show over the real one. The real one goes into its *Backups* folder
  first, so *Files*, *Restore* brings it back. Until then: if your set list
  is not there at the start, close Synphonos, plug the drive in, and start
  it again. 1.1 does the same. (noted 2026-12-25)
- **The exports have not been tried on a real console,** only on grandMA
  onPC. grandMA2 onPC 3.9.63: every function fires; in a new show the cues
  are made with their names, fades and Off time; and with Synphonos's own
  MTC through loopMIDI a song's cues fired within 15 ms of their times
  (2026-12-20). grandMA3 onPC 2.4.2 and 2.5.1, and 1.2's export again on
  2.4.2 (2026-12-22), with sequences on X-keys too (2026-12-25). Not from a
  USB stick on either. (noted 2026-12-23)
- **Synphonos 1.1 forgets 1.2's own settings when it saves them.** 1.1
  still finds the settings 1.2 moved, but when it saves them (a second
  after any change, and on closing) it leaves out what only 1.2 has: the
  metronome's channels and level, the pre-roll, the MIDI in port, the
  folder for new shows, what to do with stems added to a show in a folder
  of its own, the *Cue list* choice, *Faders at once*, *Leave them* for
  the shows still in the old settings folder (so the offer to move them
  comes back), and *Keep on when Synphonos starts* for Claude (so Claude is
  off at the next start of 1.2). Back in 1.2 these are as they were at
  first, and pads do nothing until the port is chosen again in Settings,
  Keys. Keys and pads for actions are kept. (noted 2026-12-18, the last
  four 2026-12-23)
- **Going between 1.1 and 1.2 asks for the terms each time.** Each version
  keeps only that its own terms were accepted, so 1.1 asks after 1.2 has
  run, and 1.2 after 1.1. Nothing else is lost. (noted 2026-12-18)
- **A MIDI port another program holds has not been tried.** Windows usually
  lets one program at a time open a MIDI port; Synphonos then says in the
  status line that the port could not be opened and that another program
  may be using it. loopMIDI lets two programs read the same port, so this
  could not be made to happen here. (noted 2026-12-18)
- **The cue sheet's Audacity and Resolve files have not been opened in
  Audacity or Resolve,** and the Reaper file has not been tried in a Hog 4
  or an Onyx. Each is written to the layout those programs use; the Reaper
  file was read back by Reaper 7.76 itself. (noted 2026-12-18)
- **Minimised, a loop's turn can come up to a tenth of a second late.** The
  turn is made when the window updates, which is about every 16 ms
  normally and ten times a second while Synphonos is minimised, so a little
  of what follows the loop's end can be heard first. (noted 2026-12-17)
- **A sequence brought back by Undo can share its key.** Delete a sequence
  that has a key, give that key to something else, then Undo the delete: the
  sequence comes back with its key, and both show it. A press does what the
  first does (an action before a sequence, a sequence higher in the list
  before one lower down). Record the key again on the one that should have
  it, or clear it on the other, and it is settled. (noted 2026-12-17)
- **Detect only follows a tempo step that holds for eight bars.** A tempo that
  creeps (a ritardando or accelerando) is drawn as a few steps when it is
  long enough and not at all when it is shorter, a stretch of a few bars at
  another tempo is left out, and a switch to exactly double or half time is
  not taken for a change. Add those by hand with *+ Change at playhead*; a
  song whose tempo moves throughout is left as one section. (noted
  2026-10-19)

- **Detect uses about 600 MB of memory while it listens (measured on a
  three-minute song), and about a quarter of the processor.** The window
  stays responsive and a song playing meanwhile plays on without a break.
  (noted 2026-10-19, the sound tried 2026-12-22)
- **Some files play 5 to 25 ms late: an MP3 with no Xing/LAME header in front
  of it (25 ms), an MP3 inside a WAV (23 to 25 ms), a bare .aac (21 to 23 ms),
  .mp2 (10 to 11 ms) or .ac3/.eac3 (5 to 6 ms).** The encoder's delay is in
  the file's audio and nothing in the file says how long it is, so it cannot
  be taken out. The same sound in an .m4a, .mp4 or .mkv is exact. (noted
  2026-10-19, the others 2026-12-22)
- **Not tried with a real file:** HE-AAC (small internet-radio style .aac and
  .m4a files) and MP1. (noted 2026-12-22)

## 1.1.0 (2026-10-12)

Everything built on top of 1.0.0 since 2026-09-29.

### In short

- **Program mode:** a second mode for placing the marks a lighting console
  fires as cues, in sequences, with a cue table, copy and paste, BPM paste and
  undo.
- **Tempo:** set, tap or detect a song's BPM, see the beat grid, and snap to it.
- **A tidier window:** settings behind a cog, a zoom bar, stems that size one
  by one, and a Files window for the show and the settings.
- **Cue times:** fade, out fade, delays, cue mode (including Release), a
  command and info for each cue, and an Off time for each sequence, typed in
  the cue table or a right-click menu, drawn as dashed lines over the
  sequences, and exported to both consoles.
- **A new look:** a clearer typeface, outlines and thin rules in place of
  filled boxes, a waveform drawn as glowing grains, and the stems running to
  the window's edges.
- **It remembers:** the window's size and place, and whether you were in Show
  or Program.
- **Export to grandMA2 and grandMA3:** Program mode writes a song's marks
  out as a macro and the timecode it imports, for either console. A few
  commands on the console bring them in. On grandMA2 the import works on
  onPC; on grandMA3 everything was tried on onPC 2.4.2 and 2.5.1. Neither has
  been tried on a real console yet (see Known issues).
- **Safer with files from someone else:** a show file can no longer point
  the program at another computer, or put commands on the console that
  nobody at the desk has read, and a damaged audio file can no longer stop
  playback or take the computer's memory.

### Added

#### Program mode

- **Show | Program switch** beside the file line. Show mode runs the show, as
  before. Program mode keeps the readout, the stems and the transport, and
  turns the lower part of the window into sequences, a cue table and editing
  buttons. (2026-09-29)
- **Sequences.** Each one stands for a sequence on the console: the main cue
  list, a strobe button, a confetti button. A sequence has a name, a colour, a
  function (Goto, Go+, Go-, Top, Pause, Temp, Flash, Swop, Toggle, On, Off),
  an executor number on the song's page, a default hold (Temp, Flash and
  Swop) and a stem to draw behind it. Sequences belong to the show, so every
  song has the same ones. A new show starts with *Main cue* (Goto, executor
  1); later ones are *Sequence 2* and so on, as Temp from executor 101 with a
  0.5 s hold. A show holds up to 32 and always keeps at least one. Deleting
  one that has marks asks where they go. (2026-09-29; called sequences in the
  window, not lanes, since 2026-10-03)
- **The Sequences tab** under the transport (Cues | Sequences) edits them in
  rows: colour, name, function, executor, hold, stem, how many marks, delete,
  and *+ Add sequence*. (2026-09-30)
- **Sequence rows under the stems,** in a framed box of their own headed
  SEQUENCES, with a *+ Sequence* button. Click a row to select it: new marks
  go into the selected sequence. The selected row opens to a stem's height
  and is outlined in the accent colour. (2026-09-29; boxed apart from the
  audio 2026-09-30)
- **Every sequence has its stem's waveform dimmed behind its marks,** not only
  the selected one. A small diamond by each stem's name picks the stem behind
  the selected sequence. (2026-09-29; every sequence since 2026-10-04)
- **Sequence rows size one by one:** Alt+scroll over a row, or drag the line
  under it. Past the room they have, they scroll. (2026-09-30)
- **Marks in sequences.** A press is a diamond on the centre line of its row.
  A Temp, Flash or Swop mark also has a hold bar with a handle at the release.
  - Add with M at the playhead, or by double-clicking in a sequence.
  - Click to select; drag a box to select several; Shift and Ctrl extend.
  - Drag a mark to move it, with every other selected mark; drag a release
    handle to change the hold, of every selected mark when the mark is one
    of them (each release moves by as much, never before its press).
  - Clicking empty space in a sequence selects it and moves the playhead
    there.
  - Marks land on timecode frames. Hold Alt to land on whole seconds.

  (2026-09-29; click moves the playhead 2026-09-30; diamonds on the centre
  line and a much fainter line through each mark 2026-10-04; release handles
  of all the selected marks at once 2026-10-09)
- **Cue numbers.** In a Goto sequence every mark is a cue with a number. A
  new one takes the next whole number; one placed between two cues takes a
  number between them (2.5, then 2.25). Numbers never change by themselves
  and can be typed over. Numbering is per song and per sequence, up to
  9999.999. (2026-09-29)
- **Going back to an earlier cue.** Type a cue number the sequence already
  has (3 on the second Pre) and that mark fires the same cue again, instead
  of being a new cue: a second verse can go back to the verse cue. The mark
  takes the cue's name. In the cue table its number has a small return arrow
  after it, and hovering the number says which mark fires the cue first. On
  export the cue is stored once, labelled with the name of its first mark,
  and every mark that uses it fires it. A new mark added beside a repeated
  cue takes the next whole number, so it never lands among the first pass's
  cues. (2026-10-09)
- **The cue table** (the Cues tab) lists the song's marks in time order: cue,
  name, sequence, time and hold. The selected row can be edited in place.
  With several marks selected, a change made there (or in the right-click
  menu, or Large's selected panel) changes every one of them: the name, the
  sequence, the hold, and the time, which moves them all by as much (or none
  of them, if one would leave the song). A cue number changes only its own
  mark. Shift-click selects a range,
  Ctrl-click toggles, double-click goes to the mark. In a narrow window the
  sequence, time and hold columns fold away. (2026-09-29; several at once
  2026-10-09)
- **Times count from the song's start,** as `M:SS:FF`: in a song starting at
  04:00:00:00, a cue at 04:00:14:00 reads `0:14:00`. Typing a time moves the
  mark exactly; a full `HH:MM:SS:FF` is taken as the timecode itself. A time
  typed with units (`1m30s`, `14s5f`) is from the song's start too, unless it
  has hours (`4h0m14s`). (2026-09-30; units 2026-10-09)
- **Right-click a mark** (in a sequence, on a Track view flag or in the
  table) for its name, sequence, cue number, time and hold, with *Go to*,
  *Copy* and *Delete*. (2026-09-30)
- **Copy and paste** (buttons, or Ctrl+C, Ctrl+X, Ctrl+V). The first copied
  mark lands at the playhead in the selected sequence; the rest keep their
  distance from it in time and in sequences. It works from one song to
  another. Pasted cues get fresh numbers. Outlined diamonds show where a
  paste will land before it is made. A paste that would fall off the top or
  bottom sequence, or past the end of the song, is refused and says why.
  (2026-09-29)
- **BPM paste** repeats the copied marks at a tempo: every ¼ beat, ½ beat,
  beat, 2 beats, bar, 2 bars or 4 bars, starting at the playhead or the
  selected mark, for a number of beats, bars or seconds, or up to a chosen
  mark. Each copy is placed from the start, never from the copy before, so
  bar 64 is as exact as bar 1. Copies that would land exactly on a mark
  already there are skipped. It previews before pasting, pastes up to 4000
  copies, and is one undo step. (2026-09-29)
- **Undo and redo** (Ctrl+Z; Ctrl+Y or Ctrl+Shift+Z): 200 steps covering
  marks and sequences, one step per gesture. Typing into one field is one
  step. Show mode's mark edits are covered too. The history is cleared when
  the song changes or the set list is reshaped. Mark keys and the tempo are
  not part of undo. (2026-09-29)
- **Editing keys in Program mode:** Delete removes the selection, Ctrl+← and
  Ctrl+→ nudge it by a frame, Ctrl+Shift+← and Ctrl+Shift+→ by a second, and
  Ctrl+A selects every mark in the selected sequence. They work when no text
  field has focus, and give way to any key assigned in Keys. (2026-09-29)
- **Sequences | Track view.** Track hides the sequence rows and draws the
  marks as flags over the stems, in their sequence's colour, labelled with
  cue number and name. New marks go into the sequence named in *into*.
  (2026-09-30)
- **Snap: Frames | Beats.** On Beats, drags and double-clicks land on the
  nearest beat of the song's tempo. (2026-09-30)
- **Seeing cues fire.** While playing, a mark the playhead passes flashes its
  row in the cue table and the table follows it down; the row the playhead is
  at has a bar at its left. In the Sequences tab the sequence's row flashes
  too, and stays lit while a Temp or Flash is held. Jumping fires nothing.
  (2026-09-30)
- **Three layouts by window width:** Small (under 600 points) puts the
  transport on one row with a ⋯ menu, Medium is the reference, and Large
  (from 1100 points) puts the stems and sequences on the left and the table
  on the right. (2026-09-29)
- **The song's *Starts at* and *Rate*** are in Program mode as well, on the
  row with the Cues | Sequences switch (in the ⋯ menu at Small). (2026-09-30)
- **Pin the selected mark** (Settings, General) shows the selected mark's
  details in a line (Small) or a panel (Large). Off by default. (2026-09-30)
- **The lock in Program mode:** locked, it can be looked at and marks can be
  selected, but nothing can be changed or undone. (2026-09-29)

#### Export to grandMA2

- **Export to MA2…** in Program mode writes the loaded song's marks out for
  a grandMA2 (3.9.60 or later) as two files: a macro, and the timecode it
  imports. Nothing reaches the console until you run the macro there, with
  the three commands the window shows afterwards: delete the macro at that
  number, import the new one, run it. The macro:
  - stores each new cue of a Goto sequence, empty, for you to fill;
  - labels the cues with their marks' names, and each sequence by the
    *Names* pattern (its own name first: *Main cue - Baptised*);
  - puts a sequence on its executor where that is ticked, and sets the
    executor's button to the sequence's function, so a Temp sequence sits on
    a Temp button;
  - deletes the timecode in that pool, imports the new one, names it, and
    gives it its *Info*;
  - gives everything its colour, when *Colours* says to;
  - deletes itself as its last line, unless you keep it.

  The timecode starts at its *Offset* (the song's start, 07:10:00:00 say),
  runs for its *Length*, and has a track for each sequence, aimed at its
  executor, with an event at every mark, counted from the offset. Temp,
  Flash and Swop marks are a press and, a hold later, a release. Exporting
  only writes files, so it works while the show is locked and while it
  plays. (2026-10-06; deleting before importing 2026-10-07; offset, button
  functions, names, colours, info and deleting itself 2026-10-09)
- **The Export window folds into parts:** *Destination*, *Timecode*, *Page*,
  *Sequences*, *Macro*, *Names* and *Colours*. Each is one line saying what
  it is set to, and opens to its settings with a click; the window opens with
  all of them folded, remembers which you opened for as long as Synphonos
  runs, and scrolls when they do not fit. What the export comes to, anything
  stopping it, and *Export* stay in sight underneath. A part with a problem
  shows it on its line in the warning colour. (2026-10-09)
- **Timecode Options** (the gear beside *Timecode*) has everything
  grandMA2's own Timecode Options window has, laid out the same way: *Name*,
  *Slot*, *Length*, *Offset*, *Runs* (Endless Repeat, No Repeat or a number),
  *Switch Off* (Playbacks Off, Keep Playbacks), *Status Call*, *Time Unit*
  (the show's rate, 24, 25 or 30 FPS, 1/100 Seconds), *When Ending* (Stop,
  Pause), *When Stopping* (Do Nothing, Rewind), *AutoStart*, *User Bits* and
  *Info*. *Save to Default* makes them the options of every song not given
  its own, and *Load from Default* brings them back, as on the console; the
  name stays the song's. *Record Mode* is shown but greyed: its place in the
  file is not known, so set it on the console. (2026-10-09)
- **The timecode's slot** can be any of the console's TC slots, *Link
  Selected* or *Intern*. (2026-10-09)
- **Names** sets what things are called on the console, for the whole show:
  a pattern each for the sequences (`{sequence} - {song}` at first, so the
  sequence's own name comes first), the timecode (`{song}`) and the macro
  (`Synphonos {song}`). `{sequence}`, `{song}`, `{show}`, `{number}`,
  `{page}`, `{exec}` and `{function}` are filled in, and each row shows what
  it comes to for the loaded song. *Defaults* puts them back. (2026-10-09)
- **Colours** gives the sequences, the timecode and the macro a colour on the
  console: *Leave* them as they are, *One for all*, or *Each its own*, where
  the sequences can also take each one's own colour from Synphonos. A macro
  that deletes itself keeps no colour. (2026-10-09)
- **The macro deletes itself when it has run,** so the macro pool keeps only
  what you made. Untick *Delete the macro when it has run* (under *Macro*) to
  keep it. (2026-10-09)
- **The numbers are set per song, and kept.** The window has the timecode's
  pool number, *Offset*, *Length* and slot, the executor page, the macro
  number, and for every sequence its number in the console's pool and its
  executor on the page. They are filled in from the song: pool and page from
  its place in the set list, offset and length from the song's start and
  length, sequence numbers from the page (401, 402… on page 4), executors
  from the Sequences tab. Change any of them and it is kept with the song at
  once, exported or not, so a song can be set up ahead. The offset, the
  length and the executors go on following the song and the Sequences tab
  until you give them values of their own. (2026-10-06; executors
  2026-10-07; *Offset* and *Length*, the console's words, 2026-10-09)
- **Name the files.** *Files* sets what a song's two files are called:
  type `baptised` and they are `baptised_macro.xml` and `baptised_tc.xml`,
  and the import commands name them so. Letters, digits, `-` and `_` are
  kept, anything else becomes `_`, and a `.xml` typed on the end is taken
  off. Left empty, the name is made from the show and the song as before
  (`syn_baptised_s01`). It is kept with the song, and two songs cannot share
  a name, since each would replace the other's files. (2026-10-08)
- **Free sequence numbers from one number.** *Numbers from* is where the
  show's sequences start in the console's pool: type 500 and this song's
  sequences take the next numbers no other song of the show holds, in order
  down the list. It is kept for the whole show, so a song set up later starts
  at 500 too and goes round the numbers already given out. *Renumber* gives
  the song its free numbers again. Any one can still be given a number of its
  own on its line. Synphonos only knows the numbers its own songs hold, not
  sequences made on the console by hand. (2026-10-07)
- **Places on the page.** *Places* lists, for the whole show, where on a
  song's page sequences may go: *Faders* for cue lists (Goto sequences), and
  *Buttons* for the rest, typed as `6-10` or `107 108 111`. Down the list,
  each sequence with marks in the song takes the next place of its kind, so
  the fixed controls on the rest of the page are never touched. A sequence
  past the last place is shown as *none* and refused until there is room.
  Left empty, a kind stays on the executors the Sequences tab gives it.
  (2026-10-07)
- **A place on the page for each sequence.** *Exec* on a sequence's line is
  its executor on this song's page. It starts where *Places* (or the
  Sequences tab) puts it; changed here, it is this song's alone, and stays
  when *Places* change. (2026-10-07)
- **Create sequences** ticks *assign* on every sequence being exported at
  once: each is made in the console's pool and put on its executor. A dash
  shows when only some are ticked. (2026-10-07)
- **Tick what goes.** The window lists the sequences, folded, so all their
  numbers are in sight without scrolling. Each line has a tick for the whole
  sequence (a dash when only some of its marks are ticked), how many of its
  marks are ticked, its *Seq* and *Exec* numbers, and *assign*. Click the
  triangle or the name to open a sequence to its marks, each with a tick, its
  cue number, its name and the timecode the console fires it at. *All* and
  *None* tick the lot. A sequence with nothing ticked is left out.
  (2026-10-06; folding and the whole-sequence tick 2026-10-07)
- ***assign*** puts the sequence on its executor when the macro runs. It is
  ticked until an export has done it, and again if you change the sequence
  number, the executor or the page. Untick it when that executor already
  holds the sequence you want fired: a tick you turn off stays off.
  (2026-10-06; kept 2026-10-07)
- **Exporting again keeps your looks.** Synphonos remembers which cues it has
  stored in each sequence. The next export stores only the new ones and
  relabels the rest; every time is updated; a deleted or unticked mark loses
  its event and its cue is left alone. When there is something to store, the
  macro starts with *ClearAll* so the new cues are stored empty: the window
  says so, and a tick turns it off. When there is nothing to store, the
  programmer is not touched. (2026-10-06)
- **Where the files go:** straight into grandMA2 onPC on this PC (every
  installed version is found, newest first), onto a USB drive laid out for a
  console, or into a folder to copy over by hand. The last one used is
  offered first. Afterwards the *Exported* window names the two files and
  the commands to type, with *Copy commands* and *Open folder*. *Copy
  commands* copies them as one line, parted by `;`, so one paste and one
  Enter run them all. From a USB drive the macro goes back to the console's
  own disk when it is done, so the next save of the show does not land on
  the stick. (2026-10-06; one line 2026-10-07)
- **Names on the console** are the marks' and the *Names* patterns', with
  the characters a macro would trip over taken out: quotation
  marks, `$`, `;` and round brackets, which in a macro ask the operator to
  type something. A song called *Tag (Demo)* is labelled *Tag Demo*.
  (2026-10-06)
- **What it refuses, and says why:** a show at 29.97 DF (the console has no
  drop-frame timecode), a Goto mark with no cue number, two sequences given
  the same number or the same executor, a sequence with no place left,
  places that do not read as executors, a timecode that would run past 24
  hours, and a song whose audio is not loaded. Events that fall after the end
  of the timecode are counted in a warning. (2026-10-06; executors and places
  2026-10-07)

#### Export to grandMA3

- **A console switch at the top of the Export window: grandMA2 | grandMA3.**
  The window's title follows it, and the parts underneath are that
  console's, in the same order, changing only where grandMA3 differs. The
  show remembers the console last picked. (2026-10-10)
- **Export for grandMA3** writes the loaded song as two files grandMA3
  imports from its library: a macro, and the timecode it imports. In onPC,
  two commands bring them in: import the macro (it replaces whatever is at
  that number) and run it. The macro, in plain commands only:
  - stores each new cue of a Goto sequence, empty, and labels the cues and
    the sequences as on grandMA2;
  - makes the page first when *Create page* is ticked;
  - puts each sequence on its executor where *assign* is ticked, and sets
    the executor's button to the sequence's function (Go+ for a cue list,
    Temp, Flash, Swap and so on), every time, since grandMA3 keeps an
    executor's old button when a sequence is put on it;
  - imports the timecode, names it, and gives it its colour;
  - gives the sequences, the timecode and the macro their colours as
    Appearances;
  - deletes itself as its last line, unless you keep it.

  The timecode has the song's start as its *Offset TC Slot* and its length
  as its *Duration*, a track aimed at each sequence, and an event at every
  mark counted from the start. A Goto names its cue by number, so a cue
  added in between later (2.5) leaves every other Goto on its own cue. Temp,
  Flash and Swop marks are a press and a release. (2026-10-10)
- **Each console keeps its own numbers for each song,** and its own record
  of which cues it holds, so exporting to one never stops the other from
  storing its cues. The first time a song is opened for grandMA3 it starts
  from its grandMA2 numbers: page, timecode pool, sequences, macro, file name
  and the marks left out. Executors move to grandMA3's numbers: grandMA2's
  fader executors 1-90 become 201-290 (grandMA3's row with faders) and its
  buttons 101-190 stay 101-190; the places move the same way, so *6-10*
  becomes *206-210*. (2026-10-10)
- **Timecode Settings** (the gear beside *Timecode*) has everything
  grandMA3's own Timecode Settings window has, grouped as there: *Time*
  (*Name*, *TC Slot*, *Offset TC Slot*, *Duration*), *Playback* (*Auto
  Start*, *Auto Stop*, *Loop Mode*, *Loop Count*, *Switch Off*, *Assert
  Previous Events*), *Display* (*Time Display Format*, *Frame Readout*),
  *Record* (*Record Go*, *Playback and Record*) and *Other* (*User Bits*,
  *Restart Option*, *Note*). *Save to Default* and *Load from Default* work
  as on grandMA2, with a default of grandMA3's own. The slot can be TCSlot 1
  to 8, *<Selected>* or *<Internal>*. Every setting is written into the
  timecode file. (2026-10-10)
- **Create page** (under *Page*, grandMA3 only) makes the song's page before
  anything is put on it: grandMA3 puts nothing on a page it does not have.
  Making a page that is already there is an error, so it is a tick, off
  until you tick it, and the window warns when a page may be missing. A note
  under *Places* gives grandMA3's executor rows. (2026-10-10)
- **Appearances** (under *Colours*, grandMA3 only): grandMA3 colours objects
  with Appearances, so the macro makes one for each colour, from the number
  set here (901 at first), named *Synphonos* and the colour. A colour keeps
  its Appearance from song to song. (2026-10-10)
- **Where the files go for grandMA3:** onPC on this PC (grandMA3's library,
  which every onPC version installed reads), a USB drive (in
  `grandMA3\gma3_library`), or a folder (a `datapools` folder to copy into a
  console's library). On a USB stick the commands start with `Select Drive
  2` and the macro goes back to drive 1 when it is done. (2026-10-10)

#### Tempo and the beat grid

- **Set BPM,** a button next to Speed that shows the tempo once there is one.
  Type it (20 to 400), tap it (*Tap*, four times or more; while the song
  plays the taps also place the first beat), double or halve it (×2, ÷2), or
  **Detect** it from a stem, which finds the tempo and the first beat. A
  click stem gives an exact answer; on a full mix it is a first guess to
  check. Set where bar 1 starts (*First beat*, or *At playhead*) and the
  beats in a bar. The tempo is saved with the song in the show file.
  (2026-09-30)
- **Beat grid.** Once a song has a tempo, beat and bar lines run through the
  stems and the sequences, with bar numbers along the top. Zooming out drops
  the beats first, then the bars. (2026-09-30)
- **BPM paste opens at the song's tempo,** and gives a song that has none the
  tempo it was pasted at. (2026-09-30)

#### Files

- **The Files window,** behind a folder at the right-hand end of the status
  bar, in both modes. (2026-10-03)
  - **Show:** where its file is, *Open folder* (Explorer, with the file
    picked out), *Change folder…* (moves the show file and carries on working
    there), *New show…*, *Load show…* and *Save as…*.
  - **Recent shows:** the last eight opened, started or saved. Click one to
    load it; × takes it off the list and leaves the file alone. A show whose
    file has gone is greyed out.
  - **Settings:** where `settings.toml` is, *Open folder*, *Change folder…*
    to keep the settings somewhere else (a backed-up folder, say) and *Use
    default* to move them back. The crash log moves with them. If that folder
    is missing at start-up (a drive not plugged in), the default folder is
    used for that run and the status bar says so.
  - Anything that would replace a file already there asks first. While the
    show is locked, *New show…*, *Load show…* and the recent list are greyed
    out; moving the files is not.

#### The window

- **A Settings box,** behind a cog at the right-hand end of the status bar,
  in both modes, with four tabs: Tracks, Output (device, LTC, MTC), Keys and
  General (pause, jump, pin the selected mark). (2026-09-30)
- **A zoom bar** above the stems, in both modes. Its thumb is the part of the
  song in view: drag it to move, drag its ends to zoom, double-click it or
  press ↺ for the whole song. It shows the playhead and, in Program mode, a
  tick for every mark. (2026-09-30)
- **Stems size one by one:** Alt+scroll over a stem, or drag the line under
  it, sizes that stem alone. Past about a quarter of the window the stems
  scroll on their own, and the rest of the window stays put. (2026-09-30)
- **The window reopens where it was closed:** the same size and place, and
  maximised if it was. If the screen it was on is no longer attached, it
  opens on one that is. (2026-10-04)
- **It reopens in the mode it was closed in,** Show or Program. The start-up
  animation still hands over to Show mode's layout first, then switches.
  (2026-10-04)

#### The look

- **A new start-up animation, in the new look.** The dark cracks: one split
  through the middle, then more and faster, light pushing through them in
  shafts, until it breaks and the pieces fly out past you. The diamond, the
  two lines and the circle arrive as before but are drawn in the waveform's
  grains, and they are alive: the grains travel along the gold, heat runs
  through it, it flickers and throws off sparks. The hands are rows of
  points, and each finger moves on its own. Clicking still burns it away
  into the window: the hands fall, the diamond burns from the top, the
  circle opens out. The picture now sits a little smaller, with the name
  above it and *Click to begin* below, and the name has lost its two side
  rules. It is drawn live rather than played from pictures, at the window's
  own size; Appearance's switches for the animation, its intro and the name
  work as before, and it still takes the accent colour. It opens into the
  mode you were last in: closed in Program mode, Program mode is what the
  burn reveals, rather than Show mode appearing first and Program mode
  snapping in after it. (2026-10-06; last mode 2026-10-08)

- **The window is set in a new typeface,** Atkinson Hyperlegible, in place of
  the built-in one: the readout, every label and every number. Its figures
  all have the same width, so a running timecode does not shift from side to
  side. (2026-10-05)
- **The waveform is drawn as fine glowing grains** in place of solid bars:
  packed solid through the loud middle, thinning out towards each peak, with
  a haze of light round it. What has played is gold, burning to ember at the
  edges; what is still to come is ivory. The haze spreads from one stem
  across the next and fades out above and below them. (2026-10-05)
- **Outlines and rules in place of filled boxes.** Buttons are thin outlines.
  Speed, Follow, Vol, Locate, Rate and Starts at are a quiet name and a
  value, outlined only under the pointer or while you type. Switches (Show |
  Program, Frames | Beats, Sequences | Track, Cues | Sequences, the Settings
  tabs) are plain words, the chosen one lit with a diamond before it. Corners
  are square. (2026-10-05)
- **The stems and the sequences run to the window's edges,** with no box
  round them, on a ground that is nearly black. (2026-10-05)
- **Rows of controls sit on the window's centre line** in Show mode and in
  Program mode's Small and Medium windows. (2026-10-05)
- **Show mode's readout grows with the window:** larger in a medium window,
  larger again in a wide one, where the speed, transport, rate and start rows
  also become one line and Show | Program moves to the top right corner.
  (2026-10-05)
- **A time ruler under Show mode's stems:** minutes and seconds along the
  foot, as far apart as the zoom allows. (2026-10-05)
- **Lists are ruled, not striped:** the set list, the Marks list, the cue
  table and the sequence list have a thin line under each row, gold under
  the loaded song, the mark the playhead is at, or the selected row.
  (2026-10-05)
- **The cue table and the Marks list dim what has played,** so they read as
  a running order: rows before the playhead are quieter. (2026-10-05)
- **A wide Program window puts the readout at the top left** with the file
  line beside it. (2026-10-05)

- **Cue times, as in the console's sequence sheet.** Each cue can have its
  own fade, out fade, delay and out delay, a mode (Normal, Assert, X-Assert
  or Release), a command the console runs as the cue fires, and an info
  line. Leave a time empty and the console keeps its own. A cue fired again
  later (a repeat) is the same cue, so it shares its times. In a sequence
  without cue numbers (Temp, Flash and the rest) every press fires the same
  cue, so its times belong to the sequence. Copy and paste carry a cue's
  times. (2026-10-11)
- **An Off time for each sequence:** how long it takes to fade out when it
  goes off, at a release, an Off, or after a Release cue. (2026-10-11)
- **Fade and Out columns in the cue table,** next to Hold, to type a cue's
  fade in and fade out without opening anything. For a Temp, Flash or Swop
  sequence, Out is its Off time, the fade after each release. A time the
  cue takes from its sequence shows greyed. (2026-10-11)
- **More in a mark's right-click menu:** its cue's fade, out fade, delay,
  out delay, mode, command and info, and its sequence's Off time. In the
  lower half of the window the menu opens upwards, and the fields scroll in
  a short window. (2026-10-11)
- **Right-click a sequence** (anywhere in it with no mark under the pointer,
  or its row in the Sequences tab) for its Off time and its cues' times: in
  a Goto sequence they are what each cue has unless it has its own, in any
  other they are its one cue's. The Sequences tab also has an **Off**
  column. (2026-10-11)
- **Fades are drawn in the sequences:** a dashed line rises from each press
  over its fade in (after any delay) and falls over its fade out: after a
  release over the sequence's Off time, after a Release cue's fade, or over a
  cue's own out fade. Set a Temp's press, its release and its Off time and
  see where the light is gone. (2026-10-11)
- **A very faint shadow** under marks, the lines through them, holds,
  releases and fades, in the sequences and over the stems, so a gold mark
  reads over the gold waveform. (2026-10-11)
- **The export sends cue times to both consoles.** grandMA2 gets them as
  `Assign Fade 2 Sequence 701 Cue 2` (and OutFade, Delay, OutDelay), the
  mode, command and info as options of the cue, and the Off time on the
  sequence's executor. grandMA3 gets the cue's CueInFade, CueOutFade,
  CueInDelay, CueOutDelay, Release, Assert, Command and Note, and the Off
  time as the fade of the sequence's OffCue (grandMA3 has no Off time of its
  own; MA's notes on bringing grandMA2 shows over do the same). Only what is
  set is written, so an export of a song with no times is as before. On
  grandMA3 onPC 2.4.2 and 2.5.1 every value was imported and read back,
  first export and again over the same cues. A cue's command goes out only
  when it is ticked in the Export window (the next entry). (2026-10-11;
  commands only when ticked 2026-10-12)
- **Cue commands are listed in the Export window, and go out only when
  ticked.** When the marks being exported have cues with commands, the
  window lists each one in full above its summary (*Main cue · cue 1: Go
  Macro 5*) under a tick, *Write 5 cue commands*. The tick is off every
  time the window opens, and again when you switch console. While it is
  off the export leaves the commands out and sends the cues' times as
  usual. A command is something the console runs each time its cue fires,
  and a show from someone else can carry ones nobody at the desk has read.
  The list shows the first twelve and counts the rest, and scrolls when it
  is long, so the summary and the buttons stay in the window. Looked at in
  the window, and in the files written for both consoles; not run on a
  console. (2026-10-12)

### Changed

- **The manual, *Synphonos - How to use.pdf*, is new for 1.1:** 132 pages in
  place of 33, in the program's new look, with the start-up animation's own
  frames on its cover and at the head of each chapter. It opens with a quick
  start (ten steps to timecode leaving the computer) and a tour of the
  window; then chapters by task for running a show and for programming a
  console; then reference: every window, control, key, limit and range, the
  show and settings files, the command line, timecode itself, both console
  exports from end to end, and what each line of the macro does; then
  troubleshooting by what you see, known issues, questions and answers, a
  glossary and an index. Page numbers are the PDF's own, so a number from
  the contents or the index can be typed into a reader's page box, and the
  PDF has bookmarks. Every picture is taken from the running program. It
  says plainly, chapter by chapter and in one table, what has not been tried
  on a real console. It was brought up to the changes of 2026-10-12, and
  every picture taken again from the program that ships: a stem whose file
  is missing and *Look again*, the files a show may not name, cue commands
  and the tick that lets them out, *Store every cue again*, the limits on a
  show file and on sample rates, what the diagnostics hold, the terms
  being asked once more, and how to get Synphonos's MTC into grandMA3 onPC
  on the same PC. (2026-10-11, 2026-10-12)
- **The download is `Synphonos-1.1.0-windows-x64.zip`:** one folder,
  *Synphonos 1.1.0*, holding the program, the manual and the licence. It is
  20 MB, where 1.0's was 16 MB: the manual is four times as long. A
  SHA-256 checksum is made with it (in a file of the zip's name ending
  `.sha256`), to publish beside the link so a download can be checked. The program in it is built from the exact
  dependencies recorded with the source, and nothing in it names the
  machine it was built on. (2026-10-12)
- **Export to MA2… is now Export…,** and opens on the console last picked,
  with the switch at the top of the window. (2026-10-10)
- **Show mode's lower area holds the set list and the marks only.** Tracks,
  Outputs, Keys, *Pause returns to play start* and *Jump* moved into the
  Settings box behind the cog. (2026-09-30)
- **The *Reset view* button is gone;** the zoom bar's ↺, or a double-click on
  the bar, shows the whole song. (2026-09-30)
- ***Offset* is now *Starts at*.** Same setting: the song's timecode at its
  first sample. (2026-09-30)
- **Marks in Show mode are diamonds in the middle of each stem's waveform,**
  one per stem, not a single diamond at the top edge. The play-start flag
  stays at the top. (2026-10-04)
- **Marks in Show mode no longer carry their names along the foot of the
  stems;** the names are in the Marks list. (2026-10-01)
- **Show mode's marks and Program mode's marks are separate.** Show mode has
  its own (name, time and a key, for finding your way round while the show
  runs); Program mode has the marks in sequences. Neither mode shows the
  other's. Keys that go to a mark belong to Show marks only. (2026-10-01)
- **Appearance → Waveform sets every stem's height at once,** and clears any
  stems sized on their own. (2026-09-30)
- **The show line's *New* is *New…*** and asks where the new show goes first.
  (2026-10-03)
- **The show opened at start-up joins the recent list,** so shows from before
  the list existed appear in it as they are used. (2026-10-04)
- **The status bar says *Play*, *Pause* or *Stop*** with a diamond before
  it, and *Play* is gold, not green. Gold is what is live; green, rose and
  red stay for the audio, MTC and key indicators. (2026-10-05)
- **Appearance → Glow also sets the waveform's haze,** from none to twice as
  strong. A dense, loud song fills its stem with haze; this is where to turn
  it down. (2026-10-05)
- **Every Appearance preset has a deeper ground.** A look saved on a preset's
  old ground moves to the new one the first time 1.1 opens it; a ground you
  picked yourself is left alone. (2026-10-05)
- **Marks are larger and ringed,** in the stems and the sequences: each
  diamond has a thin ring of the ground round it, so it stands clear of the
  waveform behind it. (2026-10-05)
- **A sequence's waveform is as strong as the stems' own,** no longer
  dimmed, and the open sequence sits between two gold lines instead of in a
  gold box. The *SEQUENCES* bar is a plain row: *Sequences*, its hint and
  *+ Sequence*. (2026-10-05)
- **The beat grid is fainter,** and its bar lines are as thin as its beat
  lines, only brighter. (2026-10-05)
- **The row you select in the cue table still holds its fields,** but they
  look like the row: gold, and outlined only under the pointer. (2026-10-05)

- **The Sequences tab names executors on the page set in the Export
  window,** not always the song's place in the set list, and says when the
  loaded song has a sequence on an executor of its own. (2026-10-06,
  2026-10-07)
- **Timecodes can be typed with units:** `7h10m`, `7h 10m 5s 12f`, `90m`,
  `30f`; a number after the last unit is the next one down (`7h10` is
  07:10:00:00). It works in every timecode field (*Starts at*, the set list,
  *Locate*, the Export window's *Offset* and *Length*) and turns into
  `HH:MM:SS:FF` when you press Enter or leave the field. `07:10:00:00` works
  as before. (2026-10-09)
- **Copy diagnostics no longer spells out your Windows account's name.**
  The settings file's path is written from `%APPDATA%` on, as
  `%APPDATA%\tcgen\config\settings.toml`. Settings moved to a folder
  outside your user folder are still written in full, and the audio device
  and MIDI port are named as before: read it before you post it.
  (2026-10-12)
- **Opening a show says what it brings with it.** If stems were left out
  (see Fixed), the status bar says how many, at start-up too. If *Ticked
  keys work from other apps* is on and the show's marks have keys ticked
  to work from other apps, *Open…* and the recent list say how many: while
  that show is open those keys are taken from every other program.
  (2026-10-12)
- **The licence, terms and privacy notice are version 1.1, and you are
  asked to accept them once more.** The terms themselves are as they were.
  The privacy notice now lists every file this version writes: the show's
  sequences, cues and export record, the export files, the note left behind
  when the settings are moved, and the two files that can appear beside a
  show while it is saved or when it cannot be read. It also says that a
  show or audio kept on a network drive is read over your network, as by
  any program. The first time 1.1 opens after 1.0, the terms window comes
  up headed *The terms have changed*, with what is different said first.
  From now on it is shown once for each version of the terms, and the
  settings keep which version was accepted. (2026-10-12)

### Fixed

- **A stem that could not be opened was forgotten by the show.** When a song
  loaded and one of its stems was missing or could not be read, the show
  kept only the stems that did open and was saved a second later: the other
  stem's path, level and output channels were gone from the show file, and
  putting the audio back did not bring it back. Opening a show on the backup
  laptop before its audio was copied across, or with the audio drive on
  another letter, was enough. The show now keeps such a stem, in its place
  among the others, with its level, mute and channels, and looks for it
  again every time the song is loaded. **Settings, Tracks** lists it under
  the ones that loaded, in rose, as *not found* (rest the pointer on the
  name for where it was looked for), with **Look again**, which loads the
  song again once the file is back, and × to take it out of the show for
  good. The set list counts it: *3 stems, 1 not found*. The status bar
  says *Cannot load …* and the reason, then *It stays in the show*.
  *Load…* still replaces all of a song's stems, missing ones too; a file
  added for the first time that cannot be played is still not added. Seen
  in the window, and in the show file it saved. This was in 1.0 as well.
  (found 2026-10-11, fixed 2026-10-12)
- **An export that never reached the console still counted as stored.**
  Synphonos notes a sequence's cues as stored when it writes the files, not
  when the macro runs: it cannot see the console. If the macro stopped on an
  error, or was never run, the next export of that song only relabelled
  those cues and never stored them. Once a song has been exported, the
  Export window's **Macro** part has a tick, *Store every cue again*. With
  it ticked, the export stores every cue the sequence should hold and puts
  every sequence back on its executor (each *assign* tick comes back on,
  unless you took it off yourself), as the first export did. The macro
  always clears the programmer first while it is ticked, so a cue the
  console already has is left as it is, with the look stored in it, and the
  tick is safe when you do not know how far the macro got. It is for one
  export: it is off again afterwards, and whenever the window opens. The
  Exported window says where to find it. Looked at in the window, and
  tested in the files for both consoles; not run on a console. (found
  2026-10-07, fixed 2026-10-12)
- **The Marks list in Show mode showed only the first five or six letters
  of a mark's name.** The name's field came out much narrower than it was
  meant to be, so *Verse one, quietly* read *Verse*. It has its full width
  now. (found 2026-10-11, fixed 2026-10-12)
- **Closing Synphonos could leave it running with no window.** If the audio
  was being read from a drive that had stopped answering (a network drive
  that had stalled), closing the window waited for that read for ever: the
  window went, and the program stayed, holding the sound card and the MIDI
  port until it was ended in Task Manager. It now waits two seconds and
  then closes regardless. Not seen happening; from reading the code. This
  was in 1.0 as well. (2026-10-12)
- **Moving a show, or the settings, into the folder it was already in under
  another name deleted the file.** *Change folder…* writes the file in the
  new place and then removes the old one. One folder reached by two names
  (a share by its name and by its address) was not seen as the same place,
  so the file just written was the one removed. The show stayed in memory
  and came back at the next change; the settings came back at the next
  save. Both are now written again at once. (2026-10-12)
- **The Files window stalled when a recent show was on a drive that had
  gone.** The list asked the disk about every show on every frame, and a
  show on an unreachable share made each answer take seconds. It now asks
  once for each show when the window opens. Playback and timecode were
  never affected. (2026-10-12)
- **The Timecode Options window said more had been tried on a console than
  had.** Its note now reads *Only the slot and AutoStart have been imported
  on grandMA2 onPC so far; none of them on a console*, which is what the
  record under Known issues says. (2026-10-12)
- **A missing stem of the loaded song was named twice** in the status bar
  at start-up. (2026-10-12)
- **A show file could make the computer sign in to another computer.** A
  stem's path in a show file was believed as written. One that named a
  server (`\\server\share\band.wav`) made Windows sign in to that server
  as the show opened, before anything was played, which hands the server
  your user name and a hash of your password. One that named a device
  (`COM3`, `NUL`) was opened as if it were audio, and could stop anything
  loading again until a restart. A stem is now opened only from a drive
  letter, or from a network share when the show file itself is kept on
  that same share, and never from a device; the path kept relative to the
  show may climb two folders at most, which is all Synphonos writes. Such
  stems are left out before the disk is asked anything, and the status bar
  says so: *2 stems were left out: this show names files on another
  computer or on a device…* (rest the pointer on it for the whole
  message). A share mapped to a drive letter works as before. What
  changes for your own shows: audio added from `\\server\share\…` to a
  show kept on this computer is left out the next time the show opens, so
  map the share to a drive letter, or keep the show on the share. This is
  in 1.0 as well. (2026-10-12)
- **One bad sample in an audio file could stop playback and timecode.** A
  float WAV holding a sample that is not a number (a plug-in blowing up
  during a bounce is enough), played at a sample rate other than the audio
  device's or at a speed other than 100%, ended the part of the program
  that feeds the audio: playback ran dry, and LTC and MTC with it, until
  Synphonos was restarted. Such a sample is now played as silence, and
  nothing is let through louder than 12 dB over full scale. This is in
  1.0 as well. (2026-10-12)
- **A tiny audio file could take all the computer's memory.** A file whose
  header gave an absurd sample rate (1 Hz, or hundreds of megahertz) made
  Synphonos ask for tens of gigabytes as it loaded, and again at every
  start while the show named it. A file whose sample rate is outside 8,000
  to 768,000 Hz is now refused, and the status bar says *Cannot load …:
  its sample rate is given as 1 Hz: only 8000 to 768000 Hz can be played*.
  This is in 1.0 as well. (2026-10-12)
- **A long crash log could stop Synphonos starting, without a word.** Once
  `crash.log` passed 256 KB it was cut in half at start-up. If the cut
  fell inside an accented character (in a file name, or a Windows message
  that is not in English), the program closed at once, every time, until
  the log was deleted. This is in 1.0 as well. (2026-10-12)
- **Opening a 1.1 show in Synphonos 1.0 stripped it.** 1.0 read the file
  without complaint and, within about a second, saved it back without the
  sequences, cue numbers, holds and tempo. A show saved by 1.1 now begins
  with a line 1.0 cannot read, so 1.0 says the file *is not a readable show
  file* and leaves it exactly as it was, both when it starts on that show
  and from *Open…*. It carries on with an empty show (at start-up) or the
  show it already had (from *Open…*). Rest the pointer on the message in
  1.0 and the whole of it appears, with the line *This show needs Synphonos
  1.1 or later*. Proven with 1.0's own code on copies of real shows; not
  yet seen in 1.0's window. (found 2026-10-03, fixed 2026-10-11)
- **An exported timecode came in 7 hours late, with its end as its length.**
  The file counted every event from 00:00:00:00 and gave the timecode's end
  as its length, so onPC showed a song starting at 07:10:00:00 as 7:15:00
  long with no offset, and every cue 7 h 10 min too late. The timecode's
  *Offset* is now the song's start and its *Length* the length set in the
  window, and the events count from the offset: exactly what fixing it by
  hand on onPC gave (offset 07:10:00:00, length 5:00, every cue moved back
  by 7 h 10 min). Not yet re-imported on a console. (2026-10-09)
- **Temp sequences came up as Flash on the console.** The timecode's events
  were Temp all along (the show onPC saved after the import holds them as
  Temp, the same as Temp presses recorded on the console), but the
  executor's button was left as the console made it. The macro now sets each
  button sequence's executor to its function (Temp, Flash, Swop, Toggle,
  On, Off, Go+, Go-, Top, Pause): on executors it puts a sequence on, and on
  those an earlier export put one on, so exporting again mends Temp buttons
  already on the console. A sequence on an executor you placed yourself
  (*assign* unticked) is not touched. Not yet tried on a console.
  (2026-10-09)
- **An exported macro arrived on the console empty.** The first export
  tried on onPC made a macro with no name and no lines. The commands and the
  files now follow the console's own help and files:
  - an import names its file without `.xml`;
  - nothing asks an import to overwrite, which it cannot do: the macro and
    the timecode at the destination are deleted first;
  - the object in each file is at index 0, as in every file known to import;
  - the files start with a byte-order mark, as the console's own do.

  Not yet confirmed on the console. (2026-10-07)
- **In the Sequences tab, each row's × sat a little further right than the
  one above,** and a long waveform name ran over the Marks count at Medium.
  Every row now has the same width, and the name is cut to its column.
  (2026-10-11)
- **A new show could overwrite the unsaved default show.** *New* pointed the
  empty show at the default file and saved over it. It now asks for a file of
  its own, and the show you were in stays saved where it was. (2026-10-03)
- **At 480 wide, the file line ran past the window's right edge** and
  stretched the stems wider than the window. The position and sample rate now
  move into the file name's hover text when there is no room. (2026-09-29)

### Show files and compatibility

- **1.1 saves shows in a new format (format 2), which Synphonos 1.0 cannot
  open.** A show saved by 1.0 opens in 1.1 as it was: its marks stay Show
  mode's marks, its Program mode starts empty with one sequence (*Main cue*),
  and it is saved as format 2 from then on. Once 1.1 has saved it, 1.0
  refuses it: keep a copy of the 1.0 file for any machine still on 1.0.
  (2026-09-29; marks kept as Show marks since 2026-10-01; closed to 1.0
  since 2026-10-11)
- **Synphonos 1.0 refuses a 1.1 show and leaves the file alone,** where it
  used to strip it (see the first entry under Fixed). The file now begins
  `version = "This show needs Synphonos 1.1 or later"`, where 1.0 looks for
  a number. (2026-10-11)
- **A show saved by a 1.1 build from before 2026-10-11 is protected the first
  time 1.1 opens it.** Nothing has to be done: about a second after it
  opens, the show is saved again with the new first line, and nothing else
  in it changes. Until 1.1 has opened it, 1.0 can still strip it.
  (2026-10-11)
- **After 1.0 has refused a show, 1.1 opens it as before.** 1.0 leaves the
  settings both versions share pointing at a spare file beside the show
  (`<name>.synshow.recovered`). 1.1 goes back to the show itself, unless
  something was saved in the spare from 1.0. (2026-10-11)
- **1.1 never saves over a show from a newer version.** It opens and runs the
  show, says *Changes are not being saved* in the status bar, and leaves the
  file untouched. *Save as…* to a new file is still allowed. (2026-09-29)
- **Update every machine before sharing a 1.1 show.** A machine still on 1.0,
  the backup rig included, will say the show is not readable and run without
  it. (2026-10-11)
- **A show file has limits.** A file over 16 MB is not opened as a show: it
  is left alone, as any unreadable show is. A song keeps at most 20,000
  marks of each kind, and a name, a command or an info line is cut to 256
  characters. All are far past any real show; they stop a damaged or
  deliberately huge file from freezing the program at every start.
  (2026-10-12)

### Known issues

- **A stem left out for naming another computer is not kept by the show.**
  A stem the show may not open (see Fixed: a path on another computer, or
  a device) is left out as the show is read, and the show is saved without
  it. A stem that is merely missing is kept (see Fixed). If the files are
  yours, add them again with *Add…*. (2026-10-12)
- **Running Synphonos 1.0 beside 1.1 can still lose what 1.0 does not know
  about.** Neither of these is a matter of 1.0 reading a show, so the new
  first line does not stop them:
  - 1.0 saves the settings both versions share with only what it knows. 1.1's
    recent shows, the window's size and place, Show or Program, each stem's
    and sequence's height, the pinned selected mark and the last export
    destination go back to how they start.
  - *New* in 1.0 starts its empty show in the default show's file and saves
    over it, whichever version saved it (the fault fixed in 1.1 on
    2026-10-03). A show saved under a name of its own with *Save as…* is out
    of its reach.

  (found 2026-10-11)
- **Export to grandMA2 is only partly checked on a console.** The files
  follow a real console export, the style sheet onPC ships for timecode
  files and onPC's own text, and their contents are tested. The first try on
  onPC 3.9.63 (2026-10-06) left an empty macro: the import command named its
  file with `.xml` and the macro inside asked the import to overwrite,
  neither of which the console's help for Import allows. With both changed
  (see Fixed), the import works on onPC 3.9.63 (2026-10-07). The second
  try showed the timecode's offset and length were wrong, and Temp
  sequences on Flash buttons (both fixed, 2026-10-09). Still to check:
  - the macro runs to its end without an error in the command line, and
    deletes itself;
  - events sit at the right timecode at your frame rate (times are written
    in 30ths of a second, which is how the console counts them at 24, 25 and
    30 fps alike), counted from the offset;
  - a Goto event fires the cue it names, also after a cue has been added
    between two others (2.5);
  - a Temp, Flash or Swop mark presses and releases its executor, and the
    button is the sequence's function;
  - the Timecode Options other than the slot and AutoStart (Runs, Switch
    Off, Status Call, Time Unit, When Ending, When Stopping, User Bits): the
    file uses the names onPC's own program has for them, but no console has
    read them yet. Only what differs from the console's default is written;
  - colours (Appearance) and Info;
  - a track aimed at an executor with nothing on it is kept (the *on 4.1*
    tick puts an empty sequence there in case it is not).

  (2026-10-06; import working 2026-10-07; list brought up to date
  2026-10-09)
- **Export to grandMA3 has been tried on onPC, not on a console.** Every
  command the macro uses, the files, and playback were checked on grandMA3
  onPC 2.4.2 and 2.5.1 (2026-10-10): the macro runs to its end with every
  line accepted and deletes itself; sequences, cues, labels, pages, buttons,
  Appearances and the timecode's settings arrive as set; and played from a
  timecode slot, every Goto fires its own cue and every Temp, Flash and Swap
  presses and releases at its time after the offset. Still to try:
  - on a real console, and from a USB stick (drive 2 is the first stick on
    onPC and most consoles: *List Drive* shows them);
  - grandMA3 2.5 was tried as a copy unpacked from MA's installer, not an
    installed one;
  - the files aim at the *Default* data pool, the one a new show uses; a
    show working in another data pool is not covered;
  - whatever is at the Appearance numbers is given Synphonos's colours.

  With Synphonos's own MTC arriving it has now been tried, on onPC 2.4.2
  through a loopMIDI port (2026-10-12): the slot followed Synphonos, the
  imported timecode started by itself, every Goto fired its own cue,
  every press and release fired, each within two frames of its time, and
  the playbacks went off when Synphonos paused. The cue at the very start of
  the song fired five frames in. onPC took no MIDI from the PC until its
  *MIDI from wing* setting was switched off: the manual says how. Still
  untried that way: onPC 2.5.1, and timecode arriving as LTC.

  (2026-10-10; MTC 2026-10-12)
- **Cue times on grandMA2 are untried on a console and on onPC.** On the
  day they were built grandMA2 onPC would not take typed commands, so the
  lines follow MA's own help and macros (`Assign Fade 3 Cue 2`, `Store Cue 3
  OutFade 4`, `Assign Cue 1 /info=…`, `Assign Executor … /OffTime=…`, the
  `cue_mode` option). Least certain: `/cue_mode=normal`, which takes a cue
  back from Release or Assert (the help lists the other modes, not Normal).
  grandMA3's were all tried on onPC. Still untried on 2026-10-12: grandMA2
  onPC took typed text as a new name for whatever was selected, not as a
  command, so nothing was run on it. (2026-10-11, 2026-10-12)
- **On grandMA2 the Off time needs the sequence on its executor:** it is the
  executor's setting there, so a sequence the export does not put on an
  executor (assign unticked, and not put there by an earlier export) keeps
  the console's Off time. (2026-10-11)
- **Not offered: Trig and Trig time, MIB, Snap, grandMA2's Break and X-Break
  modes, and the other sequence options** (tracking, wrap around, restart,
  protect, priority). A Follow or Time trigger would fight the timecode,
  which fires every cue itself; Break has no grandMA3 equivalent; the rest
  can be added the same way if they are wanted. (2026-10-11)
- **A Temp, Flash or Swop mark cannot have times of its own:** every press
  of such a sequence fires its one cue, so the times are the sequence's. Put
  presses that need other times in a sequence of their own. (2026-10-11)
- **An older 1.1 build drops cue times and Off times** when it saves a show
  that has them, as 1.0 drops sequences (above). (2026-10-11)
- **Record Mode cannot be exported.** The Timecode Options window shows it
  greyed: the timecode file's place for it is not known. Set it on the
  console. (2026-10-09)
- **Seeking to the very end of a song that has a shorter stem** shows "cannot
  seek". This is in 1.0 as well. (noted 2026-09-30)

### Not in this release yet

- **Sending to a console over the network, and exporting every song at
  once,** are not built. (2026-10-06; grandMA3 export built 2026-10-10)
- **Code signing** is still outstanding from 1.0. Until the program is
  signed, the checksum published with the download is the way to tell it
  is the real one. (2026-10-12)
- **Windows DLLs the program loads by name while it runs** (the graphics
  ones) are still looked for beside the exe first. Keep the program in a
  folder of its own. The cure can stop a graphics driver finding its own
  files, and needs trying on more machines than one before it ships.
  (2026-10-12)

## 1.0.0 (2026-09-20)

The first public release: `Synphonos-1.0.0-windows-x64.zip`.

Plays up to eight stems as one song and sends SMPTE timecode locked to the
playback position, as LTC audio and as MTC over MIDI. Set lists and show
files (`.synshow`) that travel to a backup machine, marks with keys, keys
that work from other programs, the show lock, playback speed, waveform zoom
and follow, an adjustable look, the start-up animation, and the licence and
privacy notice. The manual that ships with it, *Synphonos - How to use.pdf*,
describes all of it.
