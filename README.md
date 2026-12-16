# IG Carousel Studio

Build Instagram carousel frames in the browser, then export numbered PNG images and MP4 videos.
Use at [https://kwtzaugust.github.io/ig-carousel-studio/](https://kwtzaugust.github.io/ig-carousel-studio/).
For offline/local use, download the `index.html` file and open it with any browser on your device.

## What can I do?

- Add frames from six layouts:
  - **Full** — a full-frame photo
  - **2-Stack** — top and bottom photos
  - **3-Stack** — top, middle, and bottom photos
  - **Pic in Pic** — background with an adjustable foreground overlay
  - **Pano** — one wide panorama sliced into two frames
  - **Color** — a blank matte frame
- Drop or select photos and videos inside slots.
- Pan, zoom, replace, clear, or center-fit each photo or video.
- Rotate media by entering a degree, dragging the Rotate slider, or using **+90°**.
- Scrub video slots and set trim-in and trim-out points in the video editor bar.
- Play a focused video slot with audio in Editing; playback stops when focus changes.
- Resize and style Pic in Pic foreground boxes, including aspect-ratio lock, shadow, and border.
- Switch, duplicate, move, or delete frame blocks.
- Choose **Editing** (the default), **Organise**, or **Preview**; click the selected **Preview** button again to return to the previously active mode.
- Move or swap media across slots with **Organise**.
- Use **Preview** for a clean, non-editable strip with zero inter-frame gap; videos loop silently while still images remain static. Drag to pan and zoom to fit or inspect the full sequence.
- See the full frame sequence in the floating minimap and drag its viewport to scroll quickly.
- Adjust **Canvas Zoom** to see more of the composition while keeping a consistent frame gap; configure the gap in **Settings → Inter-Frame Gap**.
- Undo and redo edits with the toolbar buttons or keyboard shortcuts.
- Use **Guide** for a step-by-step introduction to layouts, frame ordering, image placement, rotation, Organise, and export.
- Choose 4:5, 3:4, or 9:16 frames, 1× or 2× resolution, matte gaps, colors, and borders.
- Export image-only frames as PNG and frames containing video as MP4, in a numbered ZIP or a gallery with individual download links.

Photos and videos stay in the browser and are not uploaded. Video decoding uses the browser's available codecs, so support for HEVC and camera-specific formats varies by browser and operating system. H.264 MP4/MOV are broadly supported; some ProRes, RAW, and other specialized camera recordings may not play.

Video exports include slot positioning, scale, and rotation, use the selected output dimensions, and are recorded as H.264 MP4 when the browser supports MP4 encoding. Export duration is the longest trim range in the frame; shorter videos loop to fill it. Any source audio is mixed into the export, but Preview mode is silent. Video export runs in real time, so long trims take correspondingly longer to render.

## Recommended workflow

1. Add the layouts you need with **+ Add Frame**.
2. Drag frame badges or use the frame arrows to set the sequence; duplicate or switch layouts when a block is close to what you need.
3. Select slots and add photos or videos. Drag to pan, scroll or pinch to zoom, and use **Center Fit** to reset media.
4. Use the active-slot **Rotate** control for angled crops, or **+90°** for quick quarter turns.
5. Use **Organise** to move or swap completed media placements between slots.
6. Select a video to play it with audio, scrub, and set trim points in the video editor bar. Use **Preview** to check the silent looping strip.
7. Open **Settings** and **Export** to choose output options and download.

## Tips

- **Drag** a frame card to reorder it.
- **Drag** the floating minimap viewport to move across the frame sequence; use its arrow keys for precise navigation.
- **Drag** inside media to pan; use the mouse wheel or trackpad to zoom.
- **Double-click** media to recenter and reset zoom.
- Select media, then use **Rotate** for exact degrees or **+90°** for a quarter turn.
- Use **Center Fit** in the active-slot inspector to reset position, zoom, and rotation.
- In **Pic in Pic**, use **Box** controls to resize the foreground and toggle aspect ratio lock, shadow, or border.
- Use **Undo** / **Redo** or **⌘Z** / **⌘⇧Z** (Mac), **Ctrl+Z** / **Ctrl+Y** (Windows/Linux) to step through edits.
- Use **Settings** for output format, resolution, matte color, slot gaps, and inter-frame spacing.
- At smaller canvas zoom levels, less-used frame toolbar controls move into the **More frame settings** menu above the frame.
- Pano automatically exports as two numbered frames; video panoramas export as two synchronized, cropped MP4s.
