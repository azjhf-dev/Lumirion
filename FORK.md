# Fork note (azjhf-dev)

Fork of [tthom289/Lumirion](https://github.com/tthom289/Lumirion), pinned at upstream `main`
commit `3928f8b` ("Lay out scanner clip, photo and cave scan on the front page", 2026-11-27).
Upstream is MIT-licensed; the license file is unchanged.

This fork adds China sourcing for the build:

- `hardware/bom/lumirion-bom-taobao.csv` - the full BOM with a Taobao source per line
- `docs/BOM-CN.md` - the readable guide: cost picture, per-line notes, lidar buying notes

Upstream project: 9nl's Lumirion, a DIY 360-degree terrestrial LiDAR scanner (Hesai Pandar40P
on a motorized head, Raspberry Pi 5 + ROS2). Companion processing app:
[deskewstudio](https://github.com/azjhf-dev/deskewstudio) (also forked). Build video:
https://www.youtube.com/watch?v=ViL8DdrDuQI
