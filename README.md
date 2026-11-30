# Meteor Demod

Meteor Demod is a Windows desktop receiver for Meteor M2-3 and M2-4 LRPT weather satellite imagery. It supports RTL-SDR V3/V4, Airspy, HackRF, and SDRplay RSP receivers, with a live spectrum and waterfall, satellite tracker, image viewer, and post-processing controls.

## Download

Get the Windows installer or portable ZIP from [Meteor Demod 1.0.37](https://github.com/fubarzi/Meteor-Demod/releases/tag/v1.0.37).

- **Installer:** `MeteorDemod-Setup-1.0.37.exe`
- **Portable:** `MeteorDemod-Portable-1.0.37.zip` — extract it and run `MeteorDemod.exe`.

The portable ZIP includes the full usage guide in `README.md`. Set your own station grid and receiver after opening the app. A 137 MHz weather satellite antenna and supported SDR are required for reception. SDRplay devices require the [SDRplay Hardware API for Windows](https://sdrplay.com/hardware-api/).

## New in 1.0.37

- Added 37 MSU-MR enhancements and 11 newer SatDump looks in the Images tab.
- Capture and imported IQ/CADU decoding save a separate **MSU-MR (Filled)** product set alongside the original images. Available channel, false-colour, infrared, corrected, and map images are included. Local RGB, IR, and precipitation views use filled channels when available.
- **Fix Null Lines** now handles short gaps, wider bands, and gaps in individual colour channels. Repaired results are saved separately. The original image and CADU remain intact. Missing scan rows are visual estimates, not recovered satellite measurements.

## Example composite

The [AVHRR 221 two-pass composite](https://github.com/fubarzi/Meteor-Demod/releases/download/v1.0.37/Meteor_Best_2026-11-27_AVHRR221.png) combines Meteor M2-3 and M2-4 passes received on 27 November 2026. Estimated missing scan rows were repaired in copies of the decoded images.

![Meteor M2-3 and M2-4 AVHRR 221 composite](https://github.com/fubarzi/Meteor-Demod/releases/download/v1.0.37/Meteor_Best_2026-11-27_AVHRR221.png)

## RSPdx bias tee power

RSPdx/RSPdxR2 supplies bias power only on antenna B, rated 4.7 V at 100 mA. The Nooelec SAWbird+ NOAA draws about 180 mA, above that limit, so use its external USB or DC power input and leave Meteor Demod’s bias tee unchecked. Use only one LNA power input at a time. The standard SAWbird NOAA has a lower current draw; check the label before choosing a power source.

## Images and mosaics

In the Images tab, **WIDEN IMAGE** doubles a narrow image's width and fits the whole widened result in the viewer. The widened shape stays consistent as you zoom or resize, and the button stays selected when you switch images. **Save a Copy** and **Crop** use the widened result; the original decode remains unchanged.

Saved mosaics offer **Auto Contrast**, **Vivid Colour**, **Sharpen**, and **Black & White** directly from the saved image, including older mosaics whose original decoded passes are unavailable. Channel-based looks remain available when their source passes and required channels are present. If you select another pass-based look while one is processing, the latest selection runs next.

## Checksums

| File | SHA-256 |
| --- | --- |
| `MeteorDemod-Setup-1.0.37.exe` | `0F3952D8F06B437A129213F8111D2B0F40406BDB2D71B7770ACE177BC3131FCB` |
| `MeteorDemod-Portable-1.0.37.zip` | `BF327D9F36AF1C5BFEAB2C5F31E6D9F4D8861E813C6493F8296818A73D7CF47C` |

The release packages include SatDump 1.2.2 and its license and source archive. This repository currently distributes the Windows build.
