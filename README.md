# Meteor Demod

Windows desktop receiver and image editor for Meteor M2-3 and M2-4 LRPT weather satellites. Supports RTL-SDR V3/V4, Airspy, HackRF, and SDRplay receivers.

## Download

Get [Meteor Demod v1.0.62 Experimental](https://github.com/fubarzi/Meteor-Demod/releases/tag/v1.0.62):

- **Installer:** run `MeteorDemod-Setup-1.0.62.exe`.
- **Portable:** extract `MeteorDemod-Portable-1.0.62.zip` and run `MeteorDemod.exe`.
- **Source:** download `MeteorDemod-Source-1.0.62.zip`.

The daily mosaic combines usable day and night passes on one map. Mosaics can open with an MCIR preview when the original decoded passes are available. The image editor supports city text colours and shows only the home cross. The header marks this build EXPERIMENTAL.

This version restores the SatDump SDR plugins and Meteor pipeline in the installer, and speeds up repeated gallery scans. The first gallery load can still take several seconds.

Plug in a supported SDR and a 137 MHz weather-satellite antenna. Set your station grid and receiver after opening the app. The portable package includes a detailed usage guide in `README.md`.
