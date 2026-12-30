# TB520FU board facts versus the TB710FU reference

Target: Lenovo YOGA Pad Pro 12.7 AI 元启, `TB520FU` / board codename `lapis`,
SoC SM8650P (Pineapple v2), 12 GB, panel 2944x1840.

This file records what was measured on the actual device and what the TB710FU
reference does, so that every porting decision rests on a comparison rather than on an
assumption. Every TB520FU value below comes from the fastboot backup taken on
2026-12-29 (`backup/2026-12-29/live.fdt` parsed node by node, `sda_gpt_head.bin`,
`fastboot getvar all`); every TB710FU value comes from `docs/INPUT_TOUCH_KEYS.md`,
`docs/PLATFORM_BACKLIGHT_RTC.md` and the sources they cite.

## 1. Summary

| Subsystem | TB710FU reference | TB520FU measured | Action |
| --- | --- | --- | --- |
| Display backlight | Silergy SY7758, I2C `0x2e` on `i2c6` (`0x00A98000`) | Kinetic **KTZ8866 x2**, both I2C `0x11`, one on `i2c@a98000`, one on `i2c@a9c000` | **New driver required** |
| Touch digitizer | Novatek `NVT-ts-spi`, SPI4 SE window `0x00A90000`, `spi-max-frequency = 9600000` | Novatek on `spi@a90000`, `novatek-mp-criteria-607F` / `-6081` children | **GENI layer reusable**, panel and IRQ need board values |
| Keypad | PON KPDPWR + PON RESIN down + PM8550 SID1 GPIO6 `ACTIVE_LOW` up | `vol_up` = PM8550 SID1 GPIO6, `GPIO_ACTIVE_LOW`, `<0x618 0x6 0x1>` | **Identical, no code change** |
| CPU / EPSS | 4 domains, MPIDR `0x000/0x100`, `0x500/0x600`, `0x700`, `0x200/0x300/0x400` | 8 cores: cpu0/1 A520, cpu2/3/4 3148 MHz A720, cpu5/6 2956 MHz A720, cpu7 X4 | **`tb710fu-cpufreq=4` stays** |
| Root partition | dedicated `unixnu` GPT entry | no `unixnu` entry; GPT has no free sectors | **`=userdata` (done)** |
| Panel | `lenovo,nt36532-wqhd`, reset `&tlmm 133` | `lapis_tianma_nt36532_dsc_3k_video`, `lapis_boe_nt36532_dsc_3k_video`, 2944x1840 DSC 3K video | **Same NT36532 IC, different timing/DSC** |

## 2. Backlight: the largest open gap

`live.fdt` carries two KTZ8866 nodes, both at I2C address `0x11`:

```
/soc/qcom,qupv3_1_geni_se@ac0000/i2c@a98000/ktz8866-0@11   compatible = "lenovo,ktz8866,0"
/soc/qcom,qupv3_1_geni_se@ac0000/i2c@a9c000/ktz8866-1@11   compatible = "lenovo,ktz8866,1"
```

Properties captured from the device (both nodes):

| Property | ktz8866-0 | ktz8866-1 |
| --- | --- | --- |
| `hwen-gpio` | `&tlmm 82 0` | `&tlmm 82 0` |
| `enp-gpio` / `enn-gpio` | `&tlmm 72 0` / `&tlmm 73 0` | absent |
| `bl-cmds` | `4 4 7 7 0 5 5 ff ff 0` | same |
| `enable-bl-cmds` | `2 8 7f ff 0` | same |
| `disable-bl-cmds` | `2 8 0 ff 0` | same |
| `hbm-levels` | `9d cd ed` | same |
| `lcd-bias-enable` | present (empty value) | absent |

The TB710FU driver (`package/Tb710fuInput/Tb710fuBacklightCore.c`) talks to a
Silergy SY7758 at `0x2e` with a private register layout and none of these
properties, so it cannot be retargeted. `drivers/` in the framework has no I2C
backlight driver at all (`QcomGeniSpi`, `GopFramebuffer`, `Adreno740`, `RamBlock`
... only), and no other clone under `refs2/` contains `ktz8866`, so there is no
ready-made port in the tree. Note the two-IC split: the main backlight sits on
`i2c@a98000` with vsp/vsn rails, the second on `i2c@a9c000` without rails, which
matches a split left/right backlight that must be driven together for uniform
brightness.

