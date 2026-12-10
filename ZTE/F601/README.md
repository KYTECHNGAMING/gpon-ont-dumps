# ZTE ZXHN F601 (V7.0 - Türk Telekom) Full SPI Flash Dump

Clean 16MB SPI flash dump for the **ZTE ZXHN F601 (Hardware V7.0)** — **Türk Telekom (Turkey)** ISP variant.

## Dump Details
- **File:** `ZTE_F601_V7.0_TT_mtd0_full_clean.bin`
- **Size:** 16 MB (16,384 KB)
- **ISP / Variant:** Türk Telekom (Türkiye)
- **Software Version:** `V7.0.10P1N37`
- **MTD Layout:**
  - `mtd1` (512 KB): Bootloader (`u-boot`)
  - `mtd2` (1,536 KB): `userconfig` / `parameter`
  - `mtd3` (1,536 KB): `userconfig_bak`
  - `mtd4` (64 KB): `tagparam`
  - `mtd5` (64 KB): `cfg_bak`
  - `mtd6` (1,408 KB): `other` / `data`
  - `mtd7` (5,632 KB): `kernel0`
  - `mtd8` (5,632 KB): `kernel1`

## Privacy / Sanitization Notice
Device-specific personal identifiers in `tagparam` and `userconfig` partitions (GPON Serial Number, MAC addresses, and user/PLOAM credentials) have been wiped (`0xFF`) before upload.
