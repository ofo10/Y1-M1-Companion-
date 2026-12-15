
# Y1-M1-Companion-
Unofficial Android companion app for the YI M1 mirrorless camera: remote shooting, photo and video import, RAW developing and film looks. The official app is gone, so this replaces it.
<img width="1600" height="2918" alt="image" src="https://github.com/user-attachments/assets/0b60e269-fc85-43f3-abe2-229619548018" />

## Features

### 📷 Connect
- **One-tap connection** — finds the camera, wakes it over Bluetooth and joins its Wi-Fi automatically
- **Camera status** — battery, shots left and the attached lens at a glance
- **Clock sync** — copies your phone's date and time to the camera on every connect

### 🎛️ Remote Shooting
- **Live view** — see what the camera sees, with tap-to-focus, a grid and a live histogram
- **Full exposure control** — ISO, aperture, shutter speed, EV, mode, white balance, colour style and more
- **Shooting presets** — one tap sets everything; edit them or save your own
- **Photo and video modes** — switch the shutter between photos and recording, just like a phone camera
- **Manual focus nudges** — fine-tune focus from your phone *(experimental)*
- **Self-timer, time-lapse and exposure bracketing**
- **Hardware shutter** — use your phone's volume keys or a Bluetooth clicker

### 🎬 Video
- **Remote recording** with a live REC timer
- **Formats** — 4K 30p, 2K, 1080p 60/30/24 and 720p, including formats missing from the camera's own menus
- **240 fps slow motion** — a hidden camera mode for ~8× slow motion straight off the card
- **Stabilisation, sound, mic level and noise reduction** controls

### ⬇️ Import
- **Wireless import** of JPG, DNG (RAW) and video files
- **Select by day**, select new, or pick individual photos
- **Safe deleting** — warns you before deleting anything that isn't on your phone yet
- Photos save to **Pictures/YI_M1**, videos to **Movies/YI_M1**

### 📍 Location
- **Add a place to photos** — search, pick a recent place, or use where you are now
- **Nearby results first**, with distances
- **Batch tagging** for saved photos and while importing
- **Map preview** with a pin in each photo's info
- **Automatic geotagging** *(optional, off by default)*

### 🎨 Editing
- **Film-style looks** with intensity and film grain
- **Light** — exposure, contrast, highlights, shadows, fade and a tone curve
- **Color** — temperature, tint, white-point picker, saturation, skin-tone protection, an 8-colour mixer and split toning
- **Effects and detail** — vignette, halation, clarity and sharpening
- **Crop and straighten** with common aspect ratios
- **Undo and redo**, and your originals are never changed

### 🖼️ RAW Developing
- **Develop DNG files** right on your phone
- **Accurate colour** — an optional colour profile measured for the M1
- **Indoor colour matching** — adjusts colour to the light each photo was taken under
- **Noise reduction** — luminance and colour, set automatically from ISO
- **Highlight recovery**

### ℹ️ Photo Info
- **Shooting details** — ISO, aperture, shutter, EV, lens, date and size
- **Colour histogram** with blown-out and crushed-black warnings

## Known Limitations

### 🚧 Not Yet Supported
- **Video previews before import** — camera videos show a placeholder until saved to your phone
- **Location on videos** — places can only be added to photos
- **Master Guide (C mode) templates** — reading and sending templates isn't supported yet
- **Film looks on the camera itself** — the camera only offers its five built-in colour styles; looks are applied in the app
- **Compressed DNG files** — only uncompressed DNGs (what the M1 writes) can be developed


### ⚠️ Camera Limits
- **One connection at a time** — the camera only talks to one phone or app at once
- **Live view slows to ~7 fps while recording** — this is normal
- **4K is cropped** and limited to about 8½ minutes per clip(Camera limit not app)
- **No in-body stabilisation** — the M1 has no IBIS

### ❌ Not Planned
- **Firmware modifications** — community testing has bricked cameras, so this app never changes the camera's firmware
- **iOS version** — Android only

### 📱 Requirements
- **Android 10 or newer**
- A **YI M1** camera (only tested on firmware 3.x)

## Acknowledgements

This app wouldn't exist without the people who reverse-engineered the YI M1 first. Thank you!

- **[bullbin/xiaoyi_m1_re_liveview](https://github.com/bullbin/xiaoyi_m1_re_liveview)** — the Bluetooth pairing, Wi-Fi protocol and live-view work this app is built on *(MIT License)*
- **[echeetah/yi-m1-monitor](https://github.com/echeetah/yi-m1-monitor)** — video recording, video formats, slow motion, audio and manual-focus commands, tested on real hardware *(MIT License)*
- **[zeroa234/XIAOYI_M1](https://github.com/zeroa234/XIAOYI_M1)** — firmware research, including the command-table findings that keep this app from sending unsafe commands
- **[protyposis/yi-mirrorless-firmware-tools](https://github.com/protyposis/yi-mirrorless-firmware-tools)** — the original firmware unpacking research

### Services and Data
- **Maps** © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the Open Database License
- **Place search** by OpenStreetMap Nominatim and [Photon](https://photon.komoot.io) by komoot
- **M1 colour profile** measured from [DPReview](https://www.dpreview.com/reviews/2024166182/yi-m1)'s published studio sample images

### Disclaimer
This is an **unofficial** project, not affiliated with or endorsed by YI Technology or Xiaoyi. "YI" and "M1" are trademarks of their respective owners. Use at your own risk.
