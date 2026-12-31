# slicc-devices

![Sliccy, a felt ice-cream cone, is pulled along by three small gadgets on leads](https://raw.githubusercontent.com/ai-ecoverse/slicc-devices/main/docs/hero.webp)

Talk to hardware from SLICC: serial boards (Arduino, Raspberry Pi Pico, ESP32), USB and HID devices, Bluetooth LE sensors and MIDI instruments. Commands such as `serial`, `usb`, `hid`, `ble`, `midi` and `esptool` drive them through the browser's own device APIs: Web Serial, WebUSB, WebHID, Web Bluetooth and Web MIDI. You need no native driver or helper app.

A small bridge is needed because the [kernel](https://github.com/ai-ecoverse/slicc-kernel) runs commands in a worker, and workers have none of these APIs. So each command asks SLICC's page over `/dev/embedder`, and this package's page module answers there, in the tab where the browser's device chooser can open.

```sh
serial request --vid 0x2e8a
serial open serial1 --baud 115200
printf 'print(1)\r\n' | sudo serial write serial1
serial read serial1 --until 0d0a
serial close serial1
sudo picocom -b 115200 /dev/ttyACM0
sudo esptool --port serial1 write-flash 0x1000 bootloader.bin 0x10000 app.bin
ble notify ble1 heart_rate heart_rate_measurement
```

## What you can do

| command | browser API | for |
| --- | --- | --- |
| [`serial`](#serial) | Web Serial | reading, writing and a raw console on serial ports, which are also `/dev/ttyUSB*` and `/dev/ttyACM*` [device nodes](#device-nodes) for `cat`, `stty`, `screen` or `picocom` |
| [`esptool`](#esptool) | Web Serial | flashing, reading and erasing ESP32 and ESP8266 chips |
| [`usb`](#usb) | WebUSB | control and bulk transfers |
| [`hid`](#hid) | WebHID | input, output and feature reports (VIA/QMK keyboards, macro pads) |
| [`ble`](#ble) | Web Bluetooth | reading, writing and subscribing to GATT characteristics |
| [`midi`](#midi) | Web MIDI | sending and receiving MIDI messages |

They need Chrome, Edge or Opera on a desktop; in Firefox, Safari and any browser on iOS they answer `ENOTSUP`.

## Permissions

What you can rely on:

- **You pick the device** in the browser's own chooser, or for MIDI in its one permission prompt. Nothing skips the chooser, neither an extension nor CDP, and there are no other prompts: none per agent, per session or per operation, and none for flashing.
- **A click is needed.** The chooser opens only inside a user gesture. A `request` typed in a terminal opens it at once; when an agent asks, SLICC's tab shows a **Choose…** item to click. Cancel, or no click within 5 minutes, fails the request.
- **Reading is for the device's group:** `dialout` for serial, `plugdev` for USB and HID, `bluetooth` for BLE and `audio` for MIDI. The owner and every agent are in these groups.
- **Writing needs root:** writes, control signals, resets, flashing and MIDI sends. An agent uses `sudo`, judged like any other command; the person's own terminal is root.
- **Grants are the browser's;** the package keeps none of its own.
- **Every kind has an off switch** in SLICC's settings. Off refuses that kind's requests and closes its open devices.
- **Device data stays out of errors:** errors, progress lines and logs never carry the bytes read or written.

## Install

In SLICC, nothing needs installing: [slicc-bios](https://github.com/ai-ecoverse/slicc-bios#devices) bundles the page module and the commands. To add the commands yourself:

```sh
pnpm add -g @ai-ecoverse/slicc-devices
```

- **slicc-kernel 1.183.0 or later** (`engines.slicc-kernel`); an older kernel refuses the commands with exit 126. With 1.191.0 or later a busy device answers `EBUSY` rather than `EIO`.
- **One dependency:** [esptool-js](https://github.com/espressif/esptool-js) 0.8.0 (Apache-2.0, pinned exactly), loaded only when `esptool` runs, never from a CDN.

## Commands

All six share these habits:

- **Exit codes:** 0 on success; 1 on an error (`<cmd>: <message>`); 2 on a usage error; 130 when `^C` ends a read, watch or console. `--help` prints the help, `--version` the version.
- **Numbers** take hex with `0x` or decimal.
- **Handles** (`serial1`, `usb1`, `hid1`, `ble1`, `midi1`) are numbered as the page first sees each device and last while SLICC's tab is open; a device plugged back in usually gets its handle back.
- **Progress**, such as `waiting for a click in SLICC's tab: choose a serial port`, goes to stderr.

## Serial

```
serial list                                   # serial1  0x2e8a:0x0005 [open]
serial request [--vid N] [--pid N]            # the chooser; prints the row
serial open <h> [--baud N] [--data-bits 7|8] [--stop-bits 1|2] [--parity none|even|odd] [--flow-control none|hardware] [--buffer-size N]
serial close <h>
serial read <h> [--bytes N] [--until HEX] [--timeout-ms N] [--hex] [--follow]
serial write <h>                              # stdin; prints "<n> bytes written"
serial signals <h> get                        # cts=1 dcd=0 dsr=1 ri=0
serial signals <h> set [--dtr on|off] [--rts on|off] [--break on|off]
serial console <h> [--baud N]                 # raw terminal; C-a C-x quits
```

| option | default | meaning |
| --- | --- | --- |
| `open --baud` | 9600 | the baud rate |
| `read --bytes N` | | stop after N bytes |
| `read --until HEX` | | stop once these bytes are seen, included (`0d0a`, `0x0d 0x0a` and `0d:0a` all work) |
| `read --timeout-ms N` | 1000 | stop after this long without data; `0` is no limit |
| `read --hex` | | one line of space-separated hex instead of raw bytes |
| `read --follow` | | stream until `^C`, with no limit |
| `console --baud` | 115200 | the baud rate when the console opens a closed port |

- **Nothing is lost between reads:** from `open`, the page reads the port into a 1 MiB buffer; when nobody reads in time, the oldest bytes are dropped and a progress line says how many.
- **`console`** is a raw terminal, like picocom. Every key goes to the device, `^C` included; **C-a C-x** quits, **C-a C-a** sends one C-a.
- **Limits:** one read at a time per port; a read without `--follow`, or a write, is at most 4 MiB.
- **Who may:** `write`, `signals set` and typing in `console` need root; the rest is for `dialout`.

### Device nodes

Every granted serial port is also a Linux character device, so ordinary tools work unchanged:

```sh
cat /dev/ttyUSB0
stty -F /dev/ttyUSB0 115200 raw
sudo picocom -b 115200 /dev/ttyACM0
```

- **Names:** `/dev/ttyUSB<n>` for USB-UART bridges (FTDI, Silicon Labs, WCH, Prolific), `/dev/ttyACM<n>` for every other port, plus `/dev/serial/by-id/usb-<vid>_<pid>-if00` links. `serial list` shows each port's node.
- **Permissions:** `root:dialout 0640`. A `dialout` member may read and set the speed; opening for writing, as `screen`, `picocom` and pyserial do, and setting DTR, RTS or break need root.
- **One user at a time:** while a node is open, `serial` can't use that port, and the other way round.

## esptool

slicc 6's `esptool`, on esptool-js, with Python esptool's spellings too: `write-flash` and `write_flash`, `--erase-all` and `--erase_all`, `chip_info` and `id` for `chip_id`, `--flag=value`.

```
esptool [-p H] [-b N] [-c CHIP] <subcommand> [args]
esptool chip_id                               # chip type, features, crystal, MAC
esptool read_mac                              # MAC: 24:0a:c4:12:34:56
esptool flash_id                              # manufacturer, device, flash size
esptool read_reg <addr>                       # 0x3ff5a004 = 0xc4123456
esptool read_flash <addr> <size> <file>       # Wrote <n> bytes to <file>
esptool erase_flash                           # flash erased
esptool erase_region <addr> <size>            # region erased (4 KiB aligned)
esptool write_flash [-e] <addr> <file>...     # flash written
esptool run                                   # running app
```

| flag | default | meaning |
| --- | --- | --- |
| `-p`, `--port` | | a serial handle (`serial1`); without it, esptool runs `serial request` first (`--vid` and `--pid` filter it) |
| `-b`, `--baud` | 115200 | the baud rate once the stub runs |
| `-c`, `--chip` | `auto` | the chip expected (`esp32`, `esp32s3`, `ESP32-C3`, …); another chip fails before anything runs |
| `-e`, `--erase`, `--erase-all` | | `write_flash` erases the whole chip first |

- **Firmware** is read from SLICC's file system. Segments go in address order, don't overlap, and are at most 16 MiB; nothing past the flash size is written, read or erased.
- **Checked:** every write and read is compared with the chip's own checksum, and fails if they differ.
- **Output:** stdout gets slicc 6's lines; esptool-js's progress (`Writing at 0x10000... (40%)`) goes to stderr.
- **Needs root:** every subcommand resets the chip, and starts its app again at the end, so an agent runs `sudo esptool …`.
- **Interrupting** skips the final reset, so the chip stays in its bootloader; `esptool --port serial1 run` starts the app.

## usb

WebUSB. Chrome refuses to claim protected interface classes (HID, audio, …), and that error passes through.

```
usb list                                   # usb1  0x2341:0x0043  Arduino LLC Arduino Uno serial=UNO1 [open]
usb request [--vid N] [--pid N] [--class N] [--subclass N] [--protocol N] [--serial S]
usb open <h>
usb close <h> [--force]
usb reset <h> [--force]
usb select-config <h> <n>
usb claim <h> <iface> [--wait]
usb release <h> <iface>
usb control-in <h> <len> [--request-type …] [--recipient …] [--request N] [--value N] [--index N] [--raw]
usb control-out <h> [setup flags]          # stdin
usb transfer-in <h> <ep> <len> [--raw] [--follow]
usb transfer-out <h> <ep>                  # stdin
usb clear-halt <h> <in|out> <ep>
```

- **Claims are exclusive** per interface and belong to the agent or user who made them, even through `sudo`. Transfers need your claim on the endpoint's interface; `claim --wait` queues for it, and `--force` closes or resets a device someone else has claimed.
- **Output:** IN data prints as hex, or bytes with `--raw`; OUT data comes from stdin, at most 4 MiB.
- **Who may:** `select-config`, `reset`, `clear-halt`, `transfer-out` and every `control-*` need root; the rest is for `plugdev`.

## hid

WebHID. Chrome itself refuses keyboards, mice and other protected usages, with its own message. There is no `/dev/hidraw*`.

```
hid list                                   # hid1  0x320f:0x5044  0xff60:0x0061  Nano Pad [open]
hid request [--vid N] [--pid N] [--usage-page N] [--usage N]
hid open <h>
hid close <h>
hid watch <h>                              # streams input reports until ^C
hid send <h> <report-id>                   # stdin
hid query <h> <report-id> [--timeout N] [--raw]
hid feature-send <h> <report-id>           # stdin
hid feature-get <h> <report-id> [length] [--raw]
```

- **One handle per interface:** `list` shows each interface's usage page and usage, so a keyboard's raw-HID interface is easy to tell apart.
- **`watch`** prints one `<reportId> <hex bytes>` line per input report. **`query`** is VIA-style: send one report, print the first reply (`--timeout`, default 1000 ms).
- **Who may:** `send`, `feature-send`, `feature-get` and `query` need root; the rest is for `plugdev`. A report is at most 64 KiB.

## ble

Web Bluetooth as a GATT client only: no scanning, no advertising, no peripheral role and no Bluetooth Classic. Chrome refuses blocklisted services (HID over GATT among them) with its own message.

```
ble list                                   # ble1  Polar H10 [connected]
ble request [--service <name|uuid>]... [--name <n>] [--name-prefix <p>] [--all]
ble connect|disconnect <h>
ble services <h>
ble read <h> <service> <characteristic> [--descriptor D] [--hex|--raw]
printf '\x01' | ble write <h> <service> <characteristic> [--no-response]
ble notify <h> <service> <characteristic> [--count N] [--hex]
```

- **Name the services you need** in `request --service` (Chrome names like `heart_rate`, `0x180d` or full UUIDs): Chrome only lets a program use services listed when the device was chosen.
- **Grants may not survive a reload** where Chrome has no `getDevices()`; choose the device again.
- **`notify`** prints one hex line per value until `^C` or `--count N`.
- **Who may:** `write` needs root, at most 512 bytes; the rest is for `bluetooth`.

## midi

Web MIDI has **no device chooser**: `midi request` asks the browser's one permission prompt, and then every MIDI port on the machine is visible, software synthesizers included. There is no `/dev/midi*` and no virtual port.

```
midi request [--sysex]
midi list                                  # midi1  in  Apple IAC Driver Bus 1 [open]
midi open|close <h>
midi receive <h> [--count N] [--hex|--raw]
printf '\x90\x3c\x7f' | midi send <h>
midi send <h> --hex "90 3c 7f"
```

- **System exclusive** needs `midi request --sysex`; `list` is empty until a request succeeds.
- **`send`** checks the whole message before sending anything, at most 64 KiB. It needs root; the rest is for `audio`.

## The page module

SLICC wires this package for you. To embed the page module in another host, create one, with an optional off switch per kind (`enabled` for serial, `usbEnabled`, `hidEnabled`, `bleEnabled`, `midiEnabled`), and hand its parts to your `/dev/embedder` hook and your kernel:

```js
import { create } from '@ai-ecoverse/slicc-devices/page';

const page = create({ enabled: () => settings.serial !== false });
const kernel = await createKernel({ requests, devices: page.devices });
page.devices.nodes(kernel);
```

- **`kinds`** are the request kinds it answers, each with the kernel policy that enforces the groups and root rule; **`handle(request)`** answers them; **`prompts`** are the **Choose…** prompts for bios's `plugged()`.
- **`ports`** and **`devices.usb`**, **`.hid`**, **`.ble`**, **`.midi`** have `list()`, `close(handle)`, `closeAll()` and `watch(listener)`, for indicators and off switches.
- **Plain ES modules**, no build step. A kind it doesn't know answers `ENOTSUP`.

slicc-bios's [Requests from programs](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder) shows how SLICC wires it; [slicc-capture](https://github.com/ai-ecoverse/slicc-capture#install) is another page module built the same way.

## Where next

- [slicc-bios Devices](https://github.com/ai-ecoverse/slicc-bios#devices): the user's side, with the settings, the chip and the messages people see.
- [slicc-kernel Filesystem](https://github.com/ai-ecoverse/slicc-kernel#filesystem): `/dev/embedder`, embedder device nodes, `/sys` and `sudo`, which this package relies on.
- [slicc-shared-web Pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline): the CI every ai-ecoverse repo runs.

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- `npm run lint`: Biome and the other [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web#rules-every-repo-follows) checks.
- `npm test`: the integration tests in [`test/integration/`](test/integration), which specify the behaviour. No test touches a real device: [`fake-devices.mjs`](test/integration/fake-devices.mjs) fakes the browser's device APIs and [`fake-esp.mjs`](test/integration/fake-esp.mjs) an ESP ROM loader. The command tests run the real commands on `@ai-ecoverse/slicc-kernel/node`; the browser rows run in Chrome on CI only.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`.

CI is [`.github/workflows/ci.yml`](.github/workflows/ci.yml) on slicc-shared-web's pipeline: lint, integration tests and AI reviews on each pull request, and semantic-release to npm from `main`.

## License

Apache-2.0
