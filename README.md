<p align="center">
  <img src="assets/hero-banner.png" width="100%" alt="HiveOS 0.3 — Your home's own local-first mind">
</p>

<h1 align="center">HiveOS</h1>

<p align="center">
  <strong>Turn the computers, screens, cameras, speakers, and phones you already own<br>into one private assistant that lives in your house and answers only to you.</strong>
</p>

> *"My AI baby. My Her. My R2-D2, my R4, my JARVIS — a swarm of machinery with a face I can talk to, immense power with a friendly accessible demeanor."*

<p align="center">
  <a href="#one-voice-every-room">Voice & Phone</a> ·
  <a href="#any-screen-any-camera-original-art--music">Screens, Cameras & Music</a> ·
  <a href="#one-ask-smart-home-zero-cloud">Smart Home</a> ·
  <a href="#memory-that-grows-up-with-you">Living Memory</a> ·
  <a href="#your-machines-one-honeycomb">Your Machines</a> ·
  <a href="#your-fingerprint-is-the-lock">Fingerprint Security</a> ·
  <a href="#a-private-workshop-in-your-terminal">Terminal</a> ·
  <a href="#download-v030-alpha9"><strong>Download</strong></a>
</p>

---

Chat assistants live in a browser tab and forget you the moment you close it. Coding tools work while you babysit them, then vanish. Smart speakers have hands and no mind. Companions have a voice and can't turn on a lamp.

**HiveOS puts all of it behind one face you can talk to.** Start a conversation in the kitchen, walk into the office, finish it on your phone, ask it to throw the front porch camera onto the living room TV, compose an original song for dinner, pair a new smart plug with one button press, and run your test suite on the workstation in the next room — all running on your own hardware, with no subscription and no cloud account.

---

## One voice, every room

<table>
  <tr>
    <td width="46%" align="center">
      <img src="assets/phone-rocky-overlay.gif" width="100%" alt="Rocky voice overlay on Android: listening, thinking, and speaking with glowing golden hexagons">
      <br><sub><b>The Messenger on your phone</b> — one tap or wake phrase, same conversation as every room in your house.</sub>
    </td>
    <td width="54%" valign="middle">
      <h3>You talk to one person, everywhere</h3>
      <p>Give them a name and a voice (ours is called <b>Rocky</b>). Say <i>"Hey Rocky"</i> from across the room, tap your phone while you're out, or open a terminal at your desk — it's the exact same conversation with the exact same memory.</p>
      <ul>
        <li><b>Only the closest room answers.</b> When two rooms hear you at once, the one nearest to you takes the turn.</li>
        <li><b>Answers follow you.</b> Ask for something in the den, walk into the kitchen, and that's where you hear how it went.</li>
        <li><b>Interrupt anytime.</b> Say <i>"stop"</i> mid-sentence or <i>"undo that"</i> and it yields on the spot.</li>
        <li><b>Quiet when it should be.</b> Holds non-urgent nudges during focus time or quiet hours, and queues ideas in an inbox instead of nagging you.</li>
      </ul>
    </td>
  </tr>
</table>

Plug a spare Raspberry Pi with a microphone hat and speaker into any room and it becomes part of the same voice — its lights wake when you say the name, breathe while listening, spin while thinking, move with the voice while speaking, and glow amber if something needs you.

<p align="center">
  <img src="assets/room-strip.svg" width="84%" alt="Room indicator states: wake, listening, thinking, speaking, trouble">
</p>

---

## Any screen, any camera, original art & music

Every display, speaker, and camera in your house works together.

<p align="center">
  <img src="assets/media-cast.gif" width="100%" alt="Any-screen media, original music, and artwork cast straight to the living room TV">
</p>

