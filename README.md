# Meteor Demod

Windows desktop receiver and image editor for Meteor M2-3 and M2-4 LRPT weather satellites. Supports RTL-SDR V3/V4, Airspy, HackRF, and SDRplay receivers.

## Download

Get [Meteor Demod v1.0.60 Experimental](https://github.com/fubarzi/Meteor-Demod/releases/tag/v1.0.60):

- **Installer:** run `MeteorDemod-Setup-1.0.60.exe`.
- **Portable:** extract `MeteorDemod-Portable-1.0.60.zip` and run `MeteorDemod.exe`.
- **Source:** download `MeteorDemod-Source-1.0.60.zip`.

This build opens mosaics with MCIR when the original decoded passes are available, shows only the home cross, adds a red EXPERIMENTAL label, and lets you choose city text colours. If MCIR colours look washed out, turn off **Equalize image channels**.

Plug in a supported SDR and a 137 MHz weather-satellite antenna. Set your station grid and receiver after opening the app. The portable package includes a detailed usage guide in `README.md`.
