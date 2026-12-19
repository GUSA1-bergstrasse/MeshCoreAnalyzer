# MeshCore Repeater Packet Analyzer – User Guide

*Deutsche Fassung: [README_de.md](README_de.md)*

**Why this project?** Web-based MeshCore analyzers are a great way to inspect the overall network of
a whole country. This project has a different aim: the **local** analysis of the repeaters right next to
you, without sending any packet or repeater data to the internet. With MeshCore we build a
distributed, resilient network – so there should also be tools that analyze it independently of
central web infrastructure. Think of it as a Swiss army knife
for your personal MeshCore repeaters – it helps you fine-tune their settings and make the right
choices, for example when deciding on forward-filter firmware.

The analyzer connects to your MeshCore companion radio, listens to every packet the radio receives,
and shows which nearby repeaters carry how much traffic: by flood scope (region), message type and
channel. It also finds packets that loop through a repeater and draws the repeaters and their routes
on a map.

> **Note:** All screenshots in this guide show fictional demo data. The repeaters, their names,
> IDs, positions and traffic figures are made up and do not belong to any real MeshCore network.

### Testimonials

![Testimonials_02](images/Testimonials_02.jpg) ![Testimonials_01](images/Testimonials_01.jpg)

## Contents

- [MeshCore Repeater Packet Analyzer – User Guide](#meshcore-repeater-packet-analyzer--user-guide)
      - [Testimonials](#testimonials)
  - [Contents](#contents)
  - [1. Getting started](#1-getting-started)
    - [Requirements](#requirements)
    - [Installation](#installation)
    - [Update and uninstall](#update-and-uninstall)
    - [Linux hints](#linux-hints)
    - [Starting the application](#starting-the-application)
    - [Connecting to the companion](#connecting-to-the-companion)
  - [2. The main window](#2-the-main-window)
  - [3. Overview](#3-overview)
  - [4. Repeater details](#4-repeater-details)
    - [Timeline](#timeline)
    - [Packet flow](#packet-flow)
  - [5. Loops](#5-loops)
  - [6. Map](#6-map)
    - [Routes](#routes)
  - [7. Live tracing](#7-live-tracing)
  - [8. Settings](#8-settings)
  - [9. What the analyzer transmits](#9-what-the-analyzer-transmits)
  - [10. Stored data and reset](#10-stored-data-and-reset)
  - [11. Linux hints](#11-linux-hints)
  - [12. Troubleshooting](#12-troubleshooting)
  - [13. License](#13-license)
  - [14. No warranty](#14-no-warranty)
  - [15. AI disclosure](#15-ai-disclosure)

## 1. Getting started

### Requirements

- Windows 10 or 11 (64-bit), or a desktop Linux (x86-64, for example Ubuntu or Fedora with GNOME or
  KDE). macOS is not supported.
- A MeshCore companion radio, connected by **USB** or with **Bluetooth LE** firmware (the PC then
  needs a Bluetooth LE adapter).
- Internet access only for the map background and for updating the community catalogs; everything
  else works offline.

### Installation

1. Open the **Releases** page of this GitHub repository (link "Releases" on the right-hand side of
   the repository page) and download the file of the newest release for your system:
   `MeshCoreAnalyzer-<version>-windows-x64.zip` (Windows) or
   `MeshCoreAnalyzer-<version>-linux-x64.tar.gz` (Linux).
2. Unpack it into a folder of your choice. On Windows, for example `C:\Tools`; this creates the
   program folder `C:\Tools\MeshCoreAnalyzer`. A folder below your user profile works without
   administrator rights. On Linux: `tar -xzf MeshCoreAnalyzer-<version>-linux-x64.tar.gz`.

Nothing else needs to be installed: the folder contains the program and its own Java runtime.

### Update and uninstall

- **Update:** delete the old program folder and unpack the newer release (or unpack it into a new
  folder). Your data and settings are kept, because they are stored separately (see
  [Stored data and reset](#10-stored-data-and-reset)).
- **Uninstall:** delete the program folder. To remove your data as well, delete the data folder
  (Windows: `%APPDATA%\MeshCoreAnalyzer\`, Linux: `~/.local/share/meshcore-analyzer/`).

### Linux hints

On Linux you may need a few one-time setup steps (serial port permission, Bluetooth service, fonts).
See [Linux hints](#11-linux-hints) below.

### Starting the application

Windows: start `MeshCoreAnalyzer.exe` in the unpacked folder. The program is not code-signed, so
Windows SmartScreen may warn on the first start ("More info" → "Run anyway"). Linux: start
`bin/MeshCoreAnalyzer` in the unpacked folder.

### Connecting to the companion

At every start the dialog **Connect to companion** asks how to reach the radio. Your last choice is
preselected; nothing connects until you click **Connect**.

- **USB:** choose the serial port (for example `COM5` on Windows or `ttyACM0` on Linux). Click
  **Refresh** if you plugged in the radio after opening the dialog. On Linux a message "No
  permission for /dev/..." means your user must join the `dialout` group (then log out and in).
- **Bluetooth:** the analyzer searches 5 seconds for MeshCore radios (**Scan again** repeats the
  search) and shows name, address, signal and whether the radio is already paired.

**First Bluetooth connection:** your computer has to pair with the radio once. The pairing
assistant opens the system's Bluetooth settings (**Open Bluetooth settings**); on Windows choose
*Add device → Bluetooth*. Select the radio and enter the PIN shown on its display (or `123456` for
radios without a display). Then click **Retry**. If no settings tool can be opened (some Linux
desktops), the assistant explains how to pair with `bluetoothctl`. The pairing is remembered; later
connections need no PIN. The analyzer never sees or stores the PIN.

If the connection is lost, the analyzer reconnects to the same radio by itself.

## 2. The main window

The **status bar** at the top is always visible:

| Element | Meaning |
|---------|---------|
| Connection state | `Connected · <port or radio>`, `Connecting…`, `Reconnecting: …`, `Disconnected`, `Pairing needed – click to pair` or `Error: …` |
| Counters | Captured packets in total, since the current session started, and undecodable packets |
| **Change connection…** / **Connect…** | Switch between USB and Bluetooth or to another radio, without restarting |
| **Settings** | Opens the [settings](#8-settings) |
| **Reset data** | Deletes captured packets and statistics, see [Stored data and reset](#10-stored-data-and-reset) |
| **Help** | Shows the MeshCore message types, which kind of node (companion, repeater, room server) sends each one, and what a packet tells about its sender |

Below the status bar you see one of the screens described next. Every screen has a **← Back**
button that returns to the previous one.

## 3. Overview

The overview is the start screen. It lists the repeaters near your companion, by default those in
direct range (0 hops) and one hop beyond; change this with "Show repeaters up to (hops)" in the
settings. The list updates continuously while packets arrive.

![Overview with the status bar, the filter field and the repeater table](images/overview.png)

| Column | Content |
|--------|---------|
| (first column) | Green check: no loops seen. Red warning with a number: loops were seen – click it to open the [loop list](#5-loops) |
| Name, Id | Repeater name and the first 8 characters of its public key |
| Hops away | Fewest hops of any known path to the repeater |
| Distance | Straight-line distance from your companion; shown only when the companion's own position is known |
| Signal | SNR and RSSI from the last scan; for repeaters that did not answer, the average of the packets received directly from them, in grey (see below); `-` if there is none |
| Total packets | Packets that went through this repeater; `(+N ambiguous)` counts packets that may also belong to another repeater |
| Max hops unscoped / scoped | Longest path (in hops, this repeater included) of a flood packet without / with a region scope |
| Loops | Number of looping packets |

Default order: nearest first, then strongest signal, then most packets. Click a column header to sort
differently. **Click a row** (or press Enter) to open the [repeater details](#4-repeater-details).

**Filter:** type into the field *Filter by name or ID* to show only repeaters whose name contains the
text or whose ID starts with it (upper/lower case does not matter). Clear the field to see all
repeaters again.

**Scan nearby** asks the repeaters in direct range to identify themselves; they answer with their
signal. The analyzer does this once automatically after connecting. Repeaters answer at most 4 times
per 2 minutes. Repeaters found this way show their ID until their name is known.

**Grey signal values:** a repeater that did not answer the scan still gets a signal when the companion
received flood packets directly from it (it was the last repeater in the packet's path; packets with
1-byte path hashes and packets that could belong to several repeaters are not used). The cell shows
the average, in grey; hover it for the number of packets. The radio cannot report an RSSI below
−127 dBm, so when any reading sits at that floor the RSSI carries a `≤`, for example
`-11.4 dB / ≤ -127 dBm`: the real average is lower or equal. A scan answer always wins and is shown
in normal text.

**Map** opens the [map](#6-map). **Trace** opens [live tracing](#7-live-tracing).

## 4. Repeater details

The detail page of a repeater shows:

![Detail page of a repeater with regions, flood hop limits and the three lists](images/details.png)

- **Header:** name and ID, total packets, loops (**Show loops** opens the loop list), distance and
  maximum hops. **Lookup node in EU Meshcore Analyzer** opens the repeater's page on
  meshcore-analyzer.eu in your browser.
- **Regions reported:** the regions this repeater says it knows, with the time of the answer.
  **Refresh regions** asks again; it is shown only for repeaters in direct range or at most two
  hops away with a known route.
- **Flood hop limits (estimated from traffic):** the longest flood paths seen through this repeater.
  The repeater's configured limit is at least this value.
- **Three lists:** *Flood scopes* (regions, `Unknown scope`, `No scope`), *Message types* and
  *Channels* (name if known, otherwise `hash 0xNN`), each with count and share.

**Filter by scope:** click a line in *Flood scopes* to restrict *Message types* and *Channels* to
that scope; their headings then show the scope, e.g. `Channels – de-he`. Click the line again to
remove the filter.

### Timeline

![Timeline of a repeater: packets per hour, stacked by message type with a color legend](images/timeline.png)

**Show timeline** (next to *Show loops*) opens a bar chart of the packets this repeater handled over
time. Each bar is one interval – **1 hour**, **4 hours**, **12 hours** or **1 day** (local time,
default 1 hour) – and its height is the number of packets. Every bar is stacked from colored segments,
one per message type, with the most frequent type at the bottom; a compact legend of chips below the
chart names the colors. The chart covers the whole stored
capture, intervals without packets show as empty bars, and long captures scroll sideways.

The **Scope**, **Message type** and **Channel** drop-downs list the entries of the three lists on the
detail page. Each takes one value or *All*; several filters combine, so a packet is counted only if
it matches all of them (packets without a channel are excluded once a channel is chosen, direct-routed
packets match no scope). Point at a bar to see its exact time span, its count and the count per
message type. With the 1-hour interval
only every fourth hour is labelled on the time axis (every bar still has a tick). While capture is
running the chart updates; interval and filters are kept until you leave the page.

### Packet flow

![Packet flow of a repeater: flow lines with arrows towards the repeater and a heat overlay on the map](images/flow.jpg)

**Packet flow** (next to *Show timeline*) opens a map of where this repeater's packets came from.
The repeater is the black dot; every repeater that forwarded matching packets towards it is drawn at
its known position, joined by arrows that point at the repeater and carry the packet count (point at
an arrow or repeater to read it). A translucent heat overlay gets stronger where more packets flowed;
its scale is relative to the strongest flow currently shown, so it changes with the filters.

The **Scope**, **Message type** and **Channel** filters work as on the timeline. The **Window**
buttons limit the flow to the last 24 hours, 6 hours or hour before the repeater's newest packet
(*All* is the default). Each packet is followed back along its path as far as every hop is clearly
identified and has a known position; the page tells how many packets could only be followed part of
the way. Map navigation and offline behaviour are those of the [map](#6-map); the **◎** button
below the zoom buttons resets zoom and position to the repeater and its flow.

## 5. Loops

A loop is a packet whose path contains the same repeater more than once. The loop list shows, newest
first, every such packet with time, message type, hop count and the full path; the repeater is
highlighted wherever it appears.

The **Kind** column says how certain the loop is:

| Kind | Meaning |
|------|---------|
| Loop | The path clearly contains the repeater twice |
| Probable loop | Certain only after excluding repeaters that are too far apart (see "Longest radio hop") |
| Possible loop | The short path IDs could also belong to other repeaters |

Path entries that match more than one repeater are marked with `?`. Only packets that use at least
the "Minimum path hash size" count as loops (see [Settings](#8-settings)).

## 6. Map

**Map** on the overview shows the overview repeaters with a known position on a street map, together
with your companion (orange diamond). Repeaters without a position are listed on the right.

![Map with repeaters, route lines, a pinned route label and the zoom and centre buttons](images/map.jpg)

- **Move and zoom:** drag the map; zoom with the mouse wheel, by double-clicking, or with the **+** /
  **−** buttons in the bottom-left corner. The **◎** button below them centres the map on the
  companion's own position at street level; it is disabled while that position is unknown.
- **Repeater menu:** click a repeater for *Show routes of …* (see below) and *Open details*.
- **Companion menu:** click the orange diamond for *Show routes of Companion* (see below).

### Routes

A route line connects two repeaters that appeared directly next to each other in a packet path.

- **All routes** shows all routes. Lines are drawn only when both repeaters are in the visible area,
  so zooming in reduces clutter.
- **Single repeaters:** in a repeater's menu, *Show routes of …* switches its routes on or off. While
  all routes are on, switching one repeater off hides its lines and the *All routes* box appears
  partly ticked; clicking it then switches everything off.
- **Counts:** hover a line to see the number of packets in each direction; click it to pin the counts
  as a label, click again to remove it.

By default only **stable routes** are drawn: routes confirmed by at least one packet whose path
clearly identified both repeaters. Their counts include uncertain packets and show that share, e.g.
`55 (5 uncertain)`. A route seen only through uncertain packets may not exist at all; it appears as a
**dashed** line only when **Include ambiguous routes** is ticked. If you switch on a repeater that has
no route, the map shows *No routes known for …*.

**Routes from the companion:** *Show routes of Companion* in the companion's menu draws a line from the
companion to every repeater it received packets from directly (the same rule as the grey signal in
the overview), in a darker orange than the purple repeater routes. Hover a line for the packet count
and click it to pin the label, e.g. `Alpha→Companion 12`. The switch does not depend on *All routes*,
follows *Include ambiguous routes* in the same way (unconfirmed lines are dashed), and the map shows
*No routes known for Companion* when there is nothing to draw.

The map background is loaded from OpenStreetMap and needs internet access. Offline the background
stays grey, but repeaters and routes are still shown.

**Without a connected companion** the map still shows the repeaters: the analyzer remembers the last
known position of every repeater in its list and loads it at start. Positions reported by a connected
companion (or by a signed advert) always take precedence and refresh the memory. Hover a repeater
whose position is only remembered to see *Last known position (remembered), last confirmed <date>*.
A repeater that the companion no longer lists loses its remembered position. Your companion's own
position is not stored unless you switch on *Remember the companion's own position* in the settings
(see [Settings](#8-settings)).

## 7. Live tracing

**Trace** on the overview shows who is sending right now and along which paths their packets reach
your companion – for example to find out where anonymous requests come from. Everything on this page
is held in memory only and is never stored on disk.

> **Please use this responsibly.** Live tracing shows who sends and how much traffic they cause –
> information about real people in your community. Use it to analyse the mesh and to help, not to
> shame or blame anyone. If a node causes problems, talk to its owner: a friendly message usually
> solves more than public criticism, and a mesh only works as well as its community does.

The first time you click **Trace**, you are asked to agree to this: tick *I agree…* to enable
**Continue**, or choose **Cancel** to leave without opening the page. Your agreement is stored with
your settings, so you are asked only once.

Tracing starts with an empty list when you open the page; only packets received from then on count,
not the stored capture. **← Back** discards the trace. Tick **Keep running in background** to keep
it running while you use other screens; **Trace** then shows the same trace again. Closing the
application always discards it.

**Senders.** The page lists the 10 senders with the most packets; any further senders are summed up
as `+n more senders`. For each sender it shows:

| Part | Content |
|------|---------|
| ID and kind | `full key` (first 8 characters of the public key), `short ID` (the 1-byte source hash, or the 8-byte key prefix of a discovery reply), `name only (no key)` (name from a readable group message), or `unidentified` |
| Name | The known name of a full key; for a short ID the nodes it may be, with their kind, e.g. `maybe: Alice (companion), Hill (repeater)` |
| Packets, last heard | Number of matching packets and the time of the newest one |
| Type chips | Packets per message type, coloured as in the timeline |
| Paths | The 5 most used paths with their packet counts, hops named where clear; `direct (no hops)` for packets heard directly; `+n more paths` when there are more |
| meshcore-analyzer.eu ↗ | Full keys only: opens the node's page on meshcore-analyzer.eu |

Which message types identify their sender, and which kind of node sends which type, is explained
under **Help** in the status bar. Short-ID suggestions follow these rules: requests come only from
companions, so only companions are suggested for them. Suggested names come from repeater adverts,
your companion's contacts (all node kinds) and adverts heard during the trace. Sender names of group
messages can be read for catalog channels, your hashtag channels and your companion's channels; they
are not verified, because anyone in a channel can type any name.

**Filters.** **Repeater** (a repeater in range anywhere in the path), **Scope**, **Type** and
**Channel** narrow the list. They combine, use the same labels as the repeater details, and never
drop traced packets – clearing a filter brings the full list back. **Keep last** sets how many of the
most recent packets are kept: 1,000, 5,000 (default), 10,000 or 25,000. When the limit is reached,
the oldest packets are dropped and the page says so.

**Copy.** Right-click a sender and choose **Copy entry**, or select it and press Ctrl+C, to copy it as
text (with the full key and lookup address). Click a selected sender again, press Esc or click below
the list to deselect it.

The status line shows how long tracing has run, how many packets are held and how many match the
filters, and says when no radio is connected.

## 8. Settings

| Section | Setting | Default | Effect |
|---------|---------|---------|--------|
| Overview | Show repeaters up to (hops) | 1 | How far away a repeater may be to be listed |
| Capture | Maximum stored packets | 10,000 | When reached, the oldest packets are deleted; statistics then cover the kept packets only |
| Region Names | List of region names | empty | Names the analyzer can use to label scoped packets, in addition to those reported by repeaters |
| Channel Names | List of hashtag channels | empty | Your own channels (e.g. `#my-channel`) so their packets are named |
| Region Lookup | Ask nearby repeaters for their regions | on | Sends small, rate-limited requests; automatically only to repeaters 0 hops away (see [below](#9-what-the-analyzer-transmits)) |
| Map | Remember the companion's own position | off | Stores the position your companion reports for itself so the map can show the companion and its routes without a connection; switching it off deletes it |
| Loop Detection | Longest radio hop (km) | 25 | Repeaters further apart are not taken for the same path entry; 0 switches this off |
| Loop Detection | Minimum path hash size (bytes) | 2 | Only packets with at least this path ID size can show loops |
| Community Catalogs | Update catalogs now | – | Downloads the newest public channel and region catalogs |

**Names of regions and channels:** packets only carry short codes. The analyzer names them from the
answers of repeaters, your lists in the settings and the bundled community catalogs. Regions found
only in the catalog are shown as `name (catalog)`. Packets keep the label they were captured with;
changing the lists only affects new packets.

## 9. What the analyzer transmits

The analyzer mostly listens. It transmits only:

- **one short discovery request** after each connection and whenever you click **Scan nearby**;
- **region requests**, automatically only to repeaters **0 hops away** (direct range: stored route
  without any repeater in between), sent direct and never flooded; at most one every 30 seconds,
  once per repeater per day. Repeaters up to two hops away are only asked when
  you click **Refresh regions**. Switch this off with "Ask nearby repeaters for their regions".

Message contents are never stored. Only [live tracing](#7-live-tracing) decrypts group messages of
known channels, in memory, to read the sender's name; the text itself is discarded at once.

**Internet:** the analyzer never uploads captured packets or repeater data. It only downloads map
tiles from OpenStreetMap for the map background and, when you click **Update catalogs now**, the
community catalogs. **Lookup node in EU Meshcore Analyzer** opens a web page only when you click it.

## 10. Stored data and reset

All data is kept in the data folder (Windows: `%APPDATA%\MeshCoreAnalyzer\`, Linux:
`~/.local/share/meshcore-analyzer/`; data of earlier Linux versions in `~/.meshcore-analyzer` is
moved there automatically once): captured packets (without message contents), the
known repeaters, the last known repeater positions (`positions.bin`), your settings, downloaded
catalogs and cached map tiles. Statistics are rebuilt from the stored packets at every start, so they
survive restarts. [Live tracing](#7-live-tracing) stores nothing.

**Reset data** in the status bar deletes the captured packets and statistics; repeaters, remembered
positions and settings are kept. Tick *Also reset repeater data* to also forget learned regions,
distances, names and the remembered positions (including a remembered companion position).

## 11. Linux hints

- **USB:** your user must be a member of the `dialout` group (`uucp` on Arch):
  `sudo usermod -aG dialout $USER`, then log out and in.
- **Bluetooth:** the `bluetooth` service must run (`systemctl status bluetooth`) and an adapter must
  be present and switched on; otherwise Bluetooth is shown as unavailable and USB keeps working.
- **Unstable Bluetooth:** many distributions power-manage Bluetooth adapters aggressively (USB
  autosuspend, adapter power saving), which can cause dropped connections, failed scans or a radio
  that is not found. If Bluetooth is unstable, disable the power saving for the adapter (for
  example USB autosuspend via the kernel parameter `usbcore.autosuspend=-1` or a TLP/udev rule, and
  `btusb` option `enable_autosuspend=0`) and restart the `bluetooth` service. For more info see [Aggressive power saving for Bluetooth adapters on Linux](https://search.brave.com/search?q=what+do+we+do+on+linux+to+stop+aggressive+powersaving+for+bluetooth+adapters).
- **Other Bluetooth apps (Meshy):** a radio accepts only one Bluetooth connection. If the Meshy app
  is running, even in the background (setting *Run in Background*), the connection dialog shows a
  warning under Bluetooth; disconnect the radio in Meshy or quit Meshy completely first.
- **Emoji in names:** install the monochrome Symbola font (colour emoji fonts are not drawn):
  `sudo apt install fonts-symbola` (Ubuntu) or `sudo dnf install gdouros-symbola-fonts` (Fedora).
- **`/tmp` mounted `noexec`:** if the program cannot unpack its native libraries, start it with
  another temp folder, for example `JAVA_TOOL_OPTIONS=-Djava.io.tmpdir=$HOME/.cache/meshcore-tmp`
  (create the folder first).
- Without `xdg-open` (no default browser) links are shown in a dialog with a **Copy** button.

Most modern distributions already include the following system packages; install them only if the
program window does not open or Bluetooth is missing (Ubuntu / Fedora names):

| Purpose | Ubuntu | Fedora |
|---------|--------|--------|
| Program window (GTK 3, input, audio, OpenGL) | `libgtk-3-0 libxtst6 libasound2t64 libgl1-mesa-dri` | `gtk3 libXtst alsa-lib mesa-dri-drivers` |
| Bluetooth (BlueZ) | `bluez libdbus-1-3` | `bluez dbus-libs` |
| Emoji in radio and repeater names | `fonts-symbola` | `gdouros-symbola-fonts` |

## 12. Troubleshooting

| Problem | What to do |
|---------|------------|
| No serial port in the list | Plug in the radio, then click **Refresh**. |
| Bluetooth radio not found | Make sure the radio has Bluetooth firmware and is not connected to a phone or another computer (a connected radio is not found); click **Scan again**. |
| Status says "Pairing needed" | Click it and follow the [pairing steps](#connecting-to-the-companion). |
| Overview stays empty | Wait for traffic; check "Show repeaters up to (hops)" in the settings. |
| A repeater shows only its ID | Its name appears once the companion knows it as a contact or one of its adverts is received. |
| Map background is grey | No internet connection; repeaters and routes still work. |
| Few or no routes on the map | Tick **Include ambiguous routes**, or zoom out so both repeaters are visible. |

## 13. License

The MeshCore Repeater Packet Analyzer may be used **for private, non-commercial purposes only**.

The reason is the Bluetooth support: it relies on the SimpleBLE library (SimpleJavaBLE), which is
licensed under the Business Source License 1.1 (BUSL-1.1) and allows non-commercial use only. Any
commercial use requires a commercial SimpleBLE license.

The licenses of all included third-party components are in the `legal` folder of the distribution (`lib/legal` on Linux);
`legal\THIRD-PARTY-NOTICES.txt` gives an overview. Map data © OpenStreetMap contributors.

## 14. No warranty

This project is provided **as is**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.  The authors and copyright holders are not liable for any claim, damages, or other liability arising from or in connection with the software or its use. You use it at your own risk.   

## 15. AI disclosure

This application and its documentation were developed with the help of AI coding assistants. The
author defined the requirements, made the design decisions, and reviewed and tested the results,
including checking the application by hand. Large parts of the source code,
the automated tests, this guide, its German translation and the screenshots were produced with AI
assistance.

---

Made with ❤️ by 🦁GUSA_1🚫 @ #bergstrasse