- **Put anything on any screen.** *"Put the front door camera on the living room TV."* *"Show tonight's build on the office monitor."* *"Carry on watching where I left off."* Every cast checks the screen back so it knows it actually landed, and *"clear the TV"* restores it.
- **Play your library — or make a brand-new song on the spot.** Play any artist, album, or mood in sync across the kitchen and living room, steer your own personal radio (*"love this"*, *"never play that again"*, *"play that jazz track from earlier"*), or ask *"make me a song about rain on a tin roof"* and listen as it composes one locally and shelves it in your library.
- **Original art on demand.** Ask for a picture, tell it *"make the sky warmer"*, and hang it on any TV in the house.

<table>
  <tr>
    <td width="54%" align="center">
      <img src="assets/spatial-vision.gif" width="100%" alt="Spatial awareness floorplan and live pan-tilt-zoom camera tracking">
      <br><sub><b>Sees the room, keeps video at home</b> — live pan-tilt-zoom vision and spatial awareness.</sub>
    </td>
    <td width="46%" align="center">
      <img src="assets/phone-watcher-alert.png" width="92%" alt="Android notification: The watcher bee tells you — a dog is in the office">
      <br><sub><b>Watches without burning power</b> — alerts only when what you asked about actually happens.</sub>
      <br><br>
      <img src="assets/artist-lighthouse.jpg" width="92%" alt="Lighthouse at dusk painted locally by the Artist bee">
      <br><sub><b>Painted locally by the Artist bee</b> — ready to cast to any display.</sub>
    </td>
  </tr>
</table>

- **A pair of eyes that stays private.** *"Who's at the front door?"* *"Tell me when the pot boils."* *"Let me know if a package shows up."* The watcher runs right on the machine the camera is plugged into, so your video stays on your hardware — and a hardware privacy pose overrides everything when you want the camera looking away.

---

## One-ask smart home, zero cloud

No vendor accounts. No sluggish cloud relays. No juggling six phone apps just to turn on a lamp.

<p align="center">
  <img src="assets/smarthome-pair.gif" width="100%" alt="Hold the button once, ask once — paired locally in seconds at 69 ms with zero cloud apps">
</p>

- **Plug it in and ask once.** Add a Shelly, Tasmota, ESPHome, Sonoff, Kasa, or Tuya switch or light simply by asking. Your nearest machine pairs it locally in seconds and remembers it on your home map — even when your internet is down.
- **Two identical plugs? Press the button once.** No guessing MAC addresses — press the physical switch on the plug you mean and HiveOS identifies it on the spot.
- **Built-in physical-world common sense.** Refuses to toggle a mystery plug drawing more than `5W` during setup (so it never power-cycles your espresso machine, freezer, or desktop). Locking a door takes one word; **unlocking a door refuses without your proof.**

---

## Memory that grows up with you

<p align="center">
  <img src="assets/living-memory.gif" width="100%" alt="Living memory: nighttime dreaming consolidation, sub-millisecond recall across 10,000+ memories, and life-change timeline">
</p>

- **Remembers your life as it changes.** Tell it *"I moved from Austin to Denver"* and it updates what's true today without erasing your history. Ask *"what did I say about Thursday?"* and it knows you said two till four on Monday in the den — and admits plainly when nothing is on record.
- **Fast at household scale.** Searches 10,000+ local memories in milliseconds while consolidating the day's conversations quietly overnight.
- **Knows who is talking — and respects *"off the record."*** Keeps private keeper memories separate from household guests, and writes nothing to memory or history the instant you open an incognito turn.

---

## Your machines, one honeycomb

Start with a single laptop, mini-PC, or desktop. Add another machine whenever you want — a gaming PC, an old workstation, a Raspberry Pi in the kitchen, your Android phone. Every machine you add lends its screen, speakers, mic, camera, storage, and compute to the same assistant.

<p align="center">
  <img src="assets/body.svg" width="100%" alt="Your machines working together as one honeycomb">
</p>

<p align="center">
  <img src="assets/encrypted-mesh.gif" width="100%" alt="End-to-end encrypted mesh with multi-machine GPU offload and under 0.5 percent idle CPU">
</p>

### One promise: your computer stays yours first

<p align="center">
  <img src="assets/installer-promise.png" width="92%" alt="HiveOS installer promise: this machine is yours first, yielding GPU power the moment you launch a game or heavy work">
