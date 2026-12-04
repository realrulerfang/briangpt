NEURAL FORM — website package

Files:
- index.html — main page
- head.glb — supplied head geometry, Meshopt-compressed; unused embedded PBR textures removed because the page renders the head as a cyan hologram
- audio/akira-yamaoka-no-one-loves-you.mp3
- audio/jesper-kyd-fast-ambience.mp3

Keep this folder structure when uploading to GitHub Pages.
Open the site through a local/web server (not file://) so the GLB can load.
The head model is local. The brain model remains loaded from the same CDN asset URL
that was already referenced by the supplied index (4)/(6) HTML files.
Three.js and its Meshopt decoder are loaded from jsDelivr, so internet access is required.

Music starts only after pressing PLAY because browsers normally block autoplay with sound.
The track selector switches between both supplied MP3s; the volume slider controls playback volume.

Controls:
- Drag: rotate
- Mouse wheel: zoom
- Double click: reset view
- Shift + drag: roll the view
