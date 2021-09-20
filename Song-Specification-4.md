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
- Pages + Separators

## Sample

A single audio waveform used to generate sound for Notes. Each track behaves independently as a separate sampler.

**Properties:**
- ID: any two capital letters or digits for identifying the sample
- Color
- Waveform, sample rate, channels
- Interpolation mode (Smooth, Crunchy)
- Loop mode (Once, Forward, Ping-pong): Once plays only the loop section once. The other modes play from the beginning and loop forever.
- Loop start, loop end
- Volume
- Transpose
- Finetune
- Special
  - Fade out rate

## Track

A channel for playing Notes. One note can be playing at a time per track. New notes interrupt the previous note.

**Properties:**
- Volume
- Panning
- Mute

## Page

A section of a song. Contains a sequence of events per track.

**Properties:**
- Length (ticks)
- Events for each track

## Separator

Can be inserted between pages to divide the song into parts. All songs start with a separator.

**Properties:**
- Title
- Tempo (BPM, optional)
- Meter (optional): time signature (beats per bar), for highlighting bar lines

## Event

A point in time in a pattern. Performs an action on the current note playing in the track. Events with no data are automatically deleted.

**Properties:**
- Time (ticks)
- Sample ID: if given, restart note. Empty to continue previous.
- Pitch: Empty to keep previous.
- Volume: 0-100. Empty to keep previous.
- Special:
  - Fade out: use sample fade setting
  - Slide: Glide/fade to next event.
  - Other ideas... (TODO)
    - Auto glide
    - Vibrato (also vibrato + fade out)
