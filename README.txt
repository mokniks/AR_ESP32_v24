V6 — CAMERA FIX FOR ACTIVITY 2 RFID

Only activity-2-rfid.html camera handling was changed.
Activity 1, AR, marker, and RFID wiring target are unchanged.

Camera checks:
- HTTPS / secure context
- getUserMedia support
- explicit video.play()
- clearer error messages for permission, missing camera, camera in use, security

Target remains:
GPIO5 -> SDA/SS
GPIO18 -> SCK
GPIO23 -> MOSI
GPIO19 -> MISO
GPIO27 -> RST
3.3V -> 3.3V
GND -> GND

Test camera first. Do not test AI until the live camera image appears.
