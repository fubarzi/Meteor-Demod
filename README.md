# Meteor Demod

Meteor Demod is a Windows desktop receiver for Meteor M2-3 and M2-4 LRPT weather satellite imagery. It supports RTL-SDR V3/V4, Airspy, HackRF, and SDRplay RSP receivers, with a live spectrum and waterfall, satellite tracker, image viewer, and post-processing controls.

## Download

Get the Windows installer or portable ZIP from the [latest release](https://github.com/fubarzi/Meteor-Demod/releases/latest).

- **Installer:** `MeteorDemod-Setup-1.0.35.exe`
- **Portable:** `MeteorDemod-Portable-1.0.35.zip` — extract it and run `MeteorDemod.exe`.

The portable ZIP includes the full usage guide in `README.md`. Set your own station grid and receiver after opening the app. A 137 MHz weather satellite antenna and supported SDR are required for reception. SDRplay devices require the [SDRplay Hardware API for Windows](https://sdrplay.com/hardware-api/).

## New in 1.0.35

- Added SDRplay RSP capture, including RSPdx/RSPdxR2 antenna A/B/C selection, RSP2 antenna selection, and RSPduo tuner/input selection. The app remembers antenna and gain settings per device.
- Added an animated decoding display in the Demodulator tab’s RAW IQ circle while IQ or CADU files load.
- Removed the “Fubar Built” title badge.

## RSPdx bias tee power

RSPdx/RSPdxR2 supplies bias power only on antenna B, rated 4.7 V at 100 mA. The Nooelec SAWbird+ NOAA draws about 180 mA, above that limit, so use its external USB or DC power input and leave Meteor Demod’s bias tee unchecked. Use only one LNA power input at a time. The standard SAWbird NOAA has a lower current draw; check the label before choosing a power source.

## Images and mosaics

In the Images tab, **WIDEN IMAGE** doubles a narrow image's width and fits the whole widened result in the viewer. The widened shape stays consistent as you zoom or resize, and the button stays selected when you switch images. **Save a Copy** and **Crop** use the widened result; the original decode remains unchanged.

Saved mosaics offer **Auto Contrast**, **Vivid Colour**, **Sharpen**, and **Black & White** directly from the saved image, including older mosaics whose original decoded passes are unavailable. Channel-based looks remain available when their source passes and required channels are present. If you select another pass-based look while one is processing, the latest selection runs next.

## Checksums

| File | SHA-256 |
| --- | --- |
| `MeteorDemod-Setup-1.0.35.exe` | `521D30BCB96595306C38DD136646B0EC9068ADC39996797AA759F955FA35815E` |
| `MeteorDemod-Portable-1.0.35.zip` | `442BC000E5CF17B1FC8EE285E4DB09470E54CAF02931A658B774ED1BFD460E80` |

The release packages include SatDump 1.2.2 and its license and source archive. This repository currently distributes the Windows build.
