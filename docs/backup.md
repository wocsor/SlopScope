# Making a recovery backup

The [flashing guide](flashing.md) asks you to keep your original recovery backup.
This page shows how one was made on a stock DOS1102 before anything was installed.
The backup is a full dump of the 16 MiB SPI flash, read through FEL.

## What was this tried on?

One scope, so treat the details as a starting point for yours:

| Item | Value |
| --- | --- |
| Model and firmware | HANMATEK DOS1102, stock V4.0.0 |
| Main board | `SDS1102C_V2.2`, dated 2023.05.09 |
| Processor | Allwinner F1C200s |
| Flash | GigaDevice GD25Q128E in SOP8, marked `25Q128ESIG` |
| Host | Ubuntu 24.04, `sunxi-tools` 1.4.2+git20221128 |

Check the chip marking and the pin-1 dimple on your own board before you short anything.

## Do I have to open the scope?

For a backup of untouched stock firmware, yes.
FEL is the only way to read the flash, and a scope with working firmware only enters FEL when the boot ROM can't read the flash at power-on.
No button, menu item or USB command on stock firmware was found that does it.

You can avoid opening it by installing `Scope.update` first and then using `REBOOT FEL`.
A dump taken that way still has the bootloaders, FPGA image, factory records and identity record.
It doesn't have the stock application, so it can't take you back to stock.

## What can go wrong?

- The scope has a mains power supply inside, and it has to be switched on with the case open. Keep your hands and tools away from the supply board and the mains wiring.
- Pin 8 of the flash is the 3.3 V supply. Bridging it to ground shorts the rail. Only touch the two pins named below.
- Leave the ribbon cables connected, and touch the chassis before you touch the board.

## How do I get into FEL on stock firmware?

Hold flash pin 1 (CS#) to pin 4 (GND) while you switch the scope on.
The boot ROM can't read a valid boot image, so it falls through to FEL.
This is the usual trick for the F1C100s family; nothing on the scope is erased or written.

The flash sits just left of the F1C200s when the board text reads normally.
In that orientation the chip's marking is upside down, the dimple is in its upper-right corner, and the pins are:

```
       pin 4      pin 3      pin 2      pin 1
       GND        WP#        DO         CS#
        |          |          |          |
     +--------------------------------------+
     |                                 (o)  |   (o) = pin-1 dimple
     |             25Q128ESIG               |
     +--------------------------------------+
        |          |          |          |
       pin 5      pin 6      pin 7      pin 8
       DI         CLK        HOLD#      VCC
```

![Flash chip with the two pins to bridge marked](images/flash-chip-fel-pins.jpg)

1. Unplug the scope, wait a few minutes, and remove the rear cover.
2. Connect the scope's PC USB port to your computer. Leave the USB-A port empty.
3. Plug the mains back in with the scope still off.
4. Squeeze the upper row of pins from its two outer ends with bare-metal tweezers, one tip against pin 4 and one against pin 1. Coming in from the outside keeps the tips off pins 2 and 3.
5. Switch the scope on, count to three, and lift the tweezers away. The LCD stays dark.
6. Check that it's there:

```sh
lsusb | grep -i 1f3a
sunxi-fel ver
```

You should see `1f3a:efe8`, then `AWUSBFEX soc=00001663(F1C100s) ...`.
The F1C200s reports the F1C100s ID.

On Ubuntu, the `sunxi-tools` package gives the FEL device to a `sunxi-fel` group.
Either run the commands with `sudo` or add a udev rule of your own, for example:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="1f3a", ATTR{idProduct}=="efe8", MODE:="0660", GROUP:="plugdev", TAG+="uaccess"
```

If the scope boots normally instead, switch it off and try again with firmer contact.

## How do I read the flash?

Read it twice and compare, so a bad read can't pass for a backup:

```sh
sunxi-fel ver
sunxi-fel writel 0x01c05008 0x84
sunxi-fel spiflash-info
sunxi-fel -p spiflash-read 0 16777216 pass1.bin
sunxi-fel -p spiflash-read 0 16777216 pass2.bin
cmp pass1.bin pass2.bin && mv pass1.bin full-flash.bin && rm pass2.bin
sha256sum full-flash.bin > SHA256SUMS
```

`spiflash-info` should report `Manufacturer: Unknown (C8h), model: 40h, size: 16777216 bytes.`
Stop if it reports anything else; the tweezers may still be on the chip.
Both passes took about three minutes in total here. These commands only read.

## How do I know the dump is good?

- `cmp` printed nothing, so the two passes match.
- Bytes 4 to 11 are `eGON.BT0`, the boot loader's header.
- Bytes `0x349008` to `0x349017` are `OLWIOLNLCINP1U2T`, the application container's tag.
- The identity record at `0x519000` contains the model name and `V4.0.0`.

```sh
xxd -s 4 -l 8 full-flash.bin
xxd -s 0x349008 -l 16 full-flash.bin
strings -n 6 full-flash.bin | grep -m1 -n 'V4\.0\.0'
```

The repository's own tool accepts the dump as well, and makes the compact unit snapshot that `tools/prepare_install.py` uses:

```sh
python3 -B tools/unit_state.py --backup full-flash.bin --output unit-state
```

On this unit the stock application was 1,564,013 bytes, and everything from the end of it up to `0x519000` was zero.

## What do I keep, and what do I share?

Keep `full-flash.bin` and its checksum on at least two disks.
Don't publish it or attach it to an issue.
It contains the vendor's firmware along with your unit's identity and calibration.

## How do I put stock back?

Cut the application slot out of the backup, write it back through FEL, and compare the readback:

```sh
dd if=full-flash.bin of=stock-application.bin bs=4096 skip=841 count=464
sunxi-fel writel 0x01c05008 0x84
sunxi-fel -p spiflash-write 0x349000 stock-application.bin
sunxi-fel spiflash-read 0x349000 1900544 readback.bin
cmp stock-application.bin readback.bin
```

That covers `0x349000` to `0x519000`, which also clears SlopScope's two settings sectors.
This restore has only been run against a simulated flash, not on the scope, so read it as a description of the intended procedure.
FEL lives in the processor's ROM, so it stays reachable even if a write goes wrong.

The pin-1-to-pin-4 method is described for other F1C100s boards on the [ElectroDragon wiki](https://w.electrodragon.com/w/Sunxi-fel).
