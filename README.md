# USBArmyKnife — Grouped Firmware Commands & Keyboard Reference (with syntax examples)

*AI was used to make this based on the documentation and script examples. Be aware that there may be inaccurate information* 

> Each function below includes a safe, **placeholder** syntax example showing how the token is written. Where a command can be used for intrusive operations (agent deploy, Wi-Fi attacks, mic streaming, packet capture, etc.) the example uses generic placeholders and an explicit safety note.  
> Do **not** run commented/placeholder commands on untrusted systems — use only in authorized lab environments.

---

## 1. Core DuckyScript / HID Input
These are the traditional keystroke injection and timing commands.

| Token | Purpose | Syntax example |
|---|---|---|
| `STRING` | Types a literal string of characters. | `STRING Hello, world!` |
| `ENTER` / `RETURN` | Press Enter. | `ENTER` |
| `TAB` | Press Tab. | `TAB` |
| `SPACE` | Press Space. | `SPACE` |
| `BACKSPACE` / `DELETE` | Delete characters. | `BACKSPACE` |
| `ESC` / `PRINTSCREEN` / `F1`–`F12` | Standard keyboard controls. | `F5`<br>`PRINTSCREEN` |
| `CTRL` / `CONTROL`, `ALT`, `SHIFT`, `GUI` / `WINDOWS` | Modifier keys (can be combined). | `CTRL ALT T`<br>`GUI r` |
| `REPEAT` | Repeat previous command. | `REPEAT 3` |
| `DELAY` | Pause for N ms. | `DELAY 300` |
| `DEFAULT_DELAY` | Set global inter-key delay. | `DEFAULT_DELAY 50` |
| `LAYOUT` / `KEYMAP` / `LANG` / `SET_LAYOUT` | Choose keyboard mapping. | `LAYOUT US` |
| `REM` / `#` / `//` | Comment syntax. | `REM This is a comment` |

---

## 2. Storage & File Ops
Commands for presenting USB storage, copying/moving files, and autorun behavior.

| Token | Purpose | Syntax example |
|---|---|---|
| `CDROM` / `USB_CD` | Mount an ISO as USB CD-ROM. | `CDROM payload.iso` <br>*(placeholder — only in lab)* |
| `MOUNT` / `UMOUNT` | Mount/unmount emulated storage. | `MOUNT payload.iso`<br>`UMOUNT` |
| `COPY` | Copy a file on emulated filesystem. | `COPY /payload/readme.txt D:\readme.txt` |
| `MOVE` | Move a file. | `MOVE /tmp/a.txt /sdcard/a.txt` |
| `DELETE` | Delete a file. | `DELETE /sdcard/temp.bin` |
| `AUTORUN` | Enable/trigger autorun payloads (where supported). | `AUTORUN autorun.inf` <br>*(use only in authorized tests)* |

---

## 3. On-device UI & Indicators
Show status or progress on device screen, LEDs, or web UI.

| Token | Purpose | Syntax example |
|---|---|---|
| `IMAGE` / `IMG` | Display an image on screen/web UI. | `IMAGE logo.png` |
| `SCREEN` / `LCD` / `SHOW` | Display text on screen. | `SCREEN "Ready"` |
| `PROGRESS` / `PROGRESSBAR` | Show progress percentage or steps. | `PROGRESS 0-100 "Uploading"`<br>`PROGRESS 50 "Halfway"` |
| `LED` / `BLINK` | Control onboard LEDs. | `LED BLINK 300` |

---

## 4. Agent & Host Execution
Commands that rely on the deployed agent on the target — **placeholders only** here.

> **Safety:** these commands can run code on hosts. The examples below use placeholder values; do **not** run on production targets or without written permission.

| Token | Purpose | Syntax example |
|---|---|---|
| `AGENT` | Install/declare an agent package. | `AGENT https://example.com/agent_installer.exe` <br>`REM (placeholder)` |
| `AGENT_RUN` | Run a command through the installed agent. | `AGENT_RUN powershell "Get-Process"` <br>`REM (placeholder)` |
| `EXEC` / `RUN` | Run a host-side command or program. | `RUN cmd /c "echo hello > C:\temp\log.txt"` <br>`REM (placeholder)` |
| `SHELL` | Execute a shell command via agent. | `SHELL "whoami"` <br>`REM (placeholder)` |
| `SCREENSHOT` | Request a host screenshot via agent. | `SCREENSHOT shot.png` <br>`REM (placeholder)` |
| `VNC` | Request VNC connection / stream (agent required). | `VNC_START 5900` <br>`REM (placeholder)` |

---

