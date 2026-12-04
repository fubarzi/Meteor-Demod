# Meteor Demod

Meteor Demod is a Windows desktop receiver for Meteor M2-3 and M2-4 LRPT weather satellite imagery. It supports RTL-SDR V3/V4, Airspy, HackRF, and SDRplay RSP receivers, with a live spectrum and waterfall, satellite tracker, image viewer, and post-processing controls.

## Download

Get the Windows installer or portable ZIP from [latest release](https://github.com/fubarzi/Meteor-Demod/releases/latest).

- **Installer:** `MeteorDemod-Setup-1.0.51.exe`
- **Portable:** `MeteorDemod-Portable-1.0.51.zip` — extract it and run `MeteorDemod.exe`.

The portable ZIP includes the [full step-by-step tutorial](TUTORIAL.md) and detailed reference guide in `README.md`. Open **FILE → Full Tutorial** inside the app. Set your own station grid and receiver after opening the app. A 137 MHz weather satellite antenna and supported SDR are required for reception. SDRplay devices require the [SDRplay Hardware API for Windows](https://sdrplay.com/hardware-api/).

## New in 1.0.51

- The Images editor shows the full bundled SatDump enhancement list by default. Looks compatible with a pass's decoded channels are selectable; the others remain visible with a missing-channel or CADU explanation.
- Day passes with decoded channels 1, 2, 3, and 4 can use compatible looks such as Natural Color, AVHRR 3a21, MCIR, and NDVI. Presets needing channel 5 or 6 still require that channel.

## New in 1.0.50

- Fixed the blank **Received Image** chooser. It shows **Latest image** on startup and loads saved images when opened.
- Restyled the station callsign with a neon glow that follows the interface colour picker, and fixed clipping at the bottom of the letters.
- Kept the compact sky header so the main panels have more room.
- Night Time Fire Detection appears only when its decoded channels and saved CADU are available; unavailable channel-based looks stay hidden.

## New in 1.0.48

- During a daylight pass, the received-image preview opens MCIR. At night it opens an available decoded thermal infrared channel, preferring Channel 5 (10.8 µm) and then Channel 4 (3.9 µm). This avoids nearly black projected 3.9 µm preview files.
- Infrared channels remain visible in the shorter enhancement list when available. An image or enhancement you select stays visible while live decoding continues.
- A CADU file alone contains frames, not a viewable image. If no channel PNG was decoded, open the CADU for offline decoding and check the Event Log for missing or invalid frames.

## New in 1.0.47

- Added **FILE → Full Tutorial**, a walkthrough from SDR setup and station configuration through reception, image enhancements, cropping, mosaics, and offline decoding. **FILE → Instructions** remains the detailed reference guide.

## New in 1.0.46

- Restored **CROP IMAGE** alongside **RESIZE IMAGE**. City labels remain available after image enhancements, including mosaics.
- Reused decoded images and completed previews so repeat enhancements and mosaic looks prepare faster.
- The pass list follows the station's 10° minimum elevation setting.
- Added the station temperature at the bottom of the sky header. It refreshes every 15 minutes, follows the selected interface colour, and can show Celsius or Fahrenheit from STATION.
- Moved FILE beside the window name in the title bar. The temperature display is read-only; weather-source information is available in the app's About dialog.

## New in 1.0.41

- Replaced the Images tab's Crop button with RESIZE IMAGE. Select it, then drag on the picture: sideways changes width, up or down changes height. The adjusted proportions are saved for each image and included in Save a Copy.
- FIT fits the adjusted shape in the viewer; More → Reset image proportions restores the original shape.

## New in 1.0.40

- City and border overlays now follow the orientation of repaired images, including older repairs whose pixels were saved after rotation.
- The Images view has a visible drag grip between the picture and editing controls. Its position is saved when the app closes.

## New in 1.0.39

- Fix missing scan lines now preserves corrected display proportions when the repaired image reopens. Repaired images saved by older versions also display at the corrected width when their decoded pass is available.

## New in 1.0.38

- Decoded MSU-MR images now display at SatDump's corrected width in both image viewers. Already corrected images keep their native proportions.
- Removed the WIDEN IMAGE button. Save a Copy and Crop use the corrected view; original decoded files are unchanged.

## New in 1.0.37

- Added 37 MSU-MR enhancements and 11 newer SatDump looks in the Images tab.
- Capture and imported IQ/CADU decoding save a separate **MSU-MR (Filled)** product set alongside the original images. Available channel, false-colour, infrared, corrected, and map images are included. Local RGB, IR, and precipitation views use filled channels when available.
- **Fix Null Lines** now handles short gaps, wider bands, and gaps in individual colour channels. Repaired results are saved separately. The original image and CADU remain intact. Missing scan rows are visual estimates, not recovered satellite measurements.

## New in 1.0.35

- Added SDRplay RSP capture, including RSPdx/RSPdxR2 antenna A/B/C selection, RSP2 antenna selection, and RSPduo tuner/input selection. The app remembers antenna and gain settings per device.
- Added an animated decoding display in the Demodulator tab’s RAW IQ circle while IQ or CADU files load.
- Removed the “Fubar Built” title badge.

## Example composite

The [AVHRR 221 two-pass composite](https://github.com/fubarzi/Meteor-Demod/releases/download/v1.0.37/Meteor_Best_2026-11-27_AVHRR221.png) combines Meteor M2-3 and M2-4 passes received on 27 November 2026. Estimated missing scan rows were repaired in copies of the decoded images.

![Meteor M2-3 and M2-4 AVHRR 221 composite](https://github.com/fubarzi/Meteor-Demod/releases/download/v1.0.37/Meteor_Best_2026-11-27_AVHRR221.png)

## RSPdx bias tee power

RSPdx/RSPdxR2 supplies bias power only on antenna B, rated 4.7 V at 100 mA. The Nooelec SAWbird+ NOAA draws about 180 mA, above that limit, so use its external USB or DC power input and leave Meteor Demod’s bias tee unchecked. Use only one LNA power input at a time. The standard SAWbird NOAA has a lower current draw; check the label before choosing a power source.

## Images and mosaics

Decoded MSU-MR swaths automatically display at the width of SatDump's corrected product (2800 pixels for a standard 1568-pixel raw scan). Already corrected images and unrelated pictures keep their native proportions. **Fix missing scan lines** and **Save a Copy** keep the corrected display proportions; the original decode remains unchanged.

Drag the vertical grip between the image and Edit Image controls to resize the viewer. The picture refits as you drag, and the position is restored when you reopen the app. The viewer shows a satellite swath rather than a geographically projected world map.

To change the picture's width-to-height proportion, select RESIZE IMAGE and drag on the picture. Use CROP IMAGE to select a smaller area. The source decode is unchanged; Save a Copy exports the displayed result.

Saved mosaics offer **Auto Contrast**, **Vivid Colour**, **Sharpen**, and **Black & White** directly from the saved image, including older mosaics whose original decoded passes are unavailable. Channel-based looks remain available when their source passes and required channels are present. If you select another pass-based look while one is processing, the latest selection runs next.

## Checksums

| File | SHA-256 |
| --- | --- |
| `MeteorDemod-Setup-1.0.51.exe` | `DB25238F310DDA2C47B2158EEF532D07344A740802A72CB92A8F05FD3DD4144B` |
| `MeteorDemod-Portable-1.0.51.zip` | `68C11F3BFA0E4F08103E23C447F176FF6C91A4385E318BBAE0754F4DCBA30399` |

The release packages include SatDump 1.2.2 and its license and source archive. This repository currently distributes the Windows build.