</p>

Launch a game on Steam, open a video editor, or sit down for heavy work — **HiveOS gets out of your way in under a second.** Your graphics card is handed straight back to you automatically, the Messenger seamlessly steps onto another idle machine in your house without losing the thread, and everything settles back in once you close the game. Across your fleet, idle machines sit quietly at **under 0.5% CPU** all day and night.

<p align="center">
  <img src="assets/mark-strip.svg" width="100%" alt="The Hive mark in its six states: here, loading, doing, doctor, critical, down">
</p>

---

## Your fingerprint is the lock

An assistant with real hands shouldn't run on blind trust. HiveOS draws a hard cryptographic line between **everyday convenience** and **anything that cannot be undone**.

<table>
  <tr>
    <td width="38%" align="center">
      <img src="assets/phone-fingerprint.png" width="100%" alt="Android fingerprint approval sheet highlighting untrusted outside words and irreversible action notice">
      <br><sub><b>What you see is what you sign.</b> Outside words from mail or the web are called out in red so prompt injection can never impersonate you.</sub>
    </td>
    <td width="62%" align="center" valign="middle">
      <img src="assets/installer-pair.png" width="100%" alt="HiveOS installer pairing your phone as the hardware fingerprint key">
      <br><sub><b>Paired once during setup</b> — your phone holds the keys, never any server.</sub>
      <br><br>
      <div align="left">
        <ul>
          <li><b>End-to-end encrypted by default.</b> Memories, chats, pictures, and files are stored as ciphertext. Locking a frame (or the whole Hive) stays sealed across reboots until your phone unlocks it.</li>
          <li><b>Irreversible actions wait for your fingerprint.</b> Sending an email to someone new, unlocking a door, deleting permanently, or changing trust rules pops a signed card on your phone showing the exact call — never a summary written by an AI.</li>
          <li><b>Everything else runs right away with an undo.</b> Reversible actions execute immediately and leave a receipt you can roll back with one phrase.</li>
          <li><b>Signed updates & zero-trust boundaries.</b> Every machine in your Hive proves its identity cryptographically, updates only install with your signature, and an emergency lock freezes the whole house in an instant.</li>
        </ul>
      </div>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/rules.svg" width="96%" alt="Three rules: opening needs your fingerprint, secrets stay home, your word for the irreversible">
</p>

---

## A private workshop in your terminal

Talk to Rocky in the living room, then sit down at your desk and type `hive`.

<p align="center">
  <img src="assets/tui-messenger.png" width="96%" alt="HiveOS Messenger split-pane terminal showing Rocky conversation beside the live multi-machine Hive panel">
  <br><sub><b>Messenger + live fleet view</b> — watch every room, GPU, and machine in real time (including your gaming PC giving way automatically).</sub>
</p>

<p align="center">
  <img src="assets/tui-term.png" width="96%" alt="HiveOS native terminal running verified greenhouse tests with real command receipts">
  <br><sub><b>Verified workshop terminal (<code>hive term</code>)</b> — local coding, shell runs, code review, research, and writing where "done" only counts when the real command passes.</sub>
</p>

Behind the one voice you talk to, specialist **bees** fly out to whichever machine suits the job while Rocky stays free to keep talking with you:

<p align="center">
  <img src="assets/bees.svg" width="96%" alt="Who lives in a Hive: You, Keepers, Messengers, and Stewards">
</p>

