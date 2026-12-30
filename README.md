# WristPride

**Use it here: https://natebash.github.io/wristpride/**

Turn any picture into a pride watch face for 466 x 466 round Xiaomi watches. It shows the time, heart rate, battery and steps, and saves a `.bin` file you can install with AstroBox.

It can also find your watch's AuthKey in a log saved by the Mi Fitness Android app.

It is one HTML file. It works offline, and your pictures and logs stay in your browser.

> **Tested on one Xiaomi Watch S5 41mm.** Other models are untested. This is an unofficial project, not made or approved by Xiaomi. Use it at your own risk.

## Use it

1. Open [WristPride](https://natebash.github.io/wristpride/) in Chrome. You can also download `index.html` and open it in Chrome.
2. Choose a picture. Tap **Move picture** to drag it, and use the buttons to zoom, rotate or lighten it.
3. Pick the rim, the stats background and border, and the text colour.
4. Tap **Save watch face** to get a `.bin` file.
5. In AstroBox, connect your watch, add the `.bin` as a local file and install it.

If the watch refuses the file, change **Thumbnail size** to 466 and save a new one.

## Find your watch key

1. Pair the watch in Mi Fitness and sync it.
2. Go to **Profile > About this app**. Quickly tap the logo at least 10 times and agree to save the logs.
3. On WristPride, tap **Choose log zip** and pick the newest file ending in `log.zip`, in `Download/wearablelog`.
4. Tap **Copy key**, then paste it into AstroBox.

The log is read on your device and never uploaded. The page's security policy also blocks it from making network requests. Tested with a log from Mi Fitness 3.60.0i on Android. Other versions may not save the key.

Never post your key or your log. The log can include account and health details. Unpairing or resetting the watch changes the key.

## What you need

- A round Xiaomi watch with a 466 x 466 screen
- [AstroBox](https://github.com/AstralSightStudios/AstroBox-NG), connected to your watch
- Your watch's AuthKey, if AstroBox asks for it

## Known limits

- There is no always-on display design.
- The file format is unofficial, so a watch update could stop it working.

## Credits

- File format notes: [vela-band-facekit](https://github.com/aadct/vela-band-facekit) and [watchface-designer](https://github.com/calinhoria/watchface-designer)
- Fonts: Anton and Barlow Condensed, under the SIL Open Font License. See `FONT-LICENCES.txt`.
