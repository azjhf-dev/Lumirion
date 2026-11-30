# Lumirion BOM - Taobao / China sourcing

Companion to `hardware/bom/lumirion-bom.csv` (the upstream Amazon/eBay list). Every line has a
Taobao source so the whole build can be bought in China. Prices are search-listing prices seen
2026-11-30 (SGT); they move, so treat them as a guide, not a quote. Rough conversion at the time:
CNY 1 ~ SGD 0.185 (check the current rate).

Machine-readable version: `hardware/bom/lumirion-bom-taobao.csv`.

## Cost picture

| Group | Taobao cost |
| --- | --- |
| Everything except the lidar and the PCB fab | ~CNY 1,200 (~SGD 220) |
| TeensyFOC carrier PCB (JLCPCB / 嘉立创, 5 pcs) | ~CNY 20-50 + shipping |
| Hesai Pandar40P, used, price on inquiry | expect ~CNY 3,000-6,000 (see notes) |

Pinduoduo is usually 5-15% cheaper than Taobao for the commodity lines (screws, wire, fuses,
connectors, switch); for the branded lines (Raspberry Pi kit, Teensy, HRB bearing, DFRobot)
stick with the Taobao flagship/old-store listings linked in the CSV.

## Line notes

- **Hesai Pandar40P** - the one line Taobao does not price openly. Listings are 问价/议价
  (message the seller for a price) and the displayed numbers are placeholders. Two starting
  points: item 1098257747487 (广东漫步自动化设备) and item 1100591136228 (天隆自动化设备,
  ¥3,700 ask). Confirm the cable and interface box are included; the box alone is item
  847695409269 (¥150). Upstream's alternative is a used unit on eBay (~US$400 class). A used
  Velodyne VLP-16 (the sensor from 9nl's original cave rig) also fits the design with adapter
  changes, per his earlier Hackster coverage.
- **Raspberry Pi 5 kit** - confirm the kit includes the Active Cooler before ordering; the
  upstream BOM counts it as part of the kit.
- **Teensy 4.0** - pick the 已焊排针 (pins soldered) variant.
- **4015 gimbal motor** - the firmware expects an AS5600 magnetic encoder; both linked motors
  ship with one, but confirm in the option list before paying.
- **Thrust bearing** - upstream's Amazon pick is a 51113 (65 x 90 x 18 mm); select 51113 in the
  linked HRB listing's option list.
- **Blade fuse** - the BOM wants 2.5A; check the assortment contents, 2-40A kits sometimes skip
  2.5A.
- **PCB** - upload `hardware/electronics/teensy-foc/production/TeensyFOC.zip` straight to
  JLCPCB (嘉立创); no Taobao item needed.

## Printed parts

`hardware/cad/stl/` has the three printed parts (base, head-top, head-bottom; longest part
215 mm - check your printer bed). PLA+/PETG is fine; any Taobao filament brand
(三绿/Sunlu, 拓竹/Bambu, eSUN) works, ~CNY 60-90 per kg.
