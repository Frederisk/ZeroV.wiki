# Offset Timing

This page describes every offset currently involved in ZeroV's gameplay timing:

- `TrackInfo.FileOffset`
- `ZeroVSetting.GlobalSoundOffset`
- the beat-grid origin used by `OffsetScreen`
- how chart timestamps are transformed before rendering and judgement

The most important rule is:

> Unless explicitly stated otherwise, a positive offset moves chart events
> later in real time. A negative offset moves them earlier.

## Timeline Terminology

The code uses several related but distinct timelines:

| Timeline | Meaning |
| --- | --- |
| Audio content time | The position of audio content inside the music file. |
| Track clock | `Track.CurrentTime`, the playback clock used by gameplay. |
| Chart timestamp | A `Time` or `StartTime` stored in the `ZeroVMap.xml` file. |
| Gameplay event time | A chart timestamp after `FileOffset` and `GlobalSoundOffset` have been applied. |
| Beat-grid time | `OffsetScreen`'s phase calculation used for calibration. |

Gameplay uses `Track.CurrentTime` as the reference clock. Chart events are
scheduled and judged against that clock.

## Runtime Event Formula

Let:

```text
n = chart timestamp from ZeroVMap.xml, in milliseconds
F = TrackInfo.FileOffset, in milliseconds
G = ZeroVSetting.GlobalSoundOffset, in milliseconds
```

The gameplay target time is:

```text
T(n) = n + F + G
```

