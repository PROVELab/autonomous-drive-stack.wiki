# EAC-5000 Wiring & Setup

## NOTE: This guide was almost entirely written by AI. When you go through the steps, correct and update anything so that future readers can understand. Be careful.

2026-09-19 

## What this box is

**Role:** The EAC-5000 is the vehicle's onboard AI computer, the brain of the system. It pulls in up to 8 camera feeds, runs our models on the Jetson GPU, and talks to the rest of the vehicle over CAN, serial and Ethernet. Getting it running takes four steps: wire power, set ignition control, connect sensors, then configure the software.

**What it is:** A [Vecow EAC-5000](https://www.vecow.com/dispUploadBox/PJ-VECOW/Files/9499.pdf) is a fanless, rugged edge-AI computer built on an NVIDIA Jetson AGX Orin (12-core Arm CPU, 2048-core Ampere GPU, 32 or 64 GB RAM) running Ubuntu with NVIDIA JetPack. It's rated for −25 to 70 °C and vehicle-grade shock and vibration, which is why it can ride in the vehicle instead of a server rack. Confirm the label on your unit reads EAC-5000; the related models have different ports:

| Model | What's different |
| --- | --- |
| EAC-5000 | 2 LAN, 8 GMSL camera ports (FAKRA-Z) |
| EAC-5100 | 6 LAN, 4 of them PoE+; no GMSL camera ports |
| -OOB versions | Extra 10/100 management LAN for remote power control (Allxon); ignition control can't be used at the same time |

## Step 1: Wire power

1. Disconnect the vehicle battery's negative terminal.
2. Take the 3-pin, 7.62 mm DC-IN plug from the accessory bag and wire it:

| Pin | Wire | Connect to |
| --- | --- | --- |
| 1 | Chassis ground | Bare-metal point on the vehicle frame |
| 2 | V− | Battery negative |
| 3 | V+ | Constant (always-on) battery positive, fused |

3. Put an inline fuse on V+ close to the battery. Our sizing (not from Vecow): 10 A on a 12 V system, 5 A on 24 V. Use wire rated above the fuse.
4. **Verify pin order on the unit before connecting.** The manual's pin table (1 = ground, 2 = V−, 3 = V+) and its spec sheet (V+, V−, ground) list the pins in opposite orders, so go by the markings printed next to the DC-IN socket.
5. With the plug still out, reconnect the battery briefly and meter the plug: V+ to V− should read battery voltage with + on V+. Disconnect the battery again.
6. Plug it into the DC-IN socket on the rear panel. Leave the battery disconnected until Step 4.

*Why constant power:* after key-off the box keeps running for the off-delay you set in Step 2, then triggers a normal Ubuntu shutdown. It needs power through both. The chassis ground bonds the case to the frame to cut electrical noise.

**Reference:** input range is 9–50 V DC. The EAC-5000 draws about 22–26 W idle and up to about 60 W under full load.

## Step 2: Set up ignition control

1. Open the case to reach the main board (manual §3.1: remove the four top screws, lift off the heat sink).
2. Set the **SW6** DIP switch to **mode 7**: power on 5 s after key-on, power off 30 s after key-off. Match the switch pattern to the diagram on manual p. 42.
3. Check that jumper **JIGNMODE1** is on pins 1–2 (the default), so SW6 is in control.
4. If a COM port will run RS-485 at the end of a bus, set its 120 Ω terminator now: JP1 for COM1, JP2 for COM2, pins 2–3 = on (1–2 = off, the default). Then close the case.
5. Wire the 3-pin, 5.0 mm IGN plug: pin 1 to a key-switched ACC/IGN line through a small fuse (1 A, our choice; IGN is a sense input, not a power feed). Pins 2–3 are optional, for a remote power button.
6. Plug it into the IGN socket on the rear panel.

*Why mode 7:* the 5 s on-delay skips the voltage dip while the engine cranks. The 30 s off-delay is how long the box waits after key-off before it starts shutting down, so a quick key-off/on doesn't reboot it. A longer mode (8 or 9) only waits longer; it doesn't give Ubuntu more time to finish. The controller also has a force-shutdown timer (register 0x1C) whose default the manual doesn't state, so Step 4 includes a key-off test.

**IGN plug pinout:**

| Pin | Signal | Use |
| --- | --- | --- |
| 1 | IGN | Vehicle ignition/ACC sense line |
| 2 | SW+ | Remote power button, one side |
| 3 | SW− | Remote power button, other side |

**All SW6 modes (reference):** the four switches encode a hex number 0–F.

| SW6 mode | Behavior |
| --- | --- |
| 0 (factory default) | ATX: press the button to turn it on |
| F | AT: turns on as soon as power is applied |
| 1–5 | Ignition: on instantly, off 10 / 15 / 20 / 30 / 60 s after key-off |
| 6–A | Ignition: on after 5 s, off 10 / 30 / 60 / 90 / 120 s after key-off |
| B–E | Ignition: on after 10 s, off 10 / 30 / 60 / 90 s after key-off |

- **Pick one:** bench/desk use → 0. Headless install that must self-start after a power cut → F. In a vehicle → an ignition mode, with IGN wired to a key-switched line.
- **Hardware vs software control:** jumper **JIGNMODE1** on pins 1–2 (default) means SW6 decides. Move it to 2–3 to set the mode and delays from software instead (manual §4.2.5).
- The off-delay is the wait after key-off before shutdown begins, not time allowed for shutdown.

## Step 3: Connect sensors and peripherals

1. **Cameras:** plug GMSL cameras into the rear FAKRA ports. Put the same camera model on each pair (1–2, 3–4, 5–6, 7–8). Write down which camera is on which port.
2. **CAN:** wire the 3-pin CAN plug as pin 1 CAN\_H, pin 2 CAN\_L, pin 3 GND. With the bus unpowered, meter CAN\_H to CAN\_L: about 60 Ω means it already has its two 120 Ω terminators, so don't add a third. The manual doesn't say whether the EAC-5000 terminates internally, so meter again after plugging it in; the reading should not drop.
3. **Serial:** connect devices to COM1/COM2 using the pinout below. RS-485 terminators were set in Step 2.
4. **DIO (if used):** feed an external supply to pin 20 and ground to pin 19: 6–40 V in NPN/sink mode (the default), 6–48 V in PNP/source mode. Inputs are pins 1–8 (common on pin 9); outputs are pins 11–18, up to 300 mA each.
5. **Setup gear:** monitor on HDMI, keyboard and mouse on USB, network cable on LAN1.

*Why cameras first:* the GMSL deserializers detect cameras at boot, so hot-plugging them usually means a reboot.

**Port reference:**

| Port | Where | What plugs in | Notes |
| --- | --- | --- | --- |
| HDMI | Front | Monitor | Up to 4K60 |
| USB (1× 10 Gb/s + 4× 5 Gb/s) | Front | Keyboard, mouse, drives |  |
| LAN1, LAN2 | Front | Network switch/router | Gigabit RJ-45 |
| LAN3–LAN6 (EAC-5100 only) | Front | PoE cameras/devices | 802.3at PoE+, up to 25 W each |
| COM1, COM2 | Front | Serial devices | DB-9; RS-232 by default, RS-422/485 set in software |
| Micro USB "Console" | Front | Laptop, for a serial debug terminal |  |
| Micro USB "Flash" | Front | Host PC, for reflashing the OS |  |
| 8× GMSL (FAKRA-Z) | Rear | GMSL1/2 automotive cameras | Connect before power-on; ports 1–2, 3–4, 5–6, 7–8 must pair same camera type |
| CAN1, CAN2 | Rear | CAN/CAN-FD bus | 3-pin: 1 CAN\_H, 2 CAN\_L, 3 GND; isolated |
| 20-pin DIO | Rear | Sensors, relays | 8 in (pins 1–8), 8 out (pins 11–18); needs external 6–40 V (NPN) or 6–48 V (PNP) on pin 20 |

**Serial pinout (DB-9):**

| Pin | RS-232 | RS-422 | RS-485 |
| --- | --- | --- | --- |
| 1 | — | TXD− | DATA− |
| 2 | RXD | TXD+ | DATA+ |
| 3 | TXD | RXD+ | — |
| 4 | — | RXD− | — |
| 5 | GND | GND | GND |
| 7 | RTS | — | — |
| 8 | CTS | — | — |

## Step 4: Power on and configure

1. Reconnect the battery and turn the key on. About 5 s later the box boots and the power button LED turns solid blue.
2. Log in as `nvidia` with password `nv1234`, then change the password:

```bash
passwd
```

3. Turn off the GNOME logout prompt so it can't block the automatic shutdown at key-off:

```bash
dconf write /org/gnome/gnome-session/logout-prompt false
```

4. Go to Vecow's tool folder (JetPack 6; on some images it's `~/EAC5k-Tools/`):

