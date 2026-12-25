# Optimisation plan (for later)

Written 2026-12-25. Measured on an Apple M4 Pro with a 120 Hz screen.

## Where things stand

- [PR #2](https://github.com/M-Akram-H/Suit/pull/2) has the first changes: playback redraws
  only when a frame is due, and the idle Manim helper sleeps. Until it is merged, `main`
  does not have them. Start from them.
- While a looping slide is presented, painting frames seems to be where most of the CPU
  goes. This has not been profiled.

## To do

1. **Don't repaint identical frames.** During a `Wait`, or any still moment, frames are the
   same, but each is painted and uploaded again because only frame numbers are compared
   (`Cached::get` in `crates/ui/src/canvas.rs`). A frame is a list of shape ids
   (`Clip::frames` in `crates/render/src/lib.rs`), so comparing two is cheap.
2. **Cache shapes that don't move.** A grid or axes behind a moving graph is painted in
   every frame. More work than 1, and the drawing order has to be kept.
3. **Profile the painter.** `Raster::draw` starts up to 8 threads for every frame. See in
   Instruments whether a reused pool, or fewer threads, would use less power.
4. **Pause background recording in Low Power Mode.** Play may then have to wait.
5. **Release build settings.** Try `lto = "thin"` and `codegen-units = 1` in `Cargo.toml`.

## Order

Do 1 and 5 first, measured separately: a slide with pauses for 1, a looping slide for 5.
Then 3, before deciding on 2. 4 stands on its own.

## Already tried

- **Apple's hardware encoder (VideoToolbox) for website export:** slower. About 235 frames a
  second at 1080p however many videos at once, against about 925 for `libx264`; export took
  2 to 2.5 times as long. It also keeps frames back, so one encoder cannot be shared.
