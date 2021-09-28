## General Concepts

### Units

- **Tick:** Smallest possible unit of time. 192 ticks per beat. The length of a tick changes based on tempo.
- **Pitch:** Measured in semitones. Note pitches range 10 octaves (120 notes) from C-0 to B-9. C-5 is "middle C."
- **Volume:** In dB. Special value -inf is supported for muting.
- **Velocity:** 0 to 1, follows a rough exponential curve.

## Song

A complete self-contained music file.

**Properties:**
- Global volume

**Contains:**
- Samples
- Tracks
- Sections

## Sample

A single audio waveform used to generate sound for Notes. Each track behaves independently as a separate sampler.

**Properties:**
- Name: first two characters are used to abbreviate for events
- Color
- Waveform, sample rate, channels
- Interpolation mode (Smooth, Crunchy)
- Loop mode (Once, Forward, Ping-pong): Once plays only the loop section once. The other modes play from the beginning and loop forever.
- Loop start, loop end
- Volume
- Tuning (transpose + finetune)
- New Note Action (Stop, Fade, Continue): Continue is not available if sample loops
- Fade out rate

## Track

A channel for playing Notes. One note can be playing at a time per track. New notes interrupt the previous note.

**Properties:**
- Volume
- Panning
- Mute
- Other ideas... (TODO)
  - Convolver
  - Compressor
  - Track groups / sends

## Section

Divides song into parts. Each section contains a sequence of events per track, and can be resized without affecting future sections. Resets beat count and applies optional settings.

**Properties:**
- Length (ticks)
- Events for each track
- Next section: section to play after this, usually next in the sequence but can also loop/skip/stop
- Optional:
  - Title
  - Tempo (BPM)
  - Meter (beats per bar): for highlighting bar lines

## Event

A point in time in a track. Performs an action on the current note playing in the track. Events with no data are automatically deleted.

**Properties:**
- Time (ticks)
- Sample: if given, restart note. Empty to continue previous.
- Pitch (empty to keep previous)
- Velocity (empty to keep previous)
- Special:
  - Fade out: use sample fade setting
  - Slide: Glide/fade to next event.
  - Other ideas... (TODO)
    - Auto glide
    - Vibrato (also vibrato + fade out)