```bash
cd /opt/vecow/tools/
```

5. Set each COM port's mode (RS-232, RS-422 or RS-485). COM1 appears as `/dev/ttyTHS1`, COM2 as `/dev/ttyTHS2`:

```bash
./com.sh COM1 RS-485
./com.sh COM2 RS-232
```

6. Bring up CAN in **listen-only** mode first, at the bitrate from the car's CAN spec (don't guess; 500000 is only a common default). Listen-only means the box can't transmit or send error frames onto the car's bus:

```bash
sudo ip link set can0 type can bitrate 500000 listen-only on
sudo ip link set up can0
candump can0
```

You should see steady, sensible frames. Check the error counters stay at zero with `ip -details -statistics link show can0`. Unplug one CAN connector to confirm which physical port is `can0`. Only after that, turn listen-only off to allow transmitting (`sudo ip link set can0 down`, then repeat the first command with `listen-only off`). Repeat for `can1`.

7. Install the driver for your camera brand from the tools folder (for most brands `sudo ./caminstall` or `./caminstaller.sh`), then `sudo reboot`. oToBrite cameras also need `./camconfig` after every power-up.
8. Check the supply voltage the box sees (multiply the result by 0.2059 to get volts):

```bash
i2cget -f -y 8 0x49 0x8c
```