This is implemented in
[`GameplayScreen.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Screens/Gameplay/GameplayScreen.cs):

```csharp
Double globalSoundOffset = configManager.Get<Double>(ZeroVSetting.GlobalSoundOffset);
Double fileOffset = this.TrackInfo.FileOffset.TotalMilliseconds;

// Both values use the same convention: positive moves every chart event later.
beatmap.ApplyOffset(fileOffset + globalSoundOffset);
```

`Beatmap.ApplyOffset()` applies the same delta to:

- every orbit keyframe time;
- every particle's start time;
- every particle's end time.

It does not change durations, because both endpoints of a duration receive the
same delta.

The offset is applied once when the gameplay screen loads. Each gameplay load
constructs the beatmap again, so entering gameplay or retrying does not
accumulate offsets on a previously modified beatmap.

## FileOffset

`FileOffset` is a **signed chart-time correction**. It is not the raw position
of the audio track in an external editor.

Definition:

```text
FileOffset > 0  => move every chart event later
FileOffset < 0  => move every chart event earlier
FileOffset = 0  => leave chart timestamps unchanged
```

The XML field is stored as a signed `TimeSpan` string, for example:

```xml
<FileOffset>-00:00:00.491</FileOffset>
```

At runtime it is converted to milliseconds:

```text
F = TimeSpan.Parse(FileOffset).TotalMilliseconds
```

The important consequence is that `FileOffset` should contain the correction,
not the audio placement that caused the correction to be necessary.

## Authoring Workflow and Audio Placement

Suppose a beatmap author imports a song into an audio editor and records notes
on the editor timeline.

Let:

```text
P = audio placement relative to the editor timeline
```

Use this sign convention for `P`:

```text
P > 0  => the audio track was moved right / later in the editor
P < 0  => the audio track was moved left / earlier in the editor
```

If the audio starts at `P` and a note is intended to occur `a` milliseconds
after the beginning of the audio, the note is recorded in the editor at:

```text
editor note time = P + a
```

To recover the desired gameplay time `a`, `FileOffset` must be:

```text
FileOffset = -P
```

The runtime formula then produces:

```text
T = (P + a) + (-P)
  = a
```

### Example: Audio Moved Right

An author adds 300 ms of silence before the song:

```text
audio placement P = +300 ms
```

A beat that should occur 1000 ms into the song is recorded at 1300 ms on the
editor timeline.

Use:

```text
FileOffset = -300 ms
```

Gameplay target:

```text
1300 + (-300) = 1000 ms
```

### Example: Audio Moved Left

An author removes 200 ms from the beginning of the audio:

```text
audio placement P = -200 ms
```

Use:

```text
FileOffset = +200 ms
```

A beat recorded at 800 ms on the editor timeline becomes:

```text
800 + 200 = 1000 ms
```

### Example: No Relative Shift

If both the audio and all notes were moved together by the same amount, their
relative timing did not change. Do not add a second correction merely because
the editor timeline moved.

If no chart correction is needed:

```text
FileOffset = 0
```

## GlobalSoundOffset

`GlobalSoundOffset` is a user-level chart-event delay used to calibrate
gameplay on a device.

```text
GlobalSoundOffset > 0 => gameplay chart events are delayed
GlobalSoundOffset < 0 => gameplay chart events are advanced
```

It uses the same direction as `FileOffset`, so the two values can be added:

```text
total chart delay = FileOffset + GlobalSoundOffset
```

Do not use `GlobalSoundOffset` to correct mistakes in an individual beatmap.
Beatmap-specific timing belongs in `FileOffset`.

Conversely, do not use `FileOffset` to compensate for one player's audio output
latency. Device calibration belongs in `GlobalSoundOffset`.

`GlobalSoundOffset` changes the timing of chart events relative to
`Track.CurrentTime`. It does not move the audio stream itself.

## Judgement Timing

The particle judgement code compares the target time against the current clock:

```text
judgement offset = target time - current time
```

Positive values mean the input occurred early. Negative values mean the input
occurred late.

There is no additional offset inversion in judgement. It sees the same target
time that was produced by `Beatmap.ApplyOffset()`.

## Rendering and Animation

Orbit keyframes and particles use the same offset-adjusted timeline.

For particles, falling begins before the target time:

```text
fall start = particle start time - ParticleFallingTime
```

Because the chart offset moves the particle start and end by the same amount,
the particle's internal animation duration and shape do not change. The entire
event simply appears earlier or later.

Orbit keyframes also move by the same amount. This keeps orbit movement,
particle arrival, and judgement targets on a single timeline.

### Value-Type Keyframe Warning

`OrbitSource.KeyFrame` is a struct. Mutating a foreach iteration variable or a
temporary returned by a collection property only changes a copy.

Incorrect:

```csharp
foreach (KeyFrame keyFrame in this.KeyFrames) {
    keyFrame.ApplyOffset(offset);
}
```

The `List<T>` indexer returns a copy as well. The corrected pattern reads,
mutates, and writes the value back:

```csharp
for (Int32 i = 0; i < this.KeyFrames.Count; i++) {
    KeyFrame keyFrame = this.KeyFrames[i];
    keyFrame.ApplyOffset(offset);
    this.KeyFrames[i] = keyFrame;
}
```

Without the write-back, Notes move but orbit keyframes do not.

## OffsetScreen and Beat-Grid Phase

`OffsetScreen` displays a moving indicator against a 128 BPM beat grid.

Let:

```text
C = offsetBeatTrack.CurrentTime
G = GlobalSoundOffset
B = first_beat_time
```

The calibration time used for phase is:

```text
calibration time = C - G - B
```

The apparent reversal is intentional. For the first beat to cross the centre:

```text
C - G - B = 0
C = B + G
```

Therefore a positive `G` makes the visual beat cross the centre later. This is
consistent with positive offsets delaying gameplay chart events.

`first_beat_time` is the first beat used as the beat-grid origin. It does not
have to be zero. Songs can contain an intro, pickup, or gradual entrance before
the first beat used by the calibration grid.

## OffsetScreen Calibration Direction

Use this simple rule while calibrating:

```text
visual beats appear too early relative to the heard beat
    => increase GlobalSoundOffset

visual beats appear too late relative to the heard beat
    => decrease GlobalSoundOffset
```

The displayed indicator can jump because of modulo wrapping at beat-grid
boundaries. Judge the direction by when it reaches the centre, not by the
indicator's immediate horizontal jump after changing the value.

The current screen is a manual calibration tool. It stores the adjusted
`GlobalSoundOffset`, but it does not automatically average taps or calculate a
latency value.

## What Is Not Currently Supported

The schema contains only a track-level `FileOffset`.

There is no active per-map timing offset. `MapInfo.MapOffset` and the XML
`MapOffset` attribute are commented out in the current implementation.

If a per-map offset is introduced later, it should follow the same convention:

```text
T(n) = n + FileOffset + MapOffset + GlobalSoundOffset
```

All three values should be treated as event-time corrections unless their
documented semantics are deliberately changed.

## Common Mistakes

### Inverting FileOffset Twice

Do not write:

```csharp
beatmap.ApplyOffset(-fileOffset + globalSoundOffset);
```

when `FileOffset` already stores a signed chart correction.

### Using FileOffset for Device Calibration

Use `GlobalSoundOffset` for device calibration. Keep beatmap-specific timing
in `FileOffset` so other players do not need to repair the beatmap manually.

### Treating Audio Placement as FileOffset

If `P` is the audio's position in an editor timeline:

```text
FileOffset = -P
```

Do not copy `P` directly into `FileOffset`.

### Assuming Songs Start on a Beat

Set `first_beat_time` to the actual beat-grid origin. An intro does not need to
be treated as a delayed start of the file.

### Forgetting to Write Back Struct Keyframes

Offsets applied to `KeyFrame` must be written back to the collection. Otherwise
Notes and orbit animation become desynchronized.

## Invariants to Preserve

1. Positive `FileOffset` and `GlobalSoundOffset` delay chart events.
2. A duration remains unchanged when its start and end receive the same offset.
3. `OffsetScreen` and gameplay must use the same positive direction.
4. `FileOffset` is applied once per gameplay load.
5. `FileOffset = -audio placement` when the editor places audio at `P`.
6. Orbit keyframes and particles must receive the same chart offset.
7. Calibration values must not be mixed with beatmap-authored corrections.

## Related Code and Tests

- [`TrackInfo.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Objects/TrackInfo.cs)
- [`ZeroVSetting.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Configs/ZeroVSetting.cs)
- [`GameplayScreen.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Screens/Gameplay/GameplayScreen.cs)
- [`OffsetScreen.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Screens/Preference/OffsetScreen.cs)
- [`Beatmap.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Objects/Beatmap.cs)
- [`OrbitSource.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Elements/Orbits/OrbitSource.cs)
- [`ParticleBase.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game/Elements/Particles/ParticleBase.cs)
- [`TestBeatmapOffsets.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game.Tests/Objects/TestBeatmapOffsets.cs)

Run the regression tests with:

```bash
dotnet test ZeroV.Game.Tests/ZeroV.Game.Tests.csproj
```
