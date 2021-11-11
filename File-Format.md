General:
- Little endian
- Strings are UTF-8 with leading 2B for length and no null terminator
- Any data past the end of any structure is considered reserved and could be used by future versions.

Units:
- **Frame:** 1 sample for each channel of audio
- See [[Song Specification]] for other units

## File Header
- `0x00` `4B` Magic `CHTR`
- `0x04` `2B` Written with version
- `0x06` `2B` Compatible with version
- `0x08` `2B` Num object types
- `0x0A` `2B` RESERVED
- `0x0C` For each object type:
    - `+0x00` `1B` Object type ID (see below for type IDs)
    - `+0x01` `1B` RESERVED
    - `+0x02` `2B` Num objects
- For each object (sum of object counts for each type)
    - `4B` Object offset in file (0 for none)
- END

## Objects

### Song (ID 0)
There should be a maximum of one song per file.
- `+0x00` `Float` Volume
- `+0x04` END

### Sample (ID 1)
- `String` Name
- *(after name...)*
- `+0x00` `3B` Color (RGB)
- `+0x03` `1B` Flags
    - Bits 0-1: Interpolation mode (0=Smooth, 1=Crunchy)
    - Bits 2-3: Loop mode (0=Once, 1=Forward, 2=PingPong)
    - Bits 4-5: New Note Action (0=Stop, 1=Fade, 2=Continue)
    - Bits 6-7: RESERVED
- `+0x04` `4B` Frame rate
- `+0x08` `4B` Loop start frame (inclusive)
- `+0x0C` `4B` Loop end frame (exclusive)
- `+0x10` `Float` Volume
- `+0x14` `Float` Tuning (in semitones. 0 means frame rate is middle C)
- `+0x18` `Float` Fade out (in velocity units per tick)
- `+0x1C` END

### Wave (ID 2)
One wave per sample, in order.
- `+0x00` `4B` Num frames
- `+0x04` `2B` Num channels
- `+0x06` `1B` Format
    - 0 = Uncompressed float
- `+0x07` `1B` RESERVED
- `+0x08` For each channel
    - Data... (depends on format)
- END

### Track (ID 3)
- `+0x00` `Float` Volume
- `+0x04` `Float` Panning (-1 = left, 0 = center, 1 = right)
- `+0x08` `1B` Flags
    - Bit 0: Mute
    - Bits 1-7: RESERVED
- `+0x09` END

### Section (ID 4)
- `String` Title
- *(after title...)*
- `+0x00` `4B` Length (ticks)
- `+0x04` `2B` Tempo (BPM, -1 = none)
- `+0x06` `2B` Meter (beats per bar, -1 = none)
- `+0x08` `2B` Next section num (-1 = none)
- `+0x0A` END

### Events (ID 5)
One Events object per Section, in order.
- For each track:
    - `4B` Num events
    - For each event:
        - `+0x00` `4B` Time
        - `+0x04` `2B` Sample num (-1 = none)
        - `+0x06` `1B` Pitch (-1 = none)
        - `+0x07` `1B` Special
            - 0 = None
            - 1 = Fade out
            - 2 = Slide
        - `+0x08` `Float` Velocity (-1 = none)
- END