9. **Key-off test (required before driving).** With the box booted and a terminal open, turn the key off and time it. The box should keep running about 30 s, then shut Ubuntu down on its own; the button LED goes from blue to orange. Run this at least three times. If it suspends, shows a dialog or stays on, fix that first: check the power-button action in Settings → Power and the logout prompt from step 3.

*Why this step:* every interface starts in a default state (COM ports are RS-232, CAN is down, no camera drivers), so each one has to be set to match our hardware. The CAN settings don't survive a reboot unless you add them to a startup script.

### Reflashing (only if needed)

```mermaid
flowchart LR
  A[Ubuntu 20.04+ host PC] --> B[Micro USB to Flash port]
  B --> C[Hold Recov, power on,<br/>hold 2 s, release]
  C --> D[lsusb shows<br/>NVIDIA APX]
  D --> E[sudo ./mfi_eacpltfs.flash<br/>--boot-dev emmc]
```

Download Vecow's image package, run `sudo ./l4t_flash_prerequisites.sh` once, then the flash command. Use `--boot-dev nvme` to boot from an M.2 SSD instead. JetPack 5 images use `sudo ./EAC-5000_flash.sh`.

## First-boot checklist

- [ ] SW6 set to mode 7 (ignition), IGN wired to the key-switched line, V+ to constant battery
- [ ] Power plug wired to the markings on the unit and polarity checked with a meter; supply is 9–50 V DC
- [ ] GMSL cameras connected before power-on, same camera type on each port pair
- [ ] Monitor, keyboard and network cable plugged in
- [ ] Power on: button LED goes solid blue, green PWR LED lights
- [ ] Log in as `nvidia` / `nv1234`, then change the password
- [ ] COM ports, CAN (listen-only checked first) and camera drivers set up (Step 4); key-off test passed three times

**Gotchas**

- Ignition control and the -OOB remote management can't run at the same time.
- 40–50 W power modes are rated only to 55 °C; stick to the 30 W mode for hot enclosures (up to 70 °C).
- A 12 V system can dip below the box's 9 V minimum while the engine cranks. If the box is already running during a crank, it may brown out and hard-reset.
- On constant battery, the box draws standby power even when off. The manual doesn't give that figure; measure it if the car sits for long periods.

## Sources

- [Vecow EAC-5000 User Manual, v2.00 (Sept 2025)](https://www.vecow.com/dispUploadBox/PJ-VECOW/Files/9499.pdf)
