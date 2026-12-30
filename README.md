# Pride face maker

Turn any picture into a pride watch face for 466 x 466 round Xiaomi watches. It shows the time, heart rate, battery and steps, and saves a `.bin` file you can install with AstroBox.

It is one HTML file. It works offline, and your pictures stay in your browser.

> **Tested on one Xiaomi Watch S5 41mm.** Other models are untested. This is an unofficial project, not made or approved by Xiaomi. Use it at your own risk.

## Use it

1. Open the website link for this project. You can also download `index.html` and open it in Chrome.
2. Choose a picture, then drag, zoom, rotate or lighten it.
3. Pick the rim, the stats background and border, and the text colour.
4. Tap **Save watch face** to get a `.bin` file.
5. In AstroBox, connect your watch, add the `.bin` as a local file and install it.

If the watch refuses the file, change **Thumbnail size** to 466 and save a new one.

## What you need

- A round Xiaomi watch with a 466 x 466 screen
- [AstroBox](https://github.com/AstralSightStudios/AstroBox-NG), connected to your watch
- Your watch's AuthKey, if AstroBox asks for it. Treat it like a password and never post it in an issue.

## Known limits

- There is no always-on display design.
- The file format is unofficial, so a watch update could stop it working.

## Credits

- File format notes: [vela-band-facekit](https://github.com/aadct/vela-band-facekit) and [watchface-designer](https://github.com/calinhoria/watchface-designer)
- Fonts: Anton and Barlow Condensed, under the SIL Open Font License. See `FONT-LICENCES.txt`.
