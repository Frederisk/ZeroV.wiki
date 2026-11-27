# ZeroV Wiki

This wiki documents implementation details that are useful to ZeroV contributors,
beatmap authors, and maintainers.

## Timing and offsets

The timing model is documented in [Offset Timing](Offset-Timing).

It covers:

- the sign convention for `FileOffset` and `GlobalSoundOffset`;
- how chart events reach gameplay and judgement;
- how `OffsetScreen` calculates beat-grid phase;
- how to convert an audio-track movement in an external editor into `FileOffset`;
- common mistakes involving negative offsets, intros, and repeated application.

When changing offset-related code, start with the invariants in the timing page
and keep the regression tests in
[`TestBeatmapOffsets.cs`](https://github.com/Frederisk/ZeroV/blob/main/ZeroV.Game.Tests/Objects/TestBeatmapOffsets.cs)
passing.
