## General Concepts

### Units

- **Tick:** Smallest possible unit of time. 192 ticks per quarter note. The length of a tick changes based on tempo.
- **Pitch:** Measured in semitones. Note pitches range 10 octaves (120 notes) from C-0 to B-9. C-5 is "middle C."

## Song

A complete self-contained music file.

**Properties:**
- Master volume

**Contains:**
- Instruments
- Tracks
- Pages

## Instrument

Generates audio for Notes. Each note behaves independently as a separate instance of the instrument.

Instruments use a set of Samples to generate audio.

**Properties:**
- ID: any two capital letters or digits for identifying the instrument
- Name
- Color
- New Note Action (Off, Cut, Continue): action when a Note is interrupted by another note in the track.
- Sample overlap: Mix, Random
- Random delay: applies to Note On/Off, but not Cut or other events
- Volume
    - Global volume
    - ADSR
    - Random variation: a random variation value is chosen when the note starts and persists throughout the note (with events, etc.)
- Panning
    - Global panning
    - Random variation
    - Pitch pan separation, center pitch
- Pitch
    - Random variation
    - Glide rate (scaled by tempo)
- Filter
    - Filter type
    - Cutoff
    - Resonance
    - Cutoff ADSR
    - Cutoff random variation
    - Cutoff velocity scaling
- LFO target: volume/panning/pitch/cutoff
- LFO rate, depth (rate is scaled by tempo)
- LFO sweep

**Contains:**
- Samples

## Sample

A single audio waveform used to generate sound for an Instrument. Can respond to Note On/Off events by playing/looping sections.

**Properties:**
- Waveform, format, sample rate
- Playback mode (Once, Loop, Sustain Loop): Once plays only the loop section once (with ping-pong if enabled). Loop plays from the beginning and loops forever. Sustain Loop plays and loops until note off, then completes the sample.
- Loop:
    - Loop type (Forward, Ping-pong)
    - Start location, End location
    - Auto cross fade: fade at the loop point to mask cuts
- Volume
- Panning
- Transpose (or base note)
- Either: finetune (cents), or beat sync (beats)
- Key range start/end: the sample will only play for pitches inside this range. This is used to build key maps of different samples in the instrument. Ranges can overlap (see instrument Sample Overlap setting).

## Track

A channel for playing Notes. Each track has its own set of Patterns for triggering events, and can select one pattern to play at a time.

During playback the track maintains a set of currently playing Notes. These include at most one note being held, and others that have been released but not ended yet. Note Events operate on the most recent note, even if it was released.

**Properties:**
- Mute

**Contains:**
- Patterns

## Pattern

A sequence of Events. One event can play at a time.

**Properties:**
- ID
- Length (ticks)

**Contains:**
- Events

## Event

An event performs an action on the most recent note playing in the track, at a specific time in the pattern. Events have data organized into columns. Events with no data have no effect and are automatically deleted.

**Properties:**
- Time (ticks)
- Data columns: Instrument, Pitch, Velocity


### Instrument column

2 characters. Controls the playback of the note. Possible values:

- Instrument ID: Note On. Start a note with the specified instrument. If a note was previously playing, trigger the New Note Action. Must specify pitch and velocity.
- (empty): If pitch is specified, start glide to new pitch. Set velocity if specified.
- `==`: Note Off. Note can still be controlled by velocity change and glide until new note starts. If pitch is specified, start glide.
- `//`: Note Cut. Note ends and cannot be resumed. Can be used before or after Off. No pitch or velocity.

### Pitch column

3 characters. Sets the pitch of the note, or the target of a glide. First character is note letter `A` to `G`, second character is `#` or `-`, third character is note octave `0` to `9`. Column can also be empty.

### Velocity column

2 characters. Sets the velocity of the note. Velocity values range from 0 to 100. Column can also be empty.

## Page

A section of a song. Selects a pattern for each track to play. Patterns repeat for the length of the page and are cut short at the end.

Pages are arranged in order to build a song.

**Properties:**
- Length (ticks)
- Pattern selections for each track.
- Comment. Appears above the page.
- Playback properties: optional, use previous if not set
    - Tempo (BPM)
    - Swing: duration, amount
    - Meter: time signature (beats per bar), for highlighting bar lines.