- **Real work while you keep talking.** Ask for research, a long-form draft, a code fix, or a multi-perspective second opinion — bees work in parallel on free machines and report back with real receipts.
- **Self-healing overnight.** A doctor bee catches faults, diagnoses stuck services, and cleans up stale caches before you wake up — never touching your own files.
- **Run commands & move files across your house without SSH.** `hive status`, `hive run workshop 'ls -la'`, `hive copy studio:~/renders ./`, or offload heavy batch jobs across idle GPUs with `hive collab`.
- **Plays nice with your favorite tools.** Works out of the box with `hive term`, exposes an OpenAI-compatible local gateway on your network, and automatically wires up [Hermes](https://github.com/NousResearch/hermes-agent) with the HiveOS skin and plugin if you have it installed.
- **Even a live gaming co-pilot.** Includes a dedicated companion caste built for live colony-sim gameplay (starting with RimWorld).

<p align="center">
  <img src="assets/cell-doing.svg" width="180" alt="Bees fly out to the machines that hold their work and home again">
</p>

---

## Download (`v0.3.0-alpha.9`)

> **Invite code required:** First-time graphical setup requires a signed `HIVE-...` invite code.

Grab the latest builds from [**Releases (`v0.3.0-alpha.9`)**](https://github.com/CharlesMod/hiveos/releases/tag/v0.3.0-alpha.9) or directly below:

| Platform | Graphical Installer | Standalone CLI / Daemon |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | [`hiveos-install-darwin-arm64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hiveos-install-darwin-arm64) | [`hive-darwin-arm64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hive-darwin-arm64) |
| **macOS (Intel)** | [`hiveos-install-darwin-amd64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hiveos-install-darwin-amd64) | [`hive-darwin-amd64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hive-darwin-amd64) |
| **Windows (x86_64)** | [`hiveos-install-windows-amd64.exe`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hiveos-install-windows-amd64.exe) | [`hive-windows-amd64.exe`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hive-windows-amd64.exe) |
| **Linux (x86_64)** | [`hiveos-install-linux-amd64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hiveos-install-linux-amd64) | [`hive-linux-amd64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hive-linux-amd64) |
| **Linux (ARM64 / Raspberry Pi)** | [`hiveos-install-linux-arm64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hiveos-install-linux-arm64) | [`hive-linux-arm64`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hive-linux-arm64) |
| **Android Companion (Android 12+)** | [`hiveos-0.3.0-alpha.9-android.apk`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/hiveos-0.3.0-alpha.9-android.apk) | *(in-app updates included in Settings)* |

Checksums: [`SHA256SUMS.txt`](https://github.com/CharlesMod/hiveos/releases/download/v0.3.0-alpha.9/SHA256SUMS.txt)

### Opening unsigned alpha builds

See [`OPEN.txt`](OPEN.txt) for complete platform notes.

- **macOS:** `chmod +x hiveos-install-darwin-arm64 && ./hiveos-install-darwin-arm64` — if blocked by Gatekeeper, approve under **System Settings → Privacy & Security → Open Anyway**.
- **Windows:** Double-click `hiveos-install-windows-amd64.exe` → **More info** → **Run anyway**.
- **Linux:** `chmod +x hiveos-install-linux-amd64 && ./hiveos-install-linux-amd64` (full-screen installer; press `Esc` anytime to return to your desktop).
- **Android:** Download `hiveos-0.3.0-alpha.9-android.apk` onto your phone and install it (upgrades cleanly in place; tap **Update app** in Settings for future releases).
- **Google Mail & Calendar (optional):** On first sign-in during setup, choose **Advanced → Go to HiveOS (unsafe)** on Google's unverified-app screen, or choose **later** — nothing else requires Google.

### After installing

- **Open the terminal:** Run `hive` (or `hive term`). If you have [Hermes](https://github.com/NousResearch/hermes-agent) installed, `hive term -hermes` automatically wires up the HiveOS plugin, Messenger skin, and local gateway.
- **Check your fleet:** Run `hive status` to see every machine, room, GPU, and bee at a glance.
- **Automatic GPU yielding for games:** Enabled by default — launching a game on Steam, Lutris, Proton, or any full-screen GPU app releases VRAM in under a second and restores automatically when you exit. Control manually anytime with `hive gpu yield`, `hive gpu yield -status`, and `hive gpu yield -release`.

---

<p align="center">
  <img src="assets/mark-here.svg" width="54" alt="HiveOS">
  <br>
  <sub>Local-first · Multi-device · Silent 24/7</sub>
</p>
