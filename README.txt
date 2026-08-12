V7 — FIX LIVE CAMERA PREVIEW

Activity 2 camera now:
- requests rear camera with explicit resolution
- waits for loaded metadata
- calls video.play()
- displays camera dimensions/status
- mirrors video frames to a canvas fallback
- shows clearer camera errors

Activity 1 and AR remain unchanged.

TEST ONLY:
1. Open Activity 2.
2. Press BUKA KAMERA.
3. Live image must be visible.
4. Do not test AI until the image is visible.
