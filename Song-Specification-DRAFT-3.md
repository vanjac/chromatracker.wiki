## General Concepts

### Units

- **Tick:** Smallest possible unit of time. 192 ticks per beat. The length of a tick changes based on tempo.
- **Pitch:** Measured in semitones. Note pitches range 10 octaves (120 notes) from C-0 to B-9. C-5 is "middle C."

## Song

A complete self-contained music file.

**Properties:**
- Master volume
- Page loop start, end: when the end page is complete, loop back to start page

**Contains:**
- Samples
- Tracks
- Pages

## Sample

A single audio waveform used to generate sound for Notes. Each note/track behaves independently as a separate instance of the sampler.

**Properties:**
- ID: any two capital letters or digits for identifying the sample
- Color
- Waveform, sample rate, channels
- Loop mode (Once, Forward, Ping-pong): Once plays only the loop section once. The other modes play from the beginning and loop forever.
- Loop start, loop end
- Volume
- Panning
- Transpose
- Finetune
- Filter
    - Filter type: Off/Lowpass/Highpass/Bandpass/...
    - Frequency
    - Resonance
- LFO
    - Target: Off / Volume / Panning / Pitch / Filter Freq
    - Rate, depth (rate is scaled by tempo)
    - Sync: Note/Track/Random
- Random Delay: applies to Note start only
- Control target: Volume / Panning / Pitch / Filter Freq / LFO depth. The target parameter is disabled (except Volume/Pitch which modulate existing parameters), and is not reset to a default value on Note start.
- Glide response (scaled by tempo)
- Fade in response: applies to increasing Control, including Note start (from zero). If control target is Panning or Pitch, there is only one fade response parameter, and it doesn't apply to Note start.
- Fade out response: applies to decreasing Control.

## Track

A channel for playing Notes. Each track has its own set of Patterns for triggering events, and can select one pattern to play at a time.

One note can be playing at a time per track. New notes interrupt the previous note.

**Properties:**
- Mute

**Contains:**
- Patterns

## Pattern

A sequence of Events. One event can play at a time.

**Contains:**
- Events

## Event

A point in time in a pattern. Performs an action on the current note playing in the track. Events with no data are automatically deleted.

**Properties:**
- Time (ticks)
- Sample ID: if given, restart note. Empty to continue previous.
- Pitch: set the pitch of the note or the target of a glide (if no sample). Empty to keep previous.
- Control: 0-100, set / fade the control parameter. Empty to keep previous value of target parameter.
- Slide on/off: instant set pitch/control if given, and glide/fade to next event, instead of using response settings.

### Special Events

These are represented with a special Sample ID, and have no other data.
- Note cut: stop the currently playing note
- Loop: marks the end of the pattern; pattern loops past this point. No events allowed after loop.

## Page

A section of a song. Selects a pattern for each track to play. Patterns repeat for the length of the page and are cut short at the end.

Pages are arranged in order to build a song.

**Properties:**
- Length (ticks)
- Pattern selections for each track.
- Playback properties: optional, use previous if not set
    - Tempo (BPM)
    - Meter: time signature (beats per bar), for highlighting bar lines.
