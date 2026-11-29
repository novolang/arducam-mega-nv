# Changelog

## 0.1.3 — 2026-11-29

The package asks for devices-nv ^0.4.1, the release the migrated drivers ask for, and for novo 0.26.3 or later, for the minimum that the standard library holds.

### Changed

- `chunk_read` cuts the count to what is left and to the chunk size with `math.min`.  No signature and no answer changed.
- `spi_setup` keeps its body: `dev_bus.wiring_spi_setup` in its place makes the image of `examples/capture.nv` 88 bytes larger on nrf52840-dk, 48 on nrf54lm20-dk and 56 on nrf52-qemu.  `MegaPort` reads a register in a transaction of its own framing, with a dummy byte, and has no `read_regs`, so `RegPort` does not apply.
- Image size of `examples/capture.nv`, flash total, before and after: 14,268 bytes on nrf52840-dk, 14,480 on nrf54lm20-dk and 13,320 on nrf52-qemu, equal in each.

## 0.1.2 — 2026-11-27

The capture example, in the README and in `examples/capture.nv`, calls `cam.finish()` without a binding.  No signature of the package changed.

## 0.1.1 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed; the suite passes without an edit.

The device program builds for the boards its README names, flash nrf52840-dk 14,628 B before and 14,548 B after; nrf54lm20-dk 15,740 B before and 15,676 B after; nrf52-qemu 13,688 B before and 13,608 B after.

## 0.1.0

The first release: a driver for Arducam's Mega SPI camera modules, the 3 MP
and the 5 MP, and the 2 MP the SDK lists with them.

- The SPI protocol of the Application Note (September 2023): mode 0 at 8 MHz,
  the register read with its dummy byte, the register write with bit 7 set,
  and the burst read of the FIFO with a dummy byte in the first burst of a
  capture only. `spi_reg_read`, `spi_reg_write`, `spi_burst` and `spi_setup`
  are generic over `SpiBus` and `GpioOut`.
- `MegaPort`, the trait a type that holds a bus implements, and `MegaState`,
  the state the SDK keeps in its camera record (the sensor ID, the format and
  size last written, the first-burst flag, the length and the bytes left,
  the sleep flag), which the caller holds and passes `var`.
- `Arducam`, the type a board's device table builds with `attach`, and the
  same functions without the type: `bring_up`, `format_set`,
  `frame_capture`, `chunk_read`, `frame_end`, `module_reset`, `power_set`
  and the image controls.
- The bring-up: the module's logic reset, the wait for the sensor bus, the
  sensor ID checked against the seven the SDK lists (`0x81` to `0x87`), the
  sensor's I2C address written to the debug register. `firmware_version`
  reads the firmware date and number.
- The capture sequence of the SDK (clear the flag, start, poll, read the
  24-bit length), the formats JPEG, RGB565 and YUV, and the sizes of each
  module: 14 on the new 5 MP, 13 on the new 3 MP, 11 on the 2 MP and 9 on
  each of the four older modules, with the older size codes of the
  Application Note.
- The FIFO read in chunks the caller sizes, up to 256 bytes, into a
  `MegaChunk`.
- `mega_jpeg`: the start (`FF D8`) and end (`FF D9`) markers of a JPEG found
  across the chunks, with the bytes of each chunk that belong to the
  picture.
- The image controls the SDK exposes: brightness, contrast, saturation and
  exposure compensation as steps, the white-balance modes, the special
  effects as named constants, the JPEG quality, rotation, sharpness and
  autofocus where a module has them, the automatic and the manual gain,
  exposure and white balance, and the freezes of the automatic exposure and
  white balance.
- The low-power mode, in the three forms the SDK has.
- `mega_file`, for a computer: `jpeg_trim`, `jpeg_write`, `jpeg_put` and
  `jpeg_save` trim a captured JPEG to its markers and write it to a file,
  replacing the file.
- A device program, `examples/capture.nv`, built for the nRF52840 DK and the
  nRF54LM20 DK by `tests/device_build.sh`, and a coverage script,
  `tests/coverage.sh`.
- The suite runs over a double of the module that plays a JPEG made on the
  host, and covers every line of `src/`.

### Known

- Hardware verification: NOT VERIFIED. No board carries an Arducam Mega
  module.
- Preview and video mode, taking several pictures in one capture, manual
  focus and the autofocus status, and the FIFO cache flush are NOT
  IMPLEMENTED.
- The low-power registers of the modules `0x83` and `0x84` follow the SDK,
  and Zephyr's driver writes them differently. NOT VERIFIED.
- The documents read are the Application Note of September 2023 and the SDK
  at commit `146e058b1b5e` (version 3.0.0).
- The device program builds for the nRF52840 DK and the nRF54LM20 DK, whose
  board packages drive an SPI bus with an SPIM block driver (SPIM2 on the
  nRF52840 DK, SCK P1.15, MISO P1.14, MOSI P1.13; SPIM21 on the nRF54LM20 DK,
  SCK P1.07, MOSI P1.06, MISO P1.05), so the capture path links on both. The
  bus was checked on the bench with nothing wired; a reply from the camera
  over the bus is NOT VERIFIED until the driver rig. With no module attached
  `begin` answers `false`.
