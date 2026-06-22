# RoadTalk — Privacy Policy

_Last updated: 2026-06-22_

RoadTalk is a closed-group, push-to-talk voice app used privately among people who share
a channel code. This policy describes what the app does with your data.

## What the app accesses

- **Microphone** — captured only while you hold the push-to-talk button, in order to
  transmit your voice to others on the same channel. Audio is sent live and is **not
  recorded or stored** by the app.
- **Location / Nearby devices (Bluetooth & Wi-Fi)** — used solely to discover and connect
  to other group members' phones over a local Bluetooth/Wi-Fi link when they are nearby.
  Your location is **not collected, logged, or shared**.
- **Camera** — used only when you choose to scan a channel QR code.
- **Notifications** — used for the persistent "session running" notification.

## How voice is transmitted

- Voice travels over two optional paths: the internet (an MQTT broker) and/or a direct
  local Bluetooth/Wi-Fi link.
- Every audio packet is **end-to-end encrypted (AES-GCM)** with a key derived from your
  channel code and optional PIN. Anyone relaying the traffic — including the broker —
  cannot decrypt it.

## Data collection and sharing

- RoadTalk has **no user accounts**, no analytics, and no advertising.
- The app does **not collect, store, or sell** personal data.
- The app's developer operates **no server**. If you use the default public MQTT broker,
  encrypted packets pass through that third-party broker in transit only; you can point
  the app at your own broker in Settings.

## Children's privacy

RoadTalk is not directed to children under 13 and does not knowingly collect any personal
information from them.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a revised
"Last updated" date.

## Contact

Questions about this policy: henrik90@hotmail.dk