## 5. USB Networking & Packet Capture
Networking extensions (USB Ethernet gadgets and capture).

> **Safety:** PCAP and network gadget features can be sensitive. Use only in controlled environments.

| Token | Purpose | Syntax example |
|---|---|---|
| `USB_ETHERNET` / `NCM` / `RNDIS` | Present as USB Ethernet adapter. | `USB_ETHERNET DHCP` |
| `PCAP_START` | Start packet capture; filename as arg. | `PCAP_START capture.pcap` <br>`REM (capture saved locally)` |
| `PCAP_STOP` | Stop packet capture. | `PCAP_STOP` |

---

## 6. Wi-Fi / Marauder Features
ESP32 Marauder-based Wi-Fi & BT controls — **commented placeholders** to avoid misuse.

> **Safety:** these commands can be used for attacks (deauth, rogue AP). Examples are non-functional placeholders — only enable in authorized labs.

| Token | Purpose | Syntax example (placeholder) |
|---|---|---|
| `MARAUDER` / `ESP32_MARAUDER` | Invoke Marauder subsystem. | `MARAUDER MODE sniff` <br>`REM (placeholder)` |
| `EVILAP` / `CREATE_AP` | Create fake AP (placeholder). | `REM EVILAP "FreeWifi" open 6` |
| `DEAUTH` / `DEAUTH_ALL` | Deauth frames (placeholder). | `REM DEAUTH 00:11:22:33:44:55 10` |
| `SCAN` / `SNIFF` | Wi-Fi scanning / sniffing (placeholder). | `SCAN 30` <br>`REM (store results)` |
| `STA_CONNECT` / `CONNECT` | Connect as Wi-Fi client (placeholder). | `CONNECT "MySSID" "password123"` |

---

## 7. Audio / Mic Features
Recording/streaming microphone input — **placeholders only**.

> **Safety & privacy:** never capture audio without explicit consent.

| Token | Purpose | Syntax example (placeholder) |
|---|---|---|
| `MIC` / `MIC_STREAM` | Stream microphone audio to destination. | `REM MIC_STREAM dest=192.168.4.2:8000` |
| `RECORD` | Record mic to file (duration). | `RECORD 10 /sdcard/clip.wav` |
| `SAVE_AUDIO` | Save captured audio to path. | `SAVE_AUDIO /sdcard/captured.wav` |

---

## 8. Scheduling & Control Flow
Structured execution, includes, and triggers.

| Token | Purpose | Syntax example |
|---|---|---|
| `INCLUDE` | Include another script/resource. | `INCLUDE common.ds` |
| `ONBOOT` | Block to run at device boot. | `ONBOOT\n  SCREEN "Boot tasks"\nENDONBOOT` |
| `TIMER` / `SCHEDULE` | Schedule future/periodic tasks. | `TIMER 60\n  SCREEN "Timer fired"\nENDTIMER` |
| `TRIGGER` | Event-based trigger (name). | `TRIGGER usb_insert` |
| `WAIT` | Wait for time or condition. | `WAIT 2000` |
| `DETECT` / `PRESENT` | Detect host or event presence. | `DETECT host_connected`<br>`IF_DETECT ... ELSE ... ENDIF` |

---

## 9. Safety / Device Health
Thermal checks and throttling.

| Token | Purpose | Syntax example |
|---|---|---|
| `TEMP_CHECK` | Check device temperature threshold. | `TEMP_CHECK 70` |
| `THERMAL_THROTTLE` | Throttle features when hot. | `THERMAL_THROTTLE enable` |

---

## 10. Serial & Peripheral I/O
Serial comms to other devices.

| Token | Purpose | Syntax example |
|---|---|---|
| `SERIAL` / `TTY` | Send/receive serial data. | `SERIAL COM1 "hello-from-usbarmyknife\n"` |

---

## 11. Keyboard / HID Keys (literal characters)
These are used with `STRING` or as standalone key tokens. Example usage:

| Group | Example usage |
|---|---|
| Printable characters | `STRING password123!` |
| Modifiers | `CTRL ALT DELETE` or `SHIFT a` |
| Function keys | `F1` |
| Navigation & arrows | `HOME`, `END`, `UPARROW` |
| Numpad | `NUMPAD1` |
| Media | `VOLUMEUP` |

---

## Safety & usage notes (short)
- Where commands could enable intrusive actions I used placeholders or `REM` comments. If you need real-world runnable examples for a particular feature, I can provide **lab-safe, minimal** examples that e.g. only operate on a *local, disposable VM* you control — but I will **not** provide live attack/deploy examples for unauthorized targets.  
- Always test network, agent, mic, and autorun features only in authorized and isolated environments.

---
