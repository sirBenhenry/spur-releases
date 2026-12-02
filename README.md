# Spur — releases

Public download channel for **Spur**, an offline ski tracker for Android. This repository holds
only release builds and downloadable mountain data; the source code is private.

## Install the app

Download the latest `spur.apk` from [Releases](../../releases/latest) on your Android phone and
open it (allow installs from your browser once). The app checks this repository for updates.

## Mountain data

Terrain and map data for each resort are published as release assets (tags `terrain-<resort>-v<n>`),
in several resolutions. `catalog.json` in this repository lists what is available; the app reads it
and lets you choose which resorts to download, and at what resolution.

## Data sources and licences

- © swisstopo (swissALTI3D, swissTLM3D, swissBUILDINGS3D, national maps) — swisstopo open
  government data, free use with attribution.
- © OpenStreetMap contributors — pistes and lifts where used, ODbL 1.0
  (https://opendatacommons.org/licenses/odbl/).
- National Forest Inventory (NFI) vegetation height model and forest mix rate, BAFU / WSL — open
  data with attribution.
- Federal Office of Transport (BAV) — cableway data, open data with attribution.
- Rock texture: ambientCG Rock051, CC0 1.0.
