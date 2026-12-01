<p align="center"><img src="icon.png" width="120" alt="Waypoint Lab icon"></p>

<h1 align="center">Waypoint Lab</h1>

<p align="center">Change your iPhone's GPS location: pin, route or joystick. No jailbreak. iOS 27+.</p>

<p align="center">
  <a href="https://github.com/0xProbabillity/waypoint-lab/releases/latest/download/WaypointLab.ipa"><b>⬇️ Download WaypointLab.ipa</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/0xProbabillity/waypoint-lab/releases/latest/download/Waypoint-Lab-install-guide.pdf">📄 Install guide (PDF)</a>
</p>

---

## Install & user guide

Waypoint Lab changes the GPS location your iPhone reports to other apps. Drop a pin anywhere in the world,
replay a walking, cycling or driving route, or steer with a joystick. Everything runs on the iPhone itself:
no jailbreak, no Mac or PC running in the background, no server.

Waypoint Lab was built for testing location-based apps. Use it on your own device and at your own risk:
some apps and games (Pokémon GO, Snapchat, dating apps and similar) treat a changed location as cheating and
may suspend your account.

---

## What you need

- An iPhone on **iOS 27 or later**
- An **Apple ID** to sign the app (a free one works; a spare account is a good idea)
- The **Waypoint Lab IPA**: https://github.com/0xProbabillity/waypoint-lab/releases/latest/download/WaypointLab.ipa
- One sideloading tool: **SideStore** (on the iPhone) or **Sideloadly** (on a Mac or PC)
- **Wi-Fi** for the first setup
- **LocalDevVPN** (free on the App Store) — only if you install with a free Apple ID; see step 4

## 1. Install the IPA

Pick one method.

### Option A — SideStore (on the iPhone)

1. If you don't have SideStore yet, install it with the official guide at sidestore.io.
   Setting up SideStore needs a computer once.
2. Download the Waypoint Lab IPA on your iPhone (Safari saves it to **Files → Downloads**).
3. Open **SideStore → My Apps**, tap **+**, and pick the IPA.
4. Wait for SideStore to sign and install it. Waypoint Lab appears on your Home Screen.

### Option B — Sideloadly (Mac or PC)

1. Install Sideloadly from sideloadly.io and connect your iPhone with a cable.
2. Drag the IPA into Sideloadly, type your Apple ID and press **Start**.
3. Enter your Apple ID password when Sideloadly asks for it.
4. On the iPhone, open **Settings → General → VPN & Device Management**, tap your Apple ID and tap **Trust**.

> **Free Apple ID?** Apps signed with a free Apple ID expire after **7 days**. Refresh Waypoint Lab in SideStore
> (or reinstall it with Sideloadly) before then. Your saved places and routes stay.

## 2. Turn on Developer Mode

1. Open **Settings → Privacy & Security → Developer Mode** (it appears once a sideloaded app is installed).
2. Turn it on and restart the iPhone when asked.
3. After the restart, confirm **Turn On** and enter your passcode.

## 3. Pair Waypoint Lab with your iPhone (one time)

1. Connect to Wi-Fi and open **Waypoint Lab → Setup → Pair This iPhone**.
2. Allow **Local Network** access and **notifications** when iOS asks.
3. Go to **Settings → Privacy & Security → Developer Mode** and tap **Pair with Waypoint Lab**
   (under *Other Devices*).
4. Enter the **six-digit code**. It's in the notification, on the Dynamic Island / Lock Screen,
   and in Waypoint Lab.
5. Back in Waypoint Lab, Setup shows **Paired**.

## 4. Connect the local tunnel

Waypoint Lab talks to the iPhone's built-in developer service through a small on-device tunnel.
It only routes one private address on the phone; your normal internet traffic is untouched.

- **Installed with a paid developer account:** open **Setup → Local Tunnel → Connect Tunnel** and tap
  **Allow** on iOS's VPN prompt. Done.
- **Installed with a free Apple ID** (most people): free signing can't include a VPN, so Waypoint Lab switches
  to **LocalDevVPN** automatically.
  1. Tap **Get LocalDevVPN** in Setup and install it from the App Store.
  2. Open LocalDevVPN, tap **Connect**, and allow the VPN configuration.
  3. Return to Waypoint Lab and tap **Check Tunnel**. It should say **LocalDevVPN connected**.

Then tap **Check Connection**. *"This iPhone's developer location service is ready"* means you're set.

## 5. Change your location

### Pin — jump anywhere
1. Choose **Pin**. Search for a place, paste coordinates (e.g. `48.8584, 2.2945`), or tap the map.
2. Tap **Set Location**.
3. Open Apple Maps, Google Maps or any app — it now sees the new location.
4. Move the pin and tap **Update Location** at any time.

### Route — move along a path
1. Choose **Route**, then **Walk**, **Cycle** or **Drive**.
2. Pick a **Start** and a **Destination**, tap **Preview Route**, set the speed and tap **Start Route**.
3. Prefer your own path? Choose **Draw** and tap waypoints, or tap **Freehand** and draw with your finger.
   The **⋯** menu imports and exports GPX files and saves routes to your Library.
4. While it plays: **Pause**, **Resume**, change speed, **Reverse**, or **Redirect** to a new place.

### Joystick — walk around freely
1. Choose **Joystick**, pick a starting point and tap **Start Joystick**.
2. Hold and drag the stick to move continuously; the arrow buttons move in small steps.

**Tip:** for routes and the joystick, allow **Precise Location → While Using** and keep
**Settings → Background Playback** on. Leave Waypoint Lab open in the app switcher (don't swipe it away).

## 6. Get your real location back

Tap **Stop & Restore**. Your iPhone returns to its real GPS position within a few seconds.
Check it with **Setup → Read Location** or any maps app.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Developer Mode isn't in Settings | Install Waypoint Lab (or any sideloaded app) first, then look again. |
| "Couldn't find this iPhone's developer service" | Join Wi-Fi, check **Settings → Waypoint Lab → Local Network** is on, and retry. |
| "LocalDevVPN isn't connected" | Open LocalDevVPN, tap Connect, come back and tap **Check Tunnel**. |
| The tunnel won't connect | Turn off any other VPN (only one can run at a time) and retry on Wi-Fi. |
| "iOS rejected the pairing" | **Setup → Remove Pairing**, then pair again. |
| The app won't open after a week | The free signature expired: refresh it in SideStore or reinstall with Sideloadly. |
| Location stays changed after a crash | Open Waypoint Lab and tap **Stop & Restore**, or restart the iPhone. |
| Works on Wi-Fi but not on mobile data | Start the test on Wi-Fi; you can switch to mobile data once it's running. |

## Privacy

Waypoint Lab has no account, no analytics and no server. Your pairing record stays in the iPhone's Keychain,
and your places and routes stay on the device. Searching places uses Apple Maps.
