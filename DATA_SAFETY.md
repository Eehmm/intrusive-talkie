# RoadTalk — Google Play Data Safety Answers

_Reference for the Play Console → App content → Data safety form. Last updated: 2026-06-22._

Context: ships with the **default public MQTT broker enabled**. Voice is AES-GCM
end-to-end encrypted; no accounts, no analytics, no ads, no developer server, nothing stored.

## Overview
| Question | Answer |
|---|---|
| Does your app collect or share any required user data types? | **Yes** |
| Is all collected user data encrypted in transit? | **Yes** (AES-GCM E2E; MQTT over TLS) |
| Do you provide a way to request data deletion? | **No** (nothing is stored) |

## Data types
Only **one** type is declared. Everything else = **not collected**.

### Audio → Voice or sound recordings
- Collected: **Yes**
- Shared: **No** — the default public MQTT broker is an encrypted relay only; it
  cannot decrypt packets and is not an analytics/ad third party.
- Processed ephemerally: **Yes** — sent live, never recorded or stored.
- Required or optional: **Required**
- Purpose: **App functionality** (only)

### Not collected (mark "No")
- **Location** — location/nearby permission used on-device only for BT/Wi-Fi
  discovery; never logged or transmitted.
- **Photos and videos** — camera only scans a QR code locally; not stored or sent.
- Personal info, Financial info, Health, Messages, Contacts, Files,
  App activity / Analytics, Web browsing, Device or other IDs — none.

## Consistency notes
- Matches the privacy policy ("no data collected/stored, no server").
- Location *permission* exists without location *collection* — this is allowed;
  permissions are not the same as data collection.
