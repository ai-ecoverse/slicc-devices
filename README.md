# slicc-devices

Talk to hardware from SLICC: serial boards (Arduino, Raspberry Pi Pico, ESP32), USB and HID devices, Bluetooth LE sensors and MIDI instruments. Commands such as `serial`, `usb`, `hid`, `ble`, `midi` and `esptool` drive them through the browser's own device APIs: Web Serial, WebUSB, WebHID, Web Bluetooth and Web MIDI. You need no native driver or helper app.

A small bridge is needed because the [kernel](https://github.com/ai-ecoverse/slicc-kernel) runs commands in a worker, and workers have none of these APIs. So each command asks seven's page over [`/dev/embedder`](https://github.com/ai-ecoverse/slicc-kernel#devembedder), and this package's page module answers there, in the tab where the browser's device chooser can open.

```sh
serial request --vid 0x2e8a
serial open serial1 --baud 115200
printf 'print(1)\r\n' | sudo serial write serial1
serial read serial1 --until 0d0a
serial close serial1
sudo picocom -b 115200 /dev/ttyACM0
sudo esptool --port serial1 write-flash 0x1000 bootloader.bin 0x10000 app.bin
hid request --vid 0x320f --usage-page 0xff60
ble notify ble1 heart_rate heart_rate_measurement
printf '\x90\x3c\x7f' | sudo midi send midi2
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

All of them need Chrome, Edge or Opera on a desktop. In other browsers they answer `ENOTSUP` ([Browsers](#browsers)).

## How access works

- **You pick the device** in the browser's own chooser, or for MIDI in its one permission prompt. When an agent asks, seven's tab shows a **Choose…** item, because the chooser needs a click ([A click is needed](#a-click-is-needed)). There are no other prompts.
- **Reading is for the device's group:** `dialout` for serial, `plugdev` for USB and HID, `bluetooth` for BLE and `audio` for MIDI. The owner and every agent are in these groups. **Writing needs root,** so an agent writes with `sudo`, and its approvals judge that like any other command.
- **Every kind has an off switch** in seven's settings. Turning it off closes that kind's open devices.
- **Device data stays out of errors:** errors, progress lines and logs never carry the bytes read or written.

The full rules are in [Permissions](#permissions). For the user's side (settings, the chip, the messages people see), see slicc-bios's [Devices](https://github.com/ai-ecoverse/slicc-bios#devices).

## Install

slicc-bios bundles `@ai-ecoverse/slicc-devices/page` and registers it on its `/dev/embedder` hook through `plugged()` ([Requests from programs](https://github.com/ai-ecoverse/slicc-bios#requests-from-programs-devembedder)), as it does `@ai-ecoverse/slicc-capture/page`. The package declares `serial`, `esptool`, `usb`, `hid`, `ble` and `midi` in `slicc.commands`, so `pnpm add -g @ai-ecoverse/slicc-devices` puts them in `/usr/bin`.

- **One dependency:** [esptool-js](https://github.com/espressif/esptool-js) 0.7.1 (Apache-2.0, pinned exactly). It brings pako and atob-lite, which its bundle already contains. Seven installs it beside the package.
- **slicc-kernel 1.183.0 or later** (`engines.slicc-kernel`). That version brings `/dev/embedder`, `session: false` in a kind's policy (which keeps writes root's), and the embedder's [device nodes](#device-nodes) (`kernel.devices`, client protocol 1.18). An older kernel refuses the command with exit 126.

To embed the page module yourself, see [The page module](#the-page-module).

## Where next

- [slicc-bios Devices](https://github.com/ai-ecoverse/slicc-bios#devices): how seven wires this package, with its switches, chip and errors.
- [slicc-kernel `/dev/embedder`](https://github.com/ai-ecoverse/slicc-kernel#devembedder), [Embedder devices](https://github.com/ai-ecoverse/slicc-kernel#embedder-devices) and [Sudo](https://github.com/ai-ecoverse/slicc-kernel#sudo): the request channel, the device nodes and the root rule this package relies on.
- [slicc-capture](https://github.com/ai-ecoverse/slicc-capture#the-page-module): another page module built the same way.
- [Development](#development): how to run the tests.

## Reference

The rest of this README is the contract: every command, kind, policy, header, reply and error. The code and the CI reviewers check against it.

## Commands

`serial` keeps slicc 6's syntax and output, plus `read --follow` and `console`; `usb` and `hid` keep slicc 6's, and `usb` adds `transfer-in --follow`; `ble` and `midi` are new. All six share:

- **Exit codes:** 0 on success; 1 on an error, as `<cmd>: <message>` (the page's, see [Errors](#errors)); 2 on a usage error, as `<cmd>: <what> (see <cmd> --help)`. No arguments, `--help` or `-h` print the help and exit 0. `--version` alone prints the package version and exits 0; with other arguments it is a usage error, though `--help` and `-h` still print the help, as with `sccapture`.
- **Outside SLICC** (no page answers): `<cmd>: needs seven's page (no page answers <cmd>.list)`, exit 1; `esptool` names `serial.esptool`, or `serial.request` without `--port`.
- **JS programs:** each is one self-contained ES module, `bin/<cmd>.mjs` (`abi: "js"`): raw terminals, reads that run while writes go out, `--hex` and the argument checks are far simpler in JS than in `sh`. It opens `/dev/embedder` with `ctx.open`, and one request per open description runs alongside the others.

```
serial list                                   # serial1  0x2e8a:0x0005 [open]
serial request [--vid N] [--pid N]            # hex or decimal; prints the row
serial open <h> [--baud N] [--data-bits 7|8] [--stop-bits 1|2] [--parity none|even|odd] [--flow-control none|hardware] [--buffer-size N]
serial close <h>
serial read <h> [--bytes N] [--until HEX] [--timeout-ms N] [--hex] [--follow]
serial write <h>                              # stdin; prints "<n> bytes written"
serial signals <h> get                        # cts=1 dcd=0 dsr=1 ri=0
serial signals <h> set [--dtr on|off] [--rts on|off] [--break on|off]
serial console <h> [--baud N]                 # opens if closed; raw terminal; C-a C-x quits
```

- **`list`:** one row per port the page knows and the browser still has, in handle order: the handle, a tab, `0x<vid>:0x<pid>` (USB), `(bluetooth <class id>)` or `(native serial)`, ` [open]` when open, then a tab and the [device node](#device-nodes) if it has one (`serial1	0x0403:0x6001 [open]	/dev/ttyUSB0`). slicc 6's columns are unchanged. With none, `no granted serial ports`.
- **`request`:** the browser's chooser, filtered by `--vid` and `--pid` (hex with `0x` or decimal; `--pid` needs `--vid`); prints the chosen port's row. A port granted before keeps its handle. See [A click is needed](#a-click-is-needed).
- **`open`:** `--baud` defaults to 9600, slicc 6's default. A second `open` fails until `close`.
- **`close`:** closing a closed port succeeds.
- **`read`:** the bytes raw to stdout, or one line of space-separated hex with `--hex`. It stops after `--bytes N`, once the `--until` bytes are seen (included; `0d0a`, `0x0d 0x0a` and `0d:0a` all work), or after `--timeout-ms` (default 1000; `0` is no limit) without data. The rest stays buffered for the next read. `--follow` streams until the request ends, uncapped, one hex line per chunk with `--hex`, and takes no `--bytes`, `--until` or `--timeout-ms`.
- **`write`:** sends stdin; prints `<n> bytes written` once the port has taken it.
- **`signals`:** `get` prints `cts=1 dcd=0 dsr=1 ri=0`; `set` sets at least one output signal (`on`, `true`, `1`, `off`, `false`, `0`).
- **`console`:** a raw terminal on the port, like picocom; it needs a terminal on stdin. A closed port is opened at `--baud` (default 115200) and closed on the way out; an open one stays open at its own settings. Output goes to the terminal as it comes, and every key goes to the device, `^C` included (a byte in raw mode, so a REPL gets its interrupt). **C-a C-x** quits with 0; **C-a C-a** sends one C-a. It is one `serial.read` with `follow` plus `serial.write`s for typed keys, at most one in flight and the rest coalesced. A write refused with `EACCES` prints `serial: writes need root: sudo serial console <h>` once, drops what is typed and keeps reading. When the port closes it prints `serial: <h> was closed` and exits 0; when the port goes away it says why and exits 1.
- **^C:** a `SIGINT` during `read`, `read --follow` or `console` ends the request and exits 130, with no error line.
- **Progress:** the page's progress lines reach stderr as `serial: <line>`, such as `serial: waiting for a click in seven's tab: choose a serial port` and `serial: serial1: 512 bytes dropped (nobody read in time)`.
- **Limits:** a read without `--follow` or a write over 4 MiB fails before anything is asked: `serial: read --bytes exceeds 4 MiB limit`, `serial: write payload exceeds 4 MiB limit`.
- **Writes need root:** `serial.write` and `serial.control` are root's; anyone else gets `serial: serial.write is not allowed for this user (writes need root: sudo serial write serial1)`. A user outside `dialout` gets the same for every subcommand (`serial: serial.list is not allowed for this user`).

## Permissions

- **The only prompt is the browser's own:** the device chooser, plus one item in seven's tab when the chooser needs a click that isn't there. No per-agent, per-session or per-operation prompt, and none extra for flashing, erasing or the like. Nothing skips the chooser, neither an extension nor CDP.
- **Kernel permissions do the rest:** each kind carries a policy in `kinds`, which the kernel checks before the page sees the request. Reading is for the device's group: `dialout` for serial, `plugdev` for USB and HID, `bluetooth` for Bluetooth LE, `audio` for MIDI. Writing needs root, which for an agent means `sudo`, judged as for any command. The owner and every agent are in these groups by default, and the person's own terminal is root.
- **Grants:** only the browser's own (`getPorts()` and the like); this package lists or forgets nothing beyond them. Enterprise-policy pre-grants are used as they come; seven never sets such policy.
- **The off switch:** each kind has a switch in seven's settings, beside Camera, Microphone and Screen. Off refuses that kind's requests, closes its open ports, and cancels opens and chooser requests in flight, with the same `EACCES` as a request made while it is off. A chooser grant that arrives while it is off is not registered; the browser's grant stands, so once it is on again the next `getPorts()` sync lists that port closed.
- **No device data in errors:** errors, progress lines and logs never carry the bytes read from or written to a device.

## Browsers

| browser | |
| --- | --- |
| Chrome, Edge, Opera on a desktop | Web Serial, WebUSB, WebHID, Web Bluetooth and Web MIDI |
| Firefox, Safari, any browser on iOS | none of them: every kind answers `ENOTSUP` (Firefox needs an add-on for MIDI) |

## The page module

`@ai-ecoverse/slicc-devices/page` is plain ES modules with no build step, which run in Chrome and load in Node. `page/index.mjs` imports `page/usb.mjs`, `page/hid.mjs`, `page/ble.mjs` and `page/midi.mjs` up front, and `page/esptool.mjs` (`import('./esptool.mjs')`) only when a `serial.esptool` request comes, so seven's boot doesn't grow. That one imports esptool-js's self-contained `esptool-js/bundle.js` (no imports of its own, no `eval`, nothing fetched) from the installed package: seven's service worker resolves the bare specifier to `node_modules/esptool-js/bundle.js`, and nothing loads from a CDN.

```js
import { create } from '@ai-ecoverse/slicc-devices/page';

const page = create({
  enabled: () => settings.serial !== false,
  usbEnabled: () => settings.usb !== false,
  hidEnabled: () => settings.hid !== false,
  bleEnabled: () => settings.ble !== false,
  midiEnabled: () => settings.midi !== false,
});
const kinds = { ...page.kinds };
const handlers = { ...plugged(page, page.prompts) };
page.ports.watch(serialIndicator);
page.devices.usb.watch(usbIndicator);
page.devices.hid.watch(hidIndicator);
page.devices.ble.watch(bleIndicator);
page.devices.midi.watch(midiIndicator);
const kernel = await createKernel({ requests, devices: page.devices });
page.devices.nodes(kernel);
```

- **The exports:** `kinds`, the kinds it answers with their policies; `prompts`, bios's `plugged()` prompts for `serial.request`, `usb.request`, `hid.request`, `ble.request` and `midi.request`; `ports`, for seven's serial indicator and off switch; `handle(request)`, a [`/dev/embedder` hook](https://github.com/ai-ecoverse/slicc-kernel#devembedder)'s `handle`, which gets the kernel's `{ kind, options, body, stamp, signal, progress }`; `devices`, the [device nodes](#device-nodes)' hook, with `devices.usb`, `devices.hid`, `devices.ble` and `devices.midi`; `create(overrides)`, which returns another `{ kinds, prompts, ports, handle, devices }` with its own handles; and the default export, the same five.
- **`create`'s overrides:** `enabled` (serial), `usbEnabled`, `hidEnabled`, `bleEnabled` and `midiEnabled`, on by default, each asked before a request and again after each await that could race that kind's off switch; `navigator`, which replaces the page's own; and `esptool`, a function that loads `page/esptool.mjs` (for tests).
- **`prompts['serial.request']`, `['usb.request']`, `['hid.request']`, `['ble.request']`:** `null` when the request was typed in a terminal while the user is active (bios's `typed && active` rule: every tag of the stamp is `{ kind: 'user', where: 'terminal:…' }`, and `navigator.userActivation.isActive`), so bios calls `handle` at once, inside the keystroke's activation. Otherwise the progress line `waiting for a click in seven's tab: choose a serial port` (`… choose a USB device`, `… choose a HID device`, `… choose a Bluetooth device`), then the prompt bios shows, with Choose… / Cancel and that kind's dismissed and late messages. `null` too when that kind's switch is off or the API is missing, so `handle` refuses at once.
- **`prompts['midi.request']`:** always `null`, since Chrome's MIDI permission prompt needs no user activation; `handle` sends `waiting for the browser's MIDI permission prompt in seven's tab` and calls `navigator.requestMIDIAccess` directly. No other kind prompts.
- **`ports`** is serial's live list; **`devices.usb`**, **`.hid`**, **`.ble`** and **`.midi`** have its shape (`list()`, `close(handle)`, `closeAll()`, `watch(listener)`), with:

  | | info row | chip text | `closeAll` fails in-flight work with |
  | --- | --- | --- | --- |
  | `usb` | `opened` | `USB device open · usb1 (0x2341:0x0043 Arduino Uno)` | `USB devices are off in seven's settings`, by bumping an epoch, for opens, requests and transfers |
  | `hid` | | `HID device open · hid1 (0x320f:0x5044 Nano Pad)` | `HID devices are off in seven's settings`, aborting opens, requests and watches |
  | `ble` | `connected` | `Bluetooth device connected · ble1 (Polar H10)` | `Bluetooth devices are off in seven's settings`, disconnecting every device and aborting requests, connects and notifications |
  | `midi` | | `MIDI port open · midi2 (IAC Driver Bus 1)` | `MIDI devices are off in seven's settings`, closing every open port and aborting requests, opens and receives |

  `devices.usb.watch` also gets `claim-lost` when a forced close or reset displaces a holder.
- **A kind it doesn't know:** `handle` rejects with a `NotSupportedError` `slicc-devices does not answer <kind>`, which the kernel turns into `ENOTSUP`. A kind the hook doesn't list never reaches it: the kernel answers `ENOTSUP` itself.

## Serial

### Kinds

Every request but `serial.list` and `serial.request` names its port with `handle` (`serial<N>`). A "JSON" reply is one UTF-8 JSON value with no trailing newline.

| kind | policy (`kinds`) | header | body | reply |
| --- | --- | --- | --- | --- |
| `serial.list` | `{ group: 'dialout', session: false }` | — | — | JSON `[{ handle, usbVendorId?, usbProductId?, bluetoothServiceClassId?, open, node? }]`, in handle order (`node` while the port has a [device node](#device-nodes)) |
| `serial.request` | the same | `filters`: `[{ usbVendorId?, usbProductId?, bluetoothServiceClassId? }]` (may be empty; `usbProductId` needs `usbVendorId`) | — | JSON of the chosen port, as one `list` entry |
| `serial.open` | the same | `handle`, `baudRate` (required, a positive integer), `dataBits` (7, 8), `stopBits` (1, 2), `parity` (`none`, `even`, `odd`), `flowControl` (`none`, `hardware`), `bufferSize` | — | empty |
| `serial.read` | the same | `handle`, `bytes` (stop after N), `until` (hex; stop once seen, included), `timeout` (ms without data before the end; default 1000; `0` is none), `follow: true` (no cap and no timeout, and none of the three: stream until the request ends) | — | a byte stream |
| `serial.signals` | the same | `handle` | — | JSON `{ clearToSend, dataCarrierDetect, dataSetReady, ringIndicator }` |
| `serial.close` | the same | `handle` | — | empty; closing a closed port succeeds |
| `serial.write` | `{ session: false }` (root only) | `handle` | the bytes | the count written, in decimal |
| `serial.control` | `{ session: false }` | `handle`, `dataTerminalReady?`, `requestToSend?`, `break?` (booleans, at least one) | — | empty |
| `serial.esptool` | `{ session: false }` | `handle`, `op`, `baud` (default 115200), `chip?`, and the op's arguments (see [esptool](#esptool)) | `write_flash`: the segments' bytes, in order | text lines; `read_flash`: the bytes, streamed |

`session: false` drops the session's own user (the user a terminal or a connection runs as, such as a cone) from the kernel's allow-list, so `serial.write`, `serial.control` and `serial.esptool` are root's alone (for an agent, `sudo`), and the other kinds are for root and `dialout` (gid 20).

### Handles

- `serial1`, `serial2`, … are numbered in the order the page first sees a port: from `getPorts()` at the first request, then as the chooser grants ports and they connect.
- A handle lasts for the page's lifetime, in the tab whose page answers: another seven tab numbers its own, and opening a port that tab holds open fails.
- **Re-enumeration:** a granted port that disconnects and comes back with the same `usbVendorId:usbProductId` (an esptool reset, through `connect` or `getPorts()`) takes its old handle back, closed, but only when exactly one gone handle has those ids. With two or more it gets a new handle, as does a port picked in the chooser (`serial.request`), so a second board with the same ids never takes over another's handle.
- **Unplugged:** an open port that vanishes closes, and its reads end with `EIO` (`serial1 was unplugged`), as does any request for its handle until it comes back.

### Reading

- From `open`, the page reads the port continuously into a 1 MiB buffer, so data isn't lost between `read` requests.
- When the buffer is full the oldest bytes are dropped, reported with `progress('serial1: <n> bytes dropped (nobody read in time)')`: at once while a read is attached (a `follow` read or `console` included; further drops are added up and reported at most every 250 ms), else when the next `read` starts.
- A `read` takes from the buffer, then from the port, as the program reads its reply: the page's stream has no queue of its own, so `/dev/embedder` paces it by the program. One `read` at a time per handle; a second fails (`another read is in progress on serial1`). What a read doesn't take stays buffered.
- A `read` ends at end of file when the port closes, and with an error when it is unplugged. Ending the request (`^C`, closing the description) ends the read and leaves the rest buffered.

### Device nodes

With slicc-kernel 1.183.0 or later, every granted port is also a Linux character device ([Embedder devices](https://github.com/ai-ecoverse/slicc-kernel#embedder-devices)), so ordinary tools work unchanged:

```sh
cat /dev/ttyUSB0
stty -F /dev/ttyUSB0 115200 raw
sudo screen /dev/ttyUSB0 115200
sudo picocom -b 115200 /dev/ttyACM0
```

- **Wiring:** bios passes `devices` to `createKernel({ devices })` (and to a client's `kernel.connect({ devices })` when its page answers) and calls `devices.nodes(kernel)` once the kernel is up. `nodes` returns `{ stop() }`, which removes every node it added, and throws a `TypeError` (`this kernel has no devices (slicc-kernel 1.183.0 or later)`) for a kernel without `kernel.devices`.
- **Names:** `/dev/ttyUSB<n>` for the USB-UART bridges (FTDI `0x0403`, Silicon Labs `0x10c4`, WCH `0x1a86`, Prolific `0x067b`), `/dev/ttyACM<n>` for every other port (CDC-ACM boards such as a Pico, an Arduino or an ESP32-S3's native USB, and Bluetooth or native ports), numbered in handle order within each family and kept for the page's lifetime.
- **Links:** `/dev/serial/by-id/usb-<vid>_<pid>-if00` (four lowercase hex digits each) for a USB port, and `-if00-1`, `-if00-2`, … for further ports with the same ids, in handle order: Web Serial gives no serial number to tell them apart. A port without USB ids has no link.
- **When:** a node is added when the page first sees a port (at `nodes`, from `getPorts()`, then grants and `connect` events) and removed when it goes away (a `disconnect`, or `getPorts()` no longer listing it). A board that re-enumerates takes back its handle ([Handles](#handles)) and with it its node name and link. A node the kernel refuses (`EEXIST` for a name or link already taken, say) logs one console warning, `slicc-devices: /dev/ttyUSB0 was not added (<the kernel's message>); it is tried again on the next change of ports`, and is tried again whenever a port is granted, connects or goes away.
- **Permissions:** `root:dialout 0640`. A `dialout` member opens a node for reading (`cat`, `head -c`, `stty -F`) and may change its speed and settings on that descriptor (`stty -F /dev/ttyUSB0 115200`), as `serial open --baud` is theirs too; DTR, RTS and break are root's (see `setSignals`). Opening for writing (`O_WRONLY` or `O_RDWR`, as `screen`, `picocom` and pyserial do) needs root, so an agent uses `sudo`, judged as for any command. The kernel checks this before the page hears of the open.
- **Opening:** the kernel calls `devices.open({ path, flags, stamp, signal })`. The page opens the Web Serial port with the node's last settings (9600 8N1, no flow control, for a new node) and answers `{ readable, writable, control }`: `readable` comes from the same 1 MiB buffer `serial read` uses, `writable` goes to the port's writer, and `control` takes the kernel's ops:
  - `configure` (`{ baudRate, dataBits, parity, stopBits, flowControl }`, from `stty`, `tcsetattr` and the like) reopens the port with those settings once writes in flight finish, keeping what is buffered. The same settings again do nothing, so `stty -F /dev/ttyUSB0 115200 raw` is one reopen at 115200. A reopen that fails closes the port, and the call fails.
  - `signals` answers `getSignals()` (`TIOCMGET`); `setSignals` passes DTR, RTS or break to `setSignals()` (`TIOCMBIS`, `TIOCMBIC`, `TIOCMSET`, `TIOCSBRK`, `TIOCCBRK`). Those lines reset many boards, so, as `serial.control` is root's, `setSignals` needs a node opened for writing; opened for reading only it fails with `EACCES` (`/dev/ttyUSB0 is open for reading only: DTR, RTS and break need it open for writing (sudo)`), where Linux would let any reader set them.
  - `flush` with `input` drops what is buffered; Web Serial has nothing to flush on the way out.
  - `close` (the last descriptor closed) closes the port. The kernel cancels `readable` first, ending a read waiting for data; the port stays the node's until this `close`.
  - Any other op fails with a `TypeError` (`EIO`).
- **One user at a time:** a node and the `serial` command exclude each other. While a node is open, `serial list` shows the port ` [open]` and every `serial.*` request for it but `serial.list` and `serial.request` fails with `serial1 is open as /dev/ttyUSB0`. While `serial` holds the port or esptool runs on it, opening the node fails with `serial1 is open in serial (serial close serial1)` or `serial1 is in use by esptool`, a `NoModificationAllowedError` that slicc-kernel 1.191.0 and later map to `EBUSY` (`cat: /dev/ttyUSB0: Resource busy`; older kernels give `EIO`). A second open of the node itself is the kernel's own `EBUSY`.
- **Hanging up:** Close in seven (`ports.close`) and the Serial ports switch (`closeAll`) close the port under an open node: its reads end (a hangup, `read` returns 0) and its writes fail with `EIO` (`serial1 was closed in seven`). An open in flight when the switch goes off fails with `EACCES` and leaves the port closed, and while it is off every open fails the same way (`serial ports are off in seven's settings`). An unplug ends the reads with `EIO` (`serial1 was unplugged`) and removes the node, so the kernel fails every call on it with `EIO`.
- **Indicator:** an open node is an open port for `ports.watch`, with `node` in the event; bios's chip reads `serial1 (/dev/ttyUSB0)`.
- **`/sys/class/tty`:** with slicc-kernel 1.191.0 or later, each node is in [`/sys/class/tty`](https://github.com/ai-ecoverse/slicc-kernel#sys), which pyserial's `list_ports` walks. A USB port's node is added with `sys: { idVendor, idProduct }` (its `usbVendorId` and `usbProductId`), so `/sys/class/tty/<node>/device` is a USB device's: for `ttyUSB<n>` the `usb-serial` port, whose parent is the interface (`1-<n+1>:1.0`), for `ttyACM<n>` that interface (`2-<n+1>:1.0`) itself; the interface's parent has `idVendor` and `idProduct` (`0403`, `6001`). Web Serial gives no manufacturer, product or serial number, so there are no `manufacturer`, `product` or `serial` files. A port without USB ids gets no `sys`: it is in `/sys/devices/virtual/tty` with no `device`. Node `serialport`'s list asks `udevadm`, which the kernel doesn't have yet.

### Writing

The page takes the whole body first, at most 4 MiB, so a write over the limit passes nothing to the port. It then hands the bytes to the port's writer through `writer.ready` as fast as the port takes them, while the kernel's 1 MiB window holds a fast writer back. The reply comes once the port has taken the last byte. Writes to one port run one after another.

### Limits

A read without `follow` (`bytes` over 4 MiB, or 4 MiB without `bytes`) or a write over 4 MiB fails with a `QuotaExceededError` (`EIO`).

### Errors

The page throws a `DOMException` (or a `TypeError` for a bad header), and the kernel maps it.

| case | name | errno | message |
| --- | --- | --- | --- |
| unknown handle | `NotFoundError` | `ENOENT` | `unknown serial handle 'serial9'` |
| the chooser was cancelled, or the prompt dismissed | `NotAllowedError` | `EACCES` | `no serial port was chosen` |
| nobody clicked | `NotAllowedError` | `EACCES` | `nobody clicked within 5 min` |
| the chooser was called without a user activation | `NotAllowedError` | `EACCES` | `choosing a serial port needs a click in seven's tab` |
| Web Serial is missing | `NotSupportedError` | `ENOTSUP` | `this browser has no Web Serial (use Chrome, Edge or Opera on a desktop)` |
| not open | `InvalidStateError` | `EIO` | `serial1 is not open (serial open serial1 --baud N)` |
| open already | `InvalidStateError` | `EIO` | `serial1 is already open` |
| busy elsewhere | `InvalidStateError` | `EIO` | `serial1 is open in another tab or program` |
| a second read | `InvalidStateError` | `EIO` | `another read is in progress on serial1` |
| open as a device node | `InvalidStateError` | `EIO` | `serial1 is open as /dev/ttyUSB0` |
| in use by esptool | `NoModificationAllowedError` | `EBUSY` (`EIO` before slicc-kernel 1.191.0) | `serial1 is in use by esptool` |
| a device node open while `serial` holds the port | `NoModificationAllowedError` | `EBUSY` (`EIO` before slicc-kernel 1.191.0) | `serial1 is open in serial (serial close serial1)` |
| closed in seven | `InvalidStateError` | `EIO` | `serial1 was closed in seven` |
| unplugged | `InvalidStateError` | `EIO` | `serial1 was unplugged` |
| over 4 MiB | `QuotaExceededError` | `EIO` | `a serial read is at most 4 MiB without follow`, `a serial write is at most 4 MiB` |
| a bad header | `TypeError` | `EIO` | `invalid baudRate: 0`, `invalid until: "abc"`, `follow takes no bytes, until or timeout`, … |
| turned off | `NotAllowedError` | `EACCES` | `serial ports are off in seven's settings` |

### A click is needed

`navigator.serial.requestPort`, like the USB, HID and Bluetooth choosers, needs a user activation.

- **Typed in a terminal while the user is active:** `prompts` answers `null`, and the page calls `requestPort` at once, inside the keystroke's activation.
- **Otherwise** (an agent, a script, a stale activation): the page sends `progress("waiting for a click in seven's tab: choose a serial port")` and bios shows the prompt `prompts` answers, whose **Choose…** button is the user activation: `handle` calls `requestPort` inside that click. Cancel gives `no serial port was chosen`; no click within 5 minutes gives `nobody clicked within 5 min` (`EACCES`, bios's `late`).

## usb

WebUSB. Chrome refuses to claim its protected interface classes (HID, audio, …), and that error passes through.

```
usb list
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

- **`list`:** one row per granted device, in handle order: `usb1	0x2341:0x0043	Arduino LLC Arduino Uno serial=UNO1 [open]`. With none, `no granted USB devices`. Vendor and product names are what Chrome gives.
- **`request`:** the browser's chooser, filtered by the flags (hex or decimal; `--pid` needs `--vid`); see [A click is needed](#a-click-is-needed), with the progress line `waiting for a click in seven's tab: choose a USB device`.
- **`open` / `close` / `reset`:** `close` and `reset` refuse while another consumer holds a claim, unless `--force`, which emits `claim-lost` to the displaced holder.
- **`claim` / `release`:** exclusive per `(handle, interface)`. The holder is the originating principal, and survives `sudo` (tags stay with the process; the effective uid does not): `agent:<agentId>` when the stamp's tags carry an agent tag, else `user` for a user (terminal) tag, else `uid:<n>` for an untagged process. Two agents at the same uid are different holders. Another principal's claim without `--wait` fails with `usb1 is claimed by <holder> (usb claim --wait …)`, the only case with the `--wait` hint. `--wait` queues FIFO until the holder releases or the request ends.
- **`control-*` / `transfer-*`:** a hex dump by default, `--raw` for bytes. `transfer-in --follow` streams repeated IN transfers until interrupted. OUT and control-out take stdin whole first (at most 4 MiB). `transfer.in`, `transfer.out`, `clear-halt`, and `control` with recipient `interface` or `endpoint`, need the caller's claim on that interface, found by endpoint address and direction on the active alternate (OUT 1 and IN 1 can live on different interfaces). Unclaimed: `usb1 interface 0 is not claimed (usb claim usb1 0)`; held by another: `usb1 is claimed by <holder>` (no `--wait` hint). Recipient `device` or `other` needs no claim. Stalled or babble results are rejected without returning device bytes.
- **Who may:** `select`, `reset`, `clear-halt`, `transfer.out` and every `control` need root (`sudo usb …`); list, request, open, close, claim, release and transfer-in are for `plugdev`.

### Kinds

| kind | policy | header | body | reply |
| --- | --- | --- | --- | --- |
| `usb.list` | `{ group: 'plugdev', session: false }` | — | — | JSON `[{ handle, vendorId, productId, productName?, manufacturerName?, serialNumber?, deviceClass, opened, configuration?, interfaces }]` |
| `usb.request` | the same | `filters: [{ vendorId?, productId?, classCode?, subclassCode?, protocolCode?, serialNumber? }]` | — | JSON of the chosen device |
| `usb.open` / `usb.close` | the same | `handle`; `close` also `force?` | — | empty |
| `usb.claim` / `usb.release` | the same | `handle`, `interface`, `wait?` on claim | — | empty |
| `usb.transfer.in` | the same | `handle`, `endpoint`, `length`, `follow?` | — | bytes (a stream of transfers when `follow`); needs the caller's claim on the endpoint's interface |
| `usb.select` / `usb.reset` / `usb.clear-halt` | `{ session: false }` | `handle`; select `configuration`; clear-halt `direction` (`in`/`out`) and `endpoint`; reset `force?` | — | empty; clear-halt needs the caller's claim on the endpoint's interface |
| `usb.transfer.out` | `{ session: false }` | `handle`, `endpoint` | the bytes | the count written; needs the caller's claim on the endpoint's interface |
| `usb.control` | `{ session: false }` | `handle`, setup fields; `length` for IN | OUT body | IN bytes, or the count written; recipient `interface`/`endpoint` needs the caller's claim |

Handles are `usb1`, `usb2`, … for the page's lifetime. A device that disconnects and reconnects with the same vid:pid and serial takes its handle back.

### Errors

| case | name | errno | message |
| --- | --- | --- | --- |
| unknown handle | `NotFoundError` | `ENOENT` | `unknown usb handle 'usb9'` |
| chooser cancelled | `NotAllowedError` | `EACCES` | `no USB device was chosen` |
| no WebUSB | `NotSupportedError` | `ENOTSUP` | `this browser has no WebUSB (use Chrome, Edge or Opera on a desktop)` |
| claimed | `NoModificationAllowedError` | `EBUSY` (`EIO` before slicc-kernel 1.191.0) | `usb1 is claimed by agent:cone (usb claim --wait ...)` |
| not claimed | `NoModificationAllowedError` | `EBUSY` (`EIO` before slicc-kernel 1.191.0) | `usb1 interface 0 is not claimed (usb claim usb1 0)` |
| stall / babble | `NetworkError` | `EIO` | `The transfer stalled.` / `The transfer babble.` |
| busy elsewhere | `NoModificationAllowedError` | `EBUSY` (`EIO` before slicc-kernel 1.191.0) | `usb1 is open in another tab or program` |
| over 4 MiB | `QuotaExceededError` | `EIO` | `a usb transfer is at most 4 MiB` |
| turned off | `NotAllowedError` | `EACCES` | `USB devices are off in seven's settings` |

## hid

WebHID. Chrome itself refuses keyboards, mice and other protected usages, and that refusal passes through with Chrome's text. This package does not provide `/dev/hidraw*`.

```
hid list
hid request [--vid N] [--pid N] [--usage-page N] [--usage N]
hid open <h>
hid close <h>
hid watch <h>                              # streams until ^C
hid send <h> <report-id>                   # stdin
hid query <h> <report-id> [--timeout N] [--raw]
hid feature-send <h> <report-id>           # stdin
hid feature-get <h> <report-id> [length] [--raw]
```

- **`list`:** one row per granted device, in handle order: `hid1	0x320f:0x5044	0xff60:0x0061	Nano Pad [open]`. The `usagePage:usage` column is the first collection's top-level pair when Chrome gives one, so a VIA/QMK keyboard's raw-HID interface stays distinguishable from its keyboard interface. With none, `no granted HID devices`.
- **`request`:** the browser's chooser, filtered by the flags (hex or decimal; `--pid` needs `--vid`). WebHID returns every granted interface for the pick; each gets its own handle and its own line, the one matching `--usage-page` / `--usage` first. See [A click is needed](#a-click-is-needed); the progress line is `waiting for a click in seven's tab: choose a HID device`.
- **`open` / `close`:** explicit lifecycle. `watch`, `send`, `query`, `feature-send` and `feature-get` open a closed device, since WebHID only delivers `inputreport` and accepts I/O on an open one.
- **`watch`:** streams input reports as `<reportId> <hex bytes>` lines until `^C` (exit 130, no error line). A second watcher on the same handle fails. On the wire each report is one framed record: the report id byte, then the payload.
- **`send` / `feature-send` / `feature-get` / `query`:** the send forms take the payload from stdin (at most 64 KiB). `feature-get` and `query` hex-dump by default; `--raw` emits bytes. `query` is VIA-style: subscribe, send one output report, await the first input report (`--timeout` ms, default 1000), unsubscribe. Sends and feature reports need root (`sudo hid …`); list, request, open, close and watch are for `plugdev`.

### Kinds

| kind | policy | header | body | reply |
| --- | --- | --- | --- | --- |
| `hid.list` | `{ group: 'plugdev', session: false }` | — | — | JSON `[{ handle, vendorId, productId, productName, opened, collections, usagePage?, usage? }]` |
| `hid.request` | the same | `filters: [{ vendorId?, productId?, usagePage?, usage? }]` | — | JSON array of every granted interface from the chooser |
| `hid.open` / `hid.close` | the same | `handle` | — | empty |
| `hid.watch` | the same | `handle` | — | a stream of framed input reports until the request ends |
| `hid.send` / `hid.send-feature` | `{ session: false }` | `handle`, `reportId` | the bytes (at most 64 KiB, taken whole) | empty |
| `hid.receive-feature` | `{ session: false }` | `handle`, `reportId` | — | the feature report bytes |

Handles are `hid1`, `hid2`, … for the page's lifetime. A device that disconnects and reconnects with the same vid:pid, product name and first-collection usage takes its handle back. A multi-interface device (one physical unit, several `HIDDevice` objects) keeps a separate handle per interface.

### Errors

| case | name | errno | message |
| --- | --- | --- | --- |
| unknown handle | `NotFoundError` | `ENOENT` | `unknown hid handle 'hid9'` |
| chooser cancelled | `NotAllowedError` | `EACCES` | `no HID device was chosen` |
| no WebHID | `NotSupportedError` | `ENOTSUP` | `this browser has no WebHID (use Chrome, Edge or Opera on a desktop)` |
| protected usage | `NotAllowedError` | `EACCES` | Chrome's text (e.g. `A device with protected usages was requested.`) |
| busy elsewhere | `NoModificationAllowedError` | `EBUSY` (`EIO` before slicc-kernel 1.191.0) | `hid1 is open in another tab or program` |
| a second watch | `InvalidStateError` | `EIO` | `another watch is in progress on hid1` |
| over 64 KiB | `QuotaExceededError` | `EIO` | `a HID report is at most 64 KiB` |
| turned off | `NotAllowedError` | `EACCES` | `HID devices are off in seven's settings` |

## ble

Web Bluetooth as a GATT client (central) only: no scanning (`requestLEScan`), no advertisements, no peripheral role and no Bluetooth Classic. Grants last one page load unless Chrome offers `getDevices()`, which the module uses when present; otherwise a device is chosen again after a reload. Chrome refuses blocklisted GATT services, characteristics and descriptors (HID over GATT among them) with its own text, which passes through. There is no Linux Bluetooth device node.

```
ble list
ble request [--service <name|uuid>]... [--name <n>] [--name-prefix <p>] [--all]
ble connect|disconnect <h>
ble services <h>
ble read <h> <service> <characteristic> [--descriptor D] [--hex|--raw]
printf '\x01' | ble write <h> <service> <characteristic> [--no-response]
ble notify <h> <service> <characteristic> [--count N] [--hex]
```

- **`list`:** one row per device this page can use, in handle order: `ble1  Polar H10 [connected]`. With none, `no Bluetooth devices`.
- **`request`:** the browser's chooser. `--service` (repeatable; Chrome names such as `heart_rate`, 16-bit `0x180d`, or a full UUID) filters and also sets `optionalServices`, since Chrome only lets a program use services listed there. `--name` / `--name-prefix` match the advertisement; `--all` is `acceptAllDevices` (still taking `--service` for `optionalServices`). Prints `ble1  Polar H10`. See [A click is needed](#a-click-is-needed); the progress line is `waiting for a click in seven's tab: choose a Bluetooth device`.
- **`connect` / `disconnect`:** `gatt.connect()` / `disconnect()`; `services`, `read`, `notify` and `write` connect first when needed. One connect is in flight per device; a close during a pending connect cancels it cleanly.
- **`services`:** primary services, their characteristics (with properties) and descriptors, as one JSON value.
- **`read`:** a characteristic or descriptor value, hex-dumped by default, `--raw` for bytes. UUIDs take Chrome names, 16-bit numbers or full UUIDs.
- **`write`:** stdin whole (at most 512 bytes, the GATT ATT limit), then `writeValueWithResponse`, or `writeValueWithoutResponse` with `--no-response`. Needs root (`sudo ble write …`); list, request, connect, disconnect, services, read and notify are for `bluetooth`.
- **`notify`:** `startNotifications()` and one hex line per value until `^C` (exit 130, no error line) or `--count N`. Indications are the same (Chrome does not tell them apart).
  - One notifier per characteristic: a second fails with `EBUSY`, also while `stopNotifications` is still settling (even after a disconnect or close freed the slot) or an aborted `startNotifications` has not settled.
  - Every end path calls `stopNotifications` and removes the listener. An abort or close that races an in-flight `startNotifications` keeps the slot until start settles, then stops again. Disconnect, close, closeAll and the switch still free that handle's slots if start never settles, and a late halt from the old stream does not touch a newer notifier.
  - A stop that never settles leaves the busy mark after 1 s, so a hung GATT stop cannot stick the characteristic. If it settles later while a newer notifier uses that characteristic, the newer notifier calls `startNotifications` again, so the late stop does not end its values.
  - At most 64 unread values are kept; further ones drop with `progress('<h>: <n> values dropped (nobody read in time)')`.

### Kinds

| kind | policy | header | body | reply |
| --- | --- | --- | --- | --- |
| `ble.list` | `{ group: 'bluetooth', session: false }` | — | — | JSON `[{ handle, id, name?, connected, services? }]` |
| `ble.request` | the same | `filters: [{ services?, name?, namePrefix? }]`, `acceptAllDevices?`, `optionalServices` | — | JSON of the chosen device |
| `ble.connect` / `ble.disconnect` | the same | `handle` | — | empty |
| `ble.services` | the same | `handle` | — | JSON of primary services |
| `ble.read` | the same | `handle`, `service`, `characteristic`, `descriptor?` | — | the bytes |
| `ble.notify` | the same | `handle`, `service`, `characteristic` | — | a stream of framed values until the request ends |
| `ble.write` | `{ session: false }` | `handle`, `service`, `characteristic`, `noResponse?` | the bytes (at most 512, taken whole) | empty |

Handles are `ble1`, `ble2`, … for the page's lifetime. A device seen again with the same `id` takes its handle back.

### Errors

| case | name | errno | message |
| --- | --- | --- | --- |
| unknown handle | `NotFoundError` | `ENOENT` | `unknown ble handle 'ble9'` |
| chooser cancelled | `NotAllowedError` | `EACCES` | `no Bluetooth device was chosen` |
| no Web Bluetooth / adapter off | `NotSupportedError` | `ENOTSUP` | `this browser has no Web Bluetooth (use Chrome, Edge or Opera on a desktop)` |
| service not in `optionalServices` | `NotAllowedError` | `EACCES` | Chrome's text, naming `--service` to add |
| blocklisted GATT | `NotAllowedError` | `EACCES` | Chrome's text |
| disconnect / GATT failure | `NetworkError` / `InvalidStateError` | `EIO` | Chrome's text, or `ble1 was disconnected` |
| operation in progress | `NoModificationAllowedError` | `EBUSY` | `another operation is in progress on <service>:<characteristic>` |
| over 512 bytes | `QuotaExceededError` | `EIO` | `a BLE write is at most 512 bytes` |
| turned off | `NotAllowedError` | `EACCES` | `Bluetooth devices are off in seven's settings` |

## midi

Web MIDI, with **no device chooser**: `navigator.requestMIDIAccess()` asks one browser permission, and then every MIDI port on the machine is visible, software synthesizers included. System exclusive needs the stronger grant (`midi request --sysex`). Chrome's permission prompt needs no user activation, so the page calls it right after the progress line. There is no Linux `/dev/midi*` or ALSA sequencer node, and no virtual ports.

```
midi request [--sysex]
midi list
midi open|close <h>
midi receive <h> [--count N] [--hex|--raw]
printf '\x90\x3c\x7f' | midi send <h>
midi send <h> --hex "90 3c 7f"
```

- **`request`:** asks for MIDI access (`{ sysex: true }` with `--sysex`) and prints every port, with the progress line `waiting for the browser's MIDI permission prompt in seven's tab`. A request that needs no stronger grant reuses the access.
- **`list`:** one row per port after a successful request, in handle order: `midi1	in	Apple IAC Driver Bus 1 [open]`. Before any request the list is empty and the command prints `midi: no MIDI ports (midi request)` on stderr (not an error).
- **`open` / `close`:** explicit lifecycle; `receive` and `send` open a closed port. Ending a receive clears `onmidimessage` and closes the port through one idempotent `done()`, even a port opened with `midi open`.
- **`receive`:** streams one framed message at a time (float64 timestamp, uint32 length, bytes) until ^C or `--count N`, as hex lines, or the framed bytes with `--raw`. One receiver per input: a second gets `EBUSY`, also while the prior `port.close()` is still settling (bounded to 1 s, so a hung close cannot stick the slot); `close` / `closeAll` wait for that settle. Sysex arrives only with sysex access. A slow reader gets a bounded queue (256 messages) and `midi1: <n> messages dropped (nobody read in time)` on stderr.
- **`send`:** stdin or `--hex` bytes, taken whole (at most 64 KiB) and validated (status bytes, data lengths, sysex `F0…F7`) before anything is sent. The optional page header `timestamp` (ms, `performance.now()` clock) schedules it, at most 5 s ahead. Refuse, close, closeAll and unplug call `MIDIOutput.clear()` (when present) and close the port, so a queued message cannot play after the switch is off. Needs root (`sudo midi send …`); list, request, open, close and receive are for `audio`.

### Kinds

| kind | policy | header | body | reply |
| --- | --- | --- | --- | --- |
| `midi.request` | `{ group: 'audio', session: false }` | `sysex?: boolean` | — | JSON port list (as `midi.list`) |
| `midi.list` | the same | — | — | JSON `[{ handle, id, type, name, manufacturer?, state, connection }]`; `[]` before any request |
| `midi.open` / `midi.close` | the same | `handle` | — | empty |
| `midi.receive` | the same | `handle` | — | framed message stream until the request ends |
| `midi.send` | `{ session: false }` | `handle`, `timestamp?` (at most 5 s ahead) | the bytes (at most 64 KiB, taken whole) | empty |

Handles are `midi1`, `midi2`, … for the page's lifetime, keyed by the Web MIDI port `id`. So a re-plugged port takes its handle back, and an input and an output never share a handle. A disconnected port keeps its handle, with `state: disconnected`.

### Errors

| case | DOMException (or TypeError) | errno | message |
| --- | --- | --- | --- |
| unknown handle | `NotFoundError` | `ENOENT` | `unknown midi handle 'midi9'` |
| permission refused | `NotAllowedError` | `EACCES` | `MIDI access was refused in the browser` |
| sysex without grant | `NotAllowedError` | `EACCES` | `sysex needs midi request --sysex` |
| no Web MIDI | `NotSupportedError` | `ENOTSUP` | `this browser has no Web MIDI (use Chrome, Edge or Opera on a desktop)` |
| wrong port type / malformed | `TypeError` | `EIO` (kernel) | `midi2 is an output (midi receive needs an input)`, `malformed MIDI message at offset N: …` |
| a second receive | `NoModificationAllowedError` | `EBUSY` | `another receive is in progress on midi1` |
| turned off | `NotAllowedError` | `EACCES` | `MIDI devices are off in seven's settings` |
| disconnect | `InvalidStateError` | `EIO` | `midi1 was unplugged` |
| an open shared with a receive that was aborted | `InvalidStateError` | `EIO` | `midi1 open was cancelled: the receive that started it was aborted` |

## esptool

```
esptool [-p H] [-b N] [-c CHIP] <subcommand> [args]
esptool chip_id                               # Chip type, description, features, crystal, MAC
esptool read_mac                              # MAC: 24:0a:c4:12:34:56
esptool flash_id                              # Manufacturer, Device, Detected flash size
esptool read_reg <addr>                       # 0x3ff5a004 = 0xc4123456
esptool read_flash <addr> <size> <file>       # Wrote <n> bytes to <file>
esptool erase_flash                           # flash erased
esptool erase_region <addr> <size>            # region erased (4 KiB aligned)
esptool write_flash [-e] <addr> <file>...     # flash written
esptool run                                   # running app
```

slicc 6's `esptool`, on esptool-js, with its subcommands, flags and output, plus Python esptool's spellings:

- **Spellings:** `-` and `_` are the same in subcommands and long flags (`write-flash`, `write_flash`, `--erase-all`, `--erase_all`), `chip_info` and `id` are `chip_id`, and `--flag=value` works. Numbers are hex with `0x` or decimal.
- **Flags:** `-p`/`--port` takes a handle (`serial1`); `-b`/`--baud` is the baud rate once the stub runs (default 115200); `-c`/`--chip` is `auto` (the default) or a chip (`esp32`, `esp32s3`, `ESP32-C3`, …), and another chip than the one found fails before anything else runs, with `esptool: this chip is ESP8266, not esp32 (wrong --chip?)`. `--before default_reset` and `--after hard_reset` (or `default-reset`, `hard-reset`) are accepted, any other value refused by name. `-e`, `--erase` and `--erase-all` make `write_flash` erase the whole chip first; `-z` and `--compress` are accepted (it always compresses).
- **Without `--port`:** it runs `serial request` first, filtered by `--vid` and `--pid`, so the [click](#a-click-is-needed) applies, and uses the chosen port.
- **Past the end:** once connected, `write_flash`, `read_flash` and `erase_region` reaching past the flash size the flash id tells are refused before anything is erased or written: `esptool: 0x3ff000+0x2000 is past the end of the 4MB flash`, exit 1.
- **Firmware:** `write_flash` reads its files from the kernel's file system, relative to the working directory, and sends them as the request's body. Segments must be in address order, must not overlap and are at most 16 MiB together; `erase_region` needs a 4 KiB aligned address and size. The command checks these and exits 1 before asking the page (`esptool: write_flash segments overlap or are out of order: 0x2000 starts before 0x3000`, `esptool: write_flash takes at most 16 MiB`, `esptool: erase_region needs a 4 KiB aligned address and size`), and the page checks them again. `read_flash` writes to `<file>` and prints `Wrote <n> bytes to <absolute path>`.
- **Output:** stdout gets slicc 6's lines, as above. esptool-js's own lines (`Connecting...`, `Chip is …`, `Uploading stub...`, `Writing at 0x10000... (40%)`, `Hard resetting via RTS pin...`) are progress on stderr as `esptool: <line>`, at most one every 250 ms (the kernel passes 4 a second). Faster lines are coalesced: only the latest waits, with the last percentage line before it, and the rest are dropped. When the op is done at most the latest line is still sent, so the reply comes right after the chip is done, not after a backlog.
- **Needs root:** every subcommand resets the chip and writes to it, so `serial.esptool` is root's (`{ session: false }`): an agent runs `sudo esptool …`, which sudo's judge decides as for any command, and anyone else gets `esptool: serial.esptool is not allowed for this user (esptool needs root: sudo esptool -p serial1 read_mac)`. No extra prompt for flashing.
- **^C** ends the request and exits 130, with no error line.

### On the page

- **The request:** `serial.esptool` takes `handle`, `op` (`chip_id`, `read_mac`, `flash_id`, `read_reg`, `read_flash`, `erase_flash`, `erase_region`, `write_flash`, `run`), `baud`, `chip` (lowercase, without `-`, checked right after the chip is detected) and the op's arguments: `address` for `read_reg`; `address` and `size` for `read_flash` and `erase_region`; `segments: [{ address, size }]` and `erase` for `write_flash`, whose body is the segments' bytes in order and exactly as long.
- **The port:** the handle's `SerialPort`. A port `serial` holds open is taken over: its reader and writer are released and esptool-js opens it at 115200. While esptool runs the port is open (`ports` and the live item show it, with the asker that opened it), and every other `serial.*` request for it but `serial.close` fails with `serial1 is in use by esptool`, a second `serial.esptool` too. It connects with a reset into the bootloader, uploads the stub and runs the op, then hard-resets the chip and closes the port (`close` with `why: 'closed'`). A board that re-enumerates on that reset keeps its handle ([Handles](#handles)).
- **Aborts:** `serial.close`, Close in seven (`ports.close`), the Serial ports switch (`closeAll`), an unplug and the end of the request (`^C`) abort a running request. The request claims the handle before anything else, so this holds from the start: a Close while esptool-js is still loading or the firmware body is still arriving fails the request with `serial1 was closed in seven` (`serial1 was closed` for `serial.close`), nothing reaches the chip and the port is never opened; a port `serial` held open is closed as any Close closes it. An abort skips the hard reset, so a chip that was reached stays in its bootloader, and the error says so: `serial1 was closed in seven; the chip stays in its bootloader (press RESET, or esptool --port serial1 run)`.
- **Errors** (all `EIO` but the ones [Errors](#errors) lists): `no ESP chip answered on serial1 (hold BOOT and press RESET, then try again)` for a silent chip; `this chip is ESP8266, not esp32 (wrong --chip?)` for a mismatch; `0x3ff000+0x2000 is past the end of the 4MB flash` for a `write_flash` segment, `read_flash` or `erase_region` ending past the flash size from the flash id, before anything is erased, written or read (a flash whose size the id doesn't tell is not checked); `serial1 is open in another tab or program` for a port another tab holds. A bad header or body is a `TypeError` (`invalid op: "reboot"`, the segment and alignment messages above, `the body has 3 bytes; the segments need 4`). Other esptool-js failures pass their first line, without the bytes it read.
- **Why `EIO` and not `EINVAL`:** the kernel turns a page's `TypeError` into `EIO` (only `NotAllowedError`, `AbortError`, `NotSupportedError` and `NotFoundError` have errnos of their own), so the `EINVAL` checks live in the command, before anything reaches the page or the chip.

## Development

```sh
npm install
npm run lint
npm test
npm run test:unit
```

- `npm run lint`: Biome, the no-comment check and the other [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web) checks.
- `npm test`: the integration tests in `test/integration/`.
  - No test touches a real device. `fake-devices.mjs` fakes `navigator.serial`, `usb`, `hid`, `bluetooth` and `requestMIDIAccess`, and wraps the page module in a test `/dev/embedder` hook that runs its `prompts` as bios's `plugged()` does. `fake-esp.mjs` is a fake ESP ROM loader behind a fake serial port.
  - `scenarios.mjs` and the `*-scenarios.mjs` rows run in Node through `page.test.mjs`, and in Chrome through `browser.test.mjs`.
  - The `*command.test.mjs`, `esptool.test.mjs` and `nodes.test.mjs` files run the commands and the device nodes on `@ai-ecoverse/slicc-kernel/node` (pinned exactly), with wasm-bash and wasm-coreutils.
  - `repo.test.mjs` checks the repo's rules and what `npm pack` ships.
  - `browser.test.mjs` drives Chrome through slicc-shared-web's harness, over a CDP pipe with no TCP port. It runs on CI only, and is skipped without `CI`.
- `npm run test:unit`: the unit tests in the gitignored `test/unit/`, with coverage in `coverage/unit/lcov.info`. The pre-commit hook wants 100% coverage of the changed lines.

CI is `.github/workflows/ci.yml`, the only workflow. It runs [slicc-shared-web's pipeline](https://github.com/ai-ecoverse/slicc-shared-web#pipeline) at the devDependency's version: `npm run lint`, then `npm test`, then, on a pull request, the reviews. The merge queue requires `ci / integration` and `ci / review`. On a push to `main`, semantic-release releases and publishes to npm through trusted publishing, with provenance from `ci.yml`.

## License

Apache-2.0