`tb710fu-backlight=2` is only an enable threshold (`mode < 2` returns early in
`Tb710fuBacklightPm.cpp:1004`), so the boot argument can stay while the IC layer
is replaced.

## 3. Touch: same controller, same GENI engine

TB520FU exposes `novatek@0` under `spi@a90000`, which is the *same* serial
engine the reference drives: `docs/INPUT_TOUCH_KEYS.md` pins the touch SE at
window `0x00A90000` + `0x4000` on `spi4: spi@a90000` of `sm8650.dtsi`, pins
MISO/MOSI/CLK/CS to `qup1_se4` functions 48..51, and drives
`compatible = "novatek,NVT-ts-spi"` at `spi-max-frequency = 9600000`.

Because SE identity, init sequence, divider and polled FIFO transfer are
properties of the SoC block and not of the panel, `Tb710fuGeni.{h,c}` and the
CRC-32 firmware loader lift over unchanged. What differs:

- the panel compatible and its DSC 3K video timing (2944x1840, not WQHD), with
  both a `tianma` and a `boe` variant present in the live tree,
- the MP criteria blobs (`novatek-mp-criteria-607F`, `-6081`),
- the touch IRQ and reset GPIO numbers, which are **not yet extracted** from
  `live.fdt` (the reference uses `&tlmm 162` and reset `&tlmm 133`; TB520FU
  values must be read from the `novatek@0` node before the driver runs).

## 4. Keypad: bit-for-bit identical

`Tb710fuKeys.h` states "PM8550 GPIO6 RT_STS bit 0, active low -> KEY_VOLUMEUP",
with the PMIC pin at SID 1, `gpio@8800`, PID `0x88 + 5 = 0x8D`. TB520FU's
`/soc/gpio_keys/vol_up` is `gpios = <0x618 0x6 0x1>` → PM8550 SID1 GPIO6,
`ACTIVE_LOW`. Same pin, same polarity, same debounce path. Volume-down on both
boards is PON RESIN, which matches `board.toml`'s `pon_vol_down_bit = 0x40`.

`tb710fu-keys=1` therefore needs no source change. The only remaining keypad
work is the unrelated UEFI menu problem (`SetupKeypad: Failed to Locate STI
Device Path`), which lives in the EDK2 side, not in this driver.

## 5. CPU: the four-domain split already fits

`Tb710fuCpuFreq.cpp` documents EPSS as domain 0 `0x17d91000` slots 2 (A520,
MPIDR `0x000/0x100`), domain 1 `0x17d92000` slots 2 (A720-low, `0x500/0x600`),
domain 2 `0x17d93000` slots 1 (X4, `0x700`), domain 3 `0x17d94000` slots 3
(A720-high, `0x200/0x300/0x400`). TB520FU reports exactly that layout, so
`tb710fu-cpufreq=4` keeps working and mode 4 additionally starts the governor
thread.

## 6. Storage: userdata is the only place to put the root

`sda_gpt_head.bin` (32 entries, 4096-byte sectors) gives
`userdata` as entry **16**, `first_lba 5972392`, `last_lba 60884986`,
54912595 sectors = 209.50 GiB, and the header's last usable LBA is 60884986 —
equal to userdata's last LBA, so the table has **no free sectors** and no
`unixnu` partition can be created without shrinking userdata. `by-name` on the
device lists `userdata` and no `unixnu`.

`board.toml` therefore carries `tb710fu-root-partition=userdata` and the
device's own geometry; the TB710FU comment values (entry 14, 5105064–61390842,
214.71 GiB) were stale copy-through and are gone.

## 7. Open items, in the order they block a boot

1. **KTZ8866 driver** — without it the panel stays dark. Needs the register map
   (KTZ8866 datasheet) plus the two-bus split above.
2. **Touch IRQ / reset GPIO** — read from `live.fdt`'s `novatek@0`, then the
   panel timing entry for `lapis_*_nt36532_dsc_3k_video`.
3. **UEFI menu default** — `SetupKeypad` registers no `SimpleTextInput`, so the
   menu can only be left by its 7 s timeout; either rebuild UEFI with `3 Android`
   as the default entry or drive the choice through the SDAM request word.
4. **UEFI USB host** — the BDS pass reports `USB boot desired, but no USB
   devices found`; the xHCI driver never binds, so no USB keyboard or stick.
5. **`[payload.adt] chip_id`** — must be set or the ADT sidecar falls back to
   `Qualcomm Technologies, Inc. Pineapple MTP`; the value is a device secret and
   stays out of git (see `AGENTS.md`).
