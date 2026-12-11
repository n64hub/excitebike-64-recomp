# runtime-patches

This game's own changes to the submodules, applied on top of N64Recomp-browser's patches, in order of name, by
`apply.cmake` here when `CMakeLists.txt` configures and when `tools/build_n64recomp.sh` runs. A new change is a new file
per submodule, `<submodule>-<n>-<what>.patch`, numbered after that submodule's highest, with a line here.

- `rt64-0001-frame-dump-shown-shape.patch`: `RT64_FRAME_DUMP` writes each frame at the shape it is shown, its target's
  columns averaged by its pixel's shape on the TV (rt64-web's `VI::pixelAspect()`), so a dump of the race in a 4:3
  window is 4:3 as the window is, not 2.13:1.
- `rt64-0002-original-present-slots.patch`: at Refresh Rate Original each present waits for a slot a game frame after the
  last one's (`PresentQueue::waitForOriginalSlot()`), not only for its frame to be drawn, so a frame drawn a few ms
  sooner or later than the one before stays on the screen as long. On Windows each slot sits in the middle of a
  refresh as DWM times them, and a frame drawn late moves the slots after it rather than being followed by a short one
  (#112, at 120 Hz: 33-103 frames of a race's first 25 s held 42 ms beside 25, 5-12 now).
