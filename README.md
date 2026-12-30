# MeshRelay

MeshRelay is a push-to-talk radio app for Android, built for public-safety and volunteer agencies. Users talk on shared channels through a MeshRelay server over the internet, over the local Wi-Fi network, or phone to phone with no network at all, and the app uses every path it has at once so a dropped link does not drop the conversation. With a server, an agency also gets unit status, emergency alerts, a dispatch console, channel history with transcripts, and bridges to LMR radios and Zello Work.

The server is a separate, open-source project: [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer) (AGPL-3.0).

## Download

**Latest release: [MeshRelay V4.4.67](https://github.com/RyanR3/MeshRelay/releases/latest)** (file `MeshRelay-V4.4.67-release.apk`), on the [Releases](https://github.com/RyanR3/MeshRelay/releases) page.

Requires **Android 8.0 or later**.

**[MeshRelay Lite](https://github.com/RyanR3/MeshRelayLite) 1.6**, the ATAK plugin that controls MeshRelay from inside ATAK, is on the [V4.2.0 release](https://github.com/RyanR3/MeshRelay/releases/tag/V4.2.0); the V4.4.6 release holds the app only. Lite is only for phones that run ATAK; without ATAK, download just `MeshRelay-V4.4.6-release.apk`. There is one plugin file per ATAK version:

| Plugin APK | ATAK version |
|---|---|
| `ATAK-Plugin-MeshRelayLite-1.6--5.6.0-civ-release.apk` | ATAK-CIV **5.6.x** |
| `ATAK-Plugin-MeshRelayLite-1.6--5.7.0-civ-release.apk` | ATAK-CIV **5.7.x** |
| `ATAK-Plugin-MeshRelayLite-1.6--5.8.0-civ-release.apk` | ATAK-CIV **5.8.x** |

An ATAK user needs only the plugin file: MeshRelay Lite 1.6 carries MeshRelay V4.2.0 and installs it from its pane, then offers **Update MeshRelay to V4.4.67**. It adds Find channels and shared-channel and area map markers. The MeshRelay Lite 1.5 files stay on the V4.2.0 release for anyone who needs the previous version. When a newer app is published here, the pane offers **Update MeshRelay** and downloads it from this repository's releases when you tap it. The plugin files are tak.gov-signed and load only on official ATAK.

### Install

1. Download the APK on your Android phone.
2. Open the file. If Android asks, allow your browser or file manager to install unknown apps.
3. Open MeshRelay. The first-run setup connects you to your agency's server with a QR code from your admin, or sets the phone up for local-only use, then walks you through the permissions.

**Updating:** install the new APK over the old one. Your channels, settings and sign-in are kept. This works from V2.2 and later.

**Coming from V1.x to V2.1.0:** those versions were signed with a different key, so Android will refuse to install over them. Uninstall the old app first, then install the new one. Channels and settings from the old install are not carried over.

**Hardware PTT buttons after an update:** some PTT buttons depend on MeshRelay's accessibility service, and Android switches it off whenever the app is updated. The app tells you once after each update if it needs turning back on. On Android 13 and later, if the switch is greyed out ("controlled by restricted settings"), open App info, tap the menu (top right) and choose **Allow restricted settings** first.

## Screenshots

Screenshots show V4.0; names are blurred. Since V4.0.1 the Messages and Contacts screens also have a **Search callsign** box at the top.

| | | |
|:---:|:---:|:---:|
| <img src="docs/screenshots/main.png" width="250" alt="Main screen"> | <img src="docs/screenshots/menu.png" width="250" alt="Menu"> | <img src="docs/screenshots/unit-status.png" width="250" alt="Unit status"> |
| Main screen | Menu | Unit status and EMERGENCY |
| <img src="docs/screenshots/channel-options.png" width="250" alt="Channel options"> | <img src="docs/screenshots/channel-history.png" width="250" alt="Channel History"> | <img src="docs/screenshots/settings.png" width="250" alt="Settings"> |
| Channel options | Channel History with transcripts | Settings |
| <img src="docs/screenshots/messages-tak.png" width="250" alt="Messages with TAK contacts"> | <img src="docs/screenshots/contacts-tak.png" width="250" alt="Contacts with TAK contacts"> | <img src="docs/screenshots/tactical-mode.png" width="250" alt="Tactical Mode"> |
| Messages with TAK contacts | Contacts with TAK contacts | Tactical Mode |

| | |
|:---:|:---:|
| <img src="docs/screenshots/landscape-right.png" width="400" alt="Landscape, PTT on the right"> | <img src="docs/screenshots/landscape-left.png" width="400" alt="Landscape, PTT on the left"> |
| Landscape, PTT on the right | Landscape, PTT on the left |

## Features

### Talking

- **Channels.** Colour-coded channels: 5 to 10 when you set them up on the phone, or the channels your agency defines on its server. Tap a channel to talk on it; **Always listen** keeps you hearing other channels too.
- **Listener count.** Each channel shows how many other people would hear you right now, with a radio mark on channels that have a radio behind them (server v4.14.0 or later; phones on the local network and Wi-Fi Direct are counted without one).
- **Dual watch.** Two channels side by side, each with its own PTT button (and its own hardware key if you want).
- **Automatic multi-path (default).** The app uses the server (internet), the local network (Wi-Fi or LAN multicast) and a direct phone-to-phone link at the same time. If one path drops, the others keep working. You can also choose a single path: Server only, Local only, or Wi-Fi Direct only. The local network path uses Wi-Fi, Ethernet or a hotspot, never mobile data or a VPN; **Settings > Connection > Local network interface** can pin one.
- **Phone to phone with no network.** The path the app calls "Wi-Fi Direct" uses Google Nearby Connections, which links nearby phones over Bluetooth and Wi-Fi without a router or mobile data.
- **Direct channels.** Side menu > New Direct Channel creates a channel that stays between nearby phones and never goes through the server.
- **Voice quality.** 16 kHz Opus audio, clean mixing when two people talk at once, a jitter buffer for poor networks, and a satellite mode (low bitrate, packet duplication) for satellite links.
- **Digital Radio Voice.** Optional effect that makes incoming voice sound like a digital LMR radio. Off by default; it changes only what you hear.
- **PTT tones.** Short local tones for floor granted or denied, queued, channel busy, PTT release and connection changes, with their own volume. **Empty channel tone** (on by default) plays a different press tone when nobody else would hear you; you still transmit.
- **Floating PTT button** to talk while another app is in front, and a **Duplex** option.

### Screen and layout

- **Status bar.** One line shows which paths are connected (Server, Local, Direct) and your unit status. A lock icon shows when the server connection is encrypted.
- **Bottom panels.** The menu, your status, channel options and every other pop-up slide up from the bottom of the screen.
- **Landscape Mode.** A two-pane layout with the channels on one side and a large PTT button on the other. Settings (and the menu) let you put the PTT button on the left or the right.
- **Tactical Mode.** A red-only, low-light theme on every screen, with the screen dimmed all the way down. Switch it on from the menu or Settings.

### Hardware PTT buttons

- **Samsung XCover key.** Assign the XCover side key to MeshRelay in Samsung's own button settings. It works in the background and with the screen off.
- **Any other button.** Volume keys, headset buttons, USB-C and Bluetooth PTT accessories, and the PTT keys on rugged phones can be assigned in Settings > Hardware PTT.
- **Channel knob or keys.** Two keys, or a handset's channel knob, can be assigned as Channel next and Channel previous in Settings > Hardware PTT; the app says the new channel's name. A preset sets up the Siyata SD7 Ultra's knob and PTT key.
- **Diagnostics.** Settings > Hardware PTT > Hardware Button Diagnostics shows every signal a button sends, so a button that does not work can be sorted out.
- **What other apps can do.** Many rugged phones report their PTT keys as Android broadcasts. MeshRelay acts on such a broadcast only for a button you have assigned in Settings > Hardware PTT, and Samsung's XCover key report is accepted only on Samsung phones, where only the system can send it. Other vendors' broadcasts are not protected by Android, so another app on the phone could imitate a button you have assigned. Install only apps you trust on phones used for PTT.

### Emergencies

- **Emergency alert.** Tap your status and choose **EMERGENCY**. A 3-second countdown lets you cancel. The alert goes to dispatch and to everyone on your channel, with your location, and keeps being re-sent until the server confirms it. With server v4.14.0 it also reaches other agencies that share a mutual-aid or shared channel with you.
- **Nearby phones.** The alert is also sent phone to phone over the local network and Wi-Fi Direct, so nearby MeshRelay phones are alerted even in another agency or with no server. Without a server you can still raise an emergency; it then reaches nearby phones only, not dispatch.
- When someone else raises an emergency you get an alarm tone, vibration and a red banner with **Tap to locate**, even with PTT tones off.
- **EMERGENCY channel** (server v4.7.0 or later). A listen-only channel above the channel list that every unit hears. While a unit's alert is active, the server moves that unit's audio there so the working channel stays clear.
- **Open mic after emergency** (Settings; on by default when your server has an EMERGENCY channel) keeps your microphone open until the emergency is cleared, so dispatch can hear what is happening. It keeps running with the app closed or the screen off, and a notification shows whether the microphone is on. An emergency that is still active comes back if the app is restarted; the open mic then waits for you to reopen it.
- Dispatch is reached only through a server connection. MeshRelay is not a replacement for calling 911 or for your agency's primary radio system.

### Security

- **Encrypted, authenticated server connection** (server v4.7.0 or later). Everything between the phone and the server is encrypted, and the server must prove its identity before the phone signs in. If a server's identity changes, the app warns you and does not connect.
- **One-time QR sign-in.** An admin can enroll a phone with a one-time QR code from the server dashboard. The phone gets its own key on first sign-in, so the code cannot be reused. Usernames and passwords still work.
- **Encrypted channels and Key Groups.** Channels can be encrypted with AES-256 keys, shared between phones as Key Groups. An encrypted channel whose key is missing, expired or unusable refuses to transmit and tells you to renew the key. Key updates sent between phones are signed, so a phone only accepts a new key from someone who holds the group's key.
- QR codes are never applied silently: you confirm the server or key first.

### Channel History and transcripts

- Each channel's menu has a **History** window. With server v4.6.0 or later it lists recent transmissions from the server (who, when, how long) with a transcript when your agency has transcription switched on. Tap play on any of them to catch up on traffic you missed.
- Without a server, or on Direct channels, it shows the audio the phone itself received while the app was open.

### Unit status and dispatch

- **Unit status.** Available, Busy, En route, On scene or Out of service, set from the main screen. Dispatch sees it and can set it for you.
- **Busy and Out of service mute channel audio** while you stay connected, on the map and reachable. An emergency on your channel still comes through.
- **Messages from dispatch** arrive as a "Dispatch" conversation, with replies and delivered and read marks. Dispatch is pinned at the top of Contacts.
- **Share location with dispatch** (on by default, Settings). Your position shows on your agency's dispatch console map, including with the screen off.
- **Share my position** (on by default, Settings). Sends your position to other phones on your channels and to your TAK server. Turn it off to stop; you still see others. During your own emergency alert your position is always sent.

### Messages, contacts and map

- Channel and direct text messages.
- Contacts list with voice calls.
- With a TAK server connected, TAK users show in Messages and Contacts with a **TAK** tag, their team colour and role. You can message them directly and find them on the map. On a busy server the lists show the nearest 200 (Messages also keeps anyone you have a conversation with), and the **Search callsign** box finds anyone else.
- Map of shared positions, with a channel picker and Street (OpenStreetMap), Satellite and Topo (USGS The National Map) map types. The Map button on a contact centres the map on that contact's last position. Positions shared between phones on an encrypted channel are encrypted with the channel key.

### Agency features (server)

- **Agency channel names.** Your agency names its channels on the server dashboard. Every phone and the dispatch console show the same names, updated live; they cannot be renamed on the phone.
- **Guest invites.** Side menu > Invite Guest shows a QR code that gives someone a temporary login in your agency (4 hours to 7 days).
- **LMR radio and Zello Work bridges.** A server can link channels to two-way radios and to Zello Work channels, in both directions. Bridged and mutual-aid channels show in your channel list like any other channel. With server v4.14.0 an agency can also link a radio into a shared channel it owns.

### TAK integration

- **TAK server.** Send your position to a TAK server with your callsign, team colour and role. All 14 TAK team colours are available. Certificate enrollment by credentials or QR code, with the server's certificate shown for you to confirm first.
- **TAK contacts and map.** TAK users appear in Messages and Contacts with a **TAK** tag, for direct messages and a map button. Only real TAK users are listed (a TAK app with a team set), not gateway feeds such as APRS or sensors. The map shows your TAK team-mates' positions, the nearest 300 in view on a busy server. The app keeps up to 5,000 TAK contacts, the nearest first.
- **Emergency in TAK.** While your own emergency is active and TAK is connected, your position in TAK shows a standard 911 alert.
- **Light on battery and data.** Position reports adapt to whether you are moving, how fast, and how much battery is left.
- **ATAK plugins.** MeshRelay ATAK plugins, which control MeshRelay from inside ATAK, are available separately.

### Battery

- MeshRelay lets the phone sleep while idle and wakes only when something arrives. GPS is used while you are moving and drops to a low-power check when you stop; it starts in low-power mode and turns on only when the phone really moves. While you stand still, dispatch gets your position every 4 minutes. When no nearby phones are around, the app looks for them less often, and local network traffic is never sent over mobile data.

## Requirements

- Android 8.0 (API 26) or later.
- Microphone permission. Location, nearby devices, camera (for QR codes, and the body cam on Siyata handsets) and notification permissions are requested for the features that need them. See [PRIVACY.md](PRIVACY.md) for what each one is used for.
- **For server features** (status, dispatch, emergencies, History from the server, guest invites, agency channel names, bridges): a [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer), run by your agency or hosted for it by R3 Systems. Some features need a recent server version, as noted above; v4.7.0 or later is recommended.
- **Without a server:** phones can still talk to each other on the same Wi-Fi or LAN (Local) and phone to phone over Nearby Connections, and an emergency still alerts nearby MeshRelay phones (not dispatch).

## What's new in V4.4.67

- **Direct talk screen:** a round talk button with a ring that moves with the voice, the time of the last talk, and buttons for Call, Text and Map. Direct talk now goes through the server when both people are signed in, which fixes choppy sound on some Wi-Fi networks.
- **Group members:** see who is in a group made with Create Group, and add or remove people if you made it. Needs MeshRelay Server v4.25.0 or later.
- **Groups are heard like any other channel:** with server v4.25.0 or later you hear a group only while it is selected or its Always listen is on. Before, it always played.
- **Siyata SD7 Ultra:** choose a contact on the top display and talk direct, answer a direct call with the knob, Dual PTT with channel B on a held button, and a top display that lights up for invites, requests and direct calls (the main screen lights up too; not while Out of service).
- **Video requests (Siyata handsets):** an administrator can ask for the body cam recordings on the handset. Nothing is sent unless the user answers Yes on the handset. Needs server v4.25.0 or later. New recordings are kept in Download/MeshRelay on Android 10 and later. See [PRIVACY.md](PRIVACY.md).
- **Fixes:** one callsign everywhere after the server changes it, channel changes on a poor connection, Always listen coming back on, and several dual watch faults that could send you out on the wrong channel.

## What's new in V4.4.66

- **Who's on this channel:** the channel options list the units tuned to a channel now and the units that have it on always-listen, and say when a radio or a dispatch console is on it. Needs MeshRelay Server v4.24.0 or later; other phones need no update to appear in the list.
- **Back by itself after an update:** when the app is updated while it is running, it starts again, reconnects and receives without anyone opening it. To talk, open the app or tap **Enable talking** on the notification (Android gives no microphone to an app that restarted without its screen).

## What's new in V4.4.64

- **Body cam over SRT:** several handsets can now stream to the same media server at the same time. Before, only the first one connected and the others stayed at "starting". Every handset that streams needs this version.
- **Siyata SD7 Ultra:** the PTT key and the channel knob work from the first start, without opening Settings (a handset already set up is not changed). A knob tap no longer flashes the previous channel on the top display.
- The streaming library no longer writes stream logins to the phone's system log.

## What's new in V4.4.61

- **Siyata SD7 Ultra:** the top display shows the channel, who is talking and emergencies, with a night mode; the SOS key raises and clears an emergency; the channel knob, side buttons and front button can be set up; group invites are answered with the knob. All of it is on one settings page, shown on Siyata handsets only.
- **Body cam (Siyata handsets only):** streams the camera to your own media server (RTSP, RTSPS, RTMP or SRT), with an optional watermark, sound and copy on the phone. By default it also starts when you raise an emergency, once a media server is set up. See [PRIVACY.md](PRIVACY.md).
- **Handset management (Siyata handsets):** with MeshRelay Server v4.21.0 or later the handset reports its status, an agency administrator can send and lock its settings and body cam setup, and the dispatch console can show the body cam.
- **BTECH BS-50 speaker-mic:** the PTT button and the channel rocker work.
- **Phones without Google Play services:** position sharing now works, and they keep listening on the local network while Wi-Fi is on.
- **Fixed:** the open mic after an emergency no longer closes when it is quiet; Direct channels appear and end properly on phones reached only over the local network; the app fully leaves a selected group or channel that is removed; the keyboard no longer covers the group name in Create Group on Android 17.

## What's new in V4.4.12

- **Out of service stops position sharing:** while your status is Out of service the app sends your position to nobody: not the server and dispatch console, not other phones, not TAK. The status tile now reads "Mute / No GPS". An emergency of your own still sends your position. With MeshRelay Server v4.20.1 or later your last position is also taken off the console map and out of TAK at once.
- **Position shown sooner:** the app reports its position as soon as it signs in and as soon as you leave Out of service, instead of up to four minutes later when standing still.
- **Landscape:** with Landscape Mode on, the Map now opens in landscape too.

## What's new in V4.4.11

- **Callsign from the server:** a MeshRelay Server (v4.20.0 or later) that takes its accounts from a directory can give each phone a tidier callsign, for example `ACFD-JSMITH` instead of the login name. The app takes it at sign-in; Profile shows it as set by the server. Nothing changes with other servers.

## What's new in V4.4.10

- **Voice calls and push to talk:** while a voice call is connected, the app no longer lets you transmit on a channel (on-screen PTT, hardware keys, the floating button, Full duplex). Before this, pressing PTT during a call sent your microphone to the channel too. When a call connects, any transmission ends and Full duplex is switched off. Everyone on V4.4.9 or earlier should update.

## What's new in V4.4.9

- **"is talking" label:** in portrait, the name of the person talking no longer covers the volume slider; it has its own line above it. Nothing else is changed.

## What's new in V4.4.8

- **Accessibility service:** before Android's Accessibility settings open, the app now explains what the hardware PTT service does and does not do, and asks you to agree. Nothing else is changed.

## What's new in V4.4.7

- **Setup links and codes:** an administrator can send a new user a setup link or a short one-time setup code instead of showing a QR code in person. Needs a MeshRelay Server that offers setup invites (a release after v4.18.2).
- **Confirmation** of the server and username before a scanned QR code or a setup link is applied.
- **Fixed:** a password typed in Settings just before tapping Log In could be lost.
- **Android 16:** the app targets API level 36, with screens adjusted for Android 15 and later.

## What's new in V4.4.6

- **Voice calls:** tapping the speaker button during a call no longer stops your microphone. The same fix covers a headset connecting or disconnecting while you talk.
- Nothing else is changed; V4.4.6 works with the same servers as V4.4.5.

## What's new in V4.4.5

- **Mutual aid between agencies:** voice calls, map positions, texts and direct talk now work between units of two linked agencies over the server. Both phones need V4.4.5.
- A unit of a linked agency that is also on your Wi-Fi is listed once in Contacts, not twice.
- Nothing else is changed; V4.4.5 works with the same servers as V4.4.4.

## What's new in V4.4.4

- **Channel next / Channel previous keys** (Settings > Hardware PTT): step through your channels with two hardware keys or a handset's channel knob. The app says the new channel's name. A **Siyata SD7 Ultra preset** sets up that handset's knob and PTT key in one tap.
- **Create Voice Group** is removed from the Contacts screen; **Create Group** in the main menu replaced it.
- Nothing else is changed; V4.4.4 works with the same servers as V4.4.3.

## What's new in V4.4.3

A fix release for direct talk and voice calls.

- **Direct talk and voice calls between different channels.** On the same Wi-Fi or LAN they used to arrive only when both phones had the same channel selected. They now arrive whichever channel each phone is on, and V4.4.3 also reaches phones still on an older version.
- **Direct talk through the server** now works between phones that have different encrypted channels selected, when the receiving phone holds the key.
- Channel talk is not changed; V4.4.3 works with the same servers as V4.4.2.

## What's new in V4.4.2

A small fix release.

- **Profile screen crash fixed.** Opening the profile (the person icon at the top right) closed the app when the callsign was longer than 12 characters. The callsign box there now accepts up to 32 characters, the same as the welcome screen.
- Renaming a channel with a very long name no longer risks the same crash.
- No other changes; V4.4.2 works with the same servers as V4.4.1.

## What's new in V4.4.1

A small update: the channel list shows **Always listen** more clearly.

- The second bar that appeared beside a channel's colour bar while Always listen was on is gone.
- Instead, a green headphone icon sits over the middle of the channel's colour bar, and the bar turns light blue while Always listen is on. When you turn Always listen off, the bar goes back to the channel's own colour. (In Tactical Mode the icon and bar keep the Tactical Mode colours.)
- Channel rows no longer shift when you turn Always listen on or off, which leaves more room for long channel names.
- Always listen itself works as before. No other changes; V4.4.1 works with the same servers as V4.4.0.

## What's new in V4.4.0

**This is a required update.** MeshRelay Server v4.15.0 accepts only the encrypted sign-in, so MeshRelay now signs in only that way and remembers your server's key. Big agencies get a faster roster, device management (MDM) can set up the sign-in, and direct talk uses much less data.

**Why this update is required**
- MeshRelay Server v4.15.0 accepts only the encrypted sign-in. Apps older than V3.16.4 cannot sign in to it at all.
- V4.4.0 works with MeshRelay Server v4.7.0 and later. **Servers older than v4.7.0 are no longer supported by this app:** it cannot sign in to them. Ask your server administrator to update the server before you update the phones.
- When a server does not answer the encrypted sign-in, the status line now says "The server did not answer. It may be offline, or it may need updating." instead of only "Reconnecting".
- When a server says it needs a newer app, MeshRelay shows the server's message and how to fix it, instead of a wrong-password error.

**Encrypted sign-in only**
- MeshRelay now signs in to a server only with the encrypted sign-in. The older, unencrypted sign-in has been removed, and the app never falls back to it, not even when the server does not answer. No sign-in details, audio or messages go to the server unencrypted.
- **The server's key is remembered.** The phone stores your server's identity key from the server QR code, or at the first sign-in with a typed password. After a first sign-in with a typed password, the app shows the start of the key so you can compare it with the server fingerprint on the dashboard.
- If a server later shows a different key, the phone refuses to sign in and shows both keys (the stored one and the server's). This protects you from a device pretending to be your server.
- **Settings > Connection > Forget server key:** use this only when your agency reinstalled or moved the server and the phone now refuses it. The phone then saves the server's key at the next sign-in. Scanning a new server QR code also works.
- A server QR code whose key is damaged is refused, with a request for a new QR code. A QR code without a key (from an older dashboard) still works as before. When you scan a QR code that carries a key, the confirmation shows the start of that key.
- **Guest invites** made in the app now carry the server's key, so the guest's phone knows the right server from the start.

**Large agencies**
- With MeshRelay Server v4.15.0, the roster (who is online) comes in pages and then only changes, instead of the whole list every time. This is faster and uses less data on servers with many users. With older servers the app uses the old roster, as before.
- The Contacts and Messages lists stay smooth with thousands of names.
- **Create Group** and **Create Voice Group** now have a search field and an "n selected" line instead of one check box per name, so they open quickly on big servers. Your selection is kept while you search.

**Device management (MDM)**
- An MDM that supports Android managed configuration (for example Samsung Knox) can now set up the server sign-in, so nobody has to type a password or scan a QR code. Keys: `server_address`, `username`, `password`, `agency_id`, `callsign` (optional) and `server_key` (optional).
- When the MDM sets the sign-in, the first-run screens skip the server step, and Settings > Connection shows "Server sign-in set by your organisation."
- Administrators: see the admin guide, [MeshRelay: server sign-in by MDM (managed configuration)](https://github.com/RyanR3/MeshRelay/blob/main/docs/MDM-managed-configuration.md), for each key, examples and the rules.

**Direct talk**
- Direct (person-to-person) talk is now always compressed with Opus, the same as channel audio. It uses much less data. Phones with older app versions can still hear it.
- **Hardware PTT keys now talk direct while the direct-talk screen is open.** Every PTT key (XCover key, Bluetooth and USB PTT buttons, A/B keys) talks to that person instead of keying your channel. When you leave the direct-talk screen, the keys go back to your channel. A press that started direct never keys the channel.
- **Voice groups:** voice group audio is now labelled correctly as Opus, so members hear it clearly.

**Dispatch can talk to one unit (needs MeshRelay Server v4.15.0)**
- A dispatch console on the new server can talk to one unit directly. The app plays it like any direct talk, shows who is calling and lets you answer.

**Requirements**
- MeshRelay Server v4.7.0 or later. Older servers are not supported.
- The paged roster and dispatch talking to one unit need MeshRelay Server v4.15.0.
- Device management needs an MDM that supports Android managed configuration.

**Known limits**
- After a server is reinstalled or moved, phones refuse it until someone uses **Forget server key** or scans a new server QR code.
- On a phone whose sign-in is set by device management, the MDM's server key wins: Forget server key stores the organisation's key again.

## What's new in V4.3.0

MeshRelay emergencies now reach nearby phones directly, even without a server, and the emergency open mic keeps running with the app closed. Channels show how many people are listening, and the app uses less battery.

**Emergencies: nearby phones**
- Your emergency is now also sent phone to phone, over the local network and Wi-Fi Direct, every few seconds while it lasts. Nearby MeshRelay phones ring, show a red **Nearby emergency** banner with your last known position, and play your audio as emergency audio, even when they are in another agency or have no server. The banner says the alert was not confirmed by a server.
- When the server also alerts the same unit, the phone shows one banner (the server's), rings once and plays the audio once.
- Each emergency is signed with a new key, so no other phone can move, refresh or clear your alert. On an encrypted channel the alert is encrypted with the channel key, like your audio.
- **No server?** You can now raise an emergency with only the local network or Wi-Fi Direct. The app warns that dispatch will not be alerted and sends to nearby phones only. The open mic is not opened automatically in this case; PTT works as usual.
- A nearby alert from a channel you do not have lets you choose to listen to that unit's audio. **Hide** on a nearby alert hides it and stops playing its audio as emergency audio.
- Fixed: a nearby phone of another agency on the same local channel heard your emergency open mic as ordinary channel audio, with no alert.

**Emergencies: other agencies (needs MeshRelay Server v4.14.0)**
- The server now also alerts phones of another agency that has a mutual-aid or shared channel on in common with the unit. They see the unit as "callsign [Agency]" and hear it on their EMERGENCY channel.

**Emergency open mic**
- **Open mic after emergency** now keeps sending with the app swiped away, the screen off or the phone locked, until the emergency is cleared.
- A notification shows whether the microphone is really on. If Android stops the microphone, the notification says so and has a **Reopen mic** button.
- The open mic goes to the server only after the server has confirmed your emergency, so it never goes out on your working channel or a radio linked to it.
- While it runs, a PTT press, a channel change or closing the screen does not end it. Voice calls and Full Duplex are not available. **Stop MeshRelay** closes the microphone; the emergency stays up.
- **Restored after a restart.** If MeshRelay is restarted while your emergency is active (for example, Android closed it), the emergency comes back and is sent again. The open mic stays off until you tap to reopen it. An emergency is not restored when more than 35 minutes have passed.

**Emergency alerts from others**
- Alerts no longer disappear after 10 minutes while the emergency is still active. They stay until the server clears them, or until 35 minutes after the server last showed the emergency was alive.
- **Hide** now keeps a server alert hidden on your phone until it is cleared. It no longer comes back and rings again when the unit's phone re-sends it. Hiding never changes the emergency for anyone else.

**Listener count and empty channel tone**
- Each channel shows a person icon with how many other people would hear you right now. A dash means the number is not known (never a false 0); a dimmed number is 0 or out of date. With a server, the count needs MeshRelay Server v4.14.0. Phones on the local network and Wi-Fi Direct are counted too.
- A small radio mark shows on radio-bridge (LMR) and Zello channels, and on shared channels with a radio linked.
- New **Settings > Empty channel tone** (on by default, with the PTT tones on): when nobody else would hear you, the press tone is a different, softer one. You still transmit. The first time in each session a short note says "Nobody else is on this channel".
- The empty channel tone never plays on radio-bridge or Zello channels, on shared channels with a radio linked, on the EMERGENCY channel, during your own emergency, when a dispatch console is on the channel, or when the count is not known or out of date.

**Shared channels with a radio (needs MeshRelay Server v4.14.0)**
- An agency can link one of its LMR radios into a shared channel it owns. The radio's traffic is heard on the shared channel and, if the owning agency allows it, talking there keys the radio, also for other agencies. These channels show the radio mark.
- "Listen only" on a shared channel row now stays readable when the channel's area name is long.

**Tones**
- The queued tone ("Queue and replay" floor control) now plays. Before, it never sounded. It is not transmitted.
- With the app in the background, a refused or pre-empted PTT press during your own emergency is now recognised: the press stops and its tone plays. Refusal tones that sound while the microphone is open are not transmitted.

**Battery**
- Local network traffic (audio, presence, positions, channel names, key updates and nearby emergency alerts) now goes out only on a local network: Wi-Fi, Ethernet or a hotspot / tethering. It is never sent over mobile data or a VPN, where it could not reach anyone.
- GPS now starts in its low-power mode and turns on when the phone really moves. A single jumpy indoor position no longer turns it on. During any emergency GPS stays on.
- While you stand still, the dispatch console gets your position every 4 minutes instead of every minute, sent together with the connection's keep-alive. While moving, and during an emergency, nothing changes.
- The phone no longer sends extra keep-alives to the server between the server's own checks.
- The map screen's GPS now stops when the map is not on screen, and the map no longer sends its own position broadcast every 5 seconds.
- Settings > View logs now starts with traffic and GPS counters (counts only), to help find battery problems.

**Local network**
- ZeroTier and other VPNs are no longer used for the Local path. Before, the app preferred a VPN interface for local audio when there was one. Phones that talked to each other over a VPN should use a server instead.
- New **Settings > Connection > Local network interface**: **Automatic** (Wi-Fi, then Ethernet, then hotspot / tethering) or a fixed choice, for example when a wired mesh radio and Wi-Fi are connected at the same time. A VPN chosen in an older version is cleared and Automatic is used.

Includes everything in V4.2.0.

## What's new in V4.2.0

MeshRelay now remembers **Always listen** on radio-bridge, Zello and mutual-aid channels across restarts, and is ready for the next MeshRelay Lite, which adds shared channels to ATAK.

**Always listen is remembered**
- **Always listen** on radio-bridge (LMR), Zello and mutual-aid channels now comes back after you stop and reopen MeshRelay, swipe it away, or restart the phone. Before, only your agency's own channels kept it.
- It comes back only on the same server and sign-in, and only once the server confirms the channel is still there under the same name. If the server removes the channel or gives its number to another channel, always listen stops on it.
- With **Start on boot** on, a remembered channel is heard after a restart without opening the app.
- Always listen on a group someone invites you to lasts for the session only.
- Fixed: agency channels added to the list after the app opened (when the server sends your agency's channel list) lost their always listen setting.

**Ready for MeshRelay Lite 1.6 (coming, not released yet)**
- The next MeshRelay Lite will let you find and add the server's shared channels from inside ATAK, and use shared-channel map markers: see a channel's details, listen to it, stop, or make it your channel. Shared channels need server v4.12.0 or later; the map markers also need MeshRelay Server v4.13.0.
- Listening to a channel from a map marker is temporary and is not remembered.
- When MeshRelay refuses a PTT or Dual Watch request from ATAK (for example on a listen-only channel), it now tells MeshRelay Lite why.

Includes everything in V4.1.0.

## What's new in V4.1.0

MeshRelay now keeps working with its screen closed, can start when the phone starts, and adds shared channels and channel pictures (with server v4.12.0).

**Runs in the background**
- Swiping MeshRelay away or pressing Back no longer disconnects it. It stays signed in, keeps playing your channels, and PTT keys keep working. The notification has **Stop MeshRelay** to shut it down completely (it asks first).
- With the screen closed you can still transmit, use **Full Duplex** and **Dual Watch**, and control all of it from MeshRelay Lite in ATAK.
- An incoming voice call rings with the screen closed: a banner with **Answer** and **Decline** while the phone is in use, or the call screen over the lock screen.
- A group invite that arrives while the screen is closed or the phone is locked shows a notification; open the app to join or decline.
- The app remembers the channel you were on.

**Start on boot (optional)**
- New **Settings > Connection > Start on boot**, off by default. After a restart MeshRelay signs in again and plays incoming audio without opening its screen.
- The microphone stays off after a boot start until you tap **Enable talking** in the notification or open the app. Android does not allow a microphone to be opened at boot, so a PTT press before that is refused with the denied tone rather than sending silence.
- On a phone with a PIN or password, Android starts apps only after the first unlock.

**Shared channels and channel pictures (need MeshRelay Server v4.12.0)**
- **Find Channels** lists the channels the server shares with your agency. Add the ones you want; some are listen only.
- Channels can show a small picture, such as an agency logo, set on the server. Channels without one show a plain shield.

**Talking and listening**
- The Push to Talk button shows the name of the channel you will talk on.
- Automatic connection mode: fixed doubled or echoing audio when a phone received the same transmission over more than one path with different delays. Each talker is now played from one path at a time, and the app moves to another path only when that one stops or is clearly losing audio.
- Dual Watch on a server: channel B is now heard and transmitted on correctly.
- The QR scanner opens the way you are holding the phone instead of sideways.

**Fixed**
- "Incoming PTT Call" alerts that appeared every couple of minutes with the screen closed. They were position updates from other phones, not calls.
- The app joined its channel twice each time it was opened.
- A second caller while you are in a call now gets "busy" straight away instead of ringing out.

Includes everything in V4.0.5.

## What's new in V4.0.5

Smoother set-up with MeshRelay Lite (ATAK plugin). MeshRelay Lite 1.3 can install and update MeshRelay from inside ATAK.

**ATAK link**
- When MeshRelay Lite installed the app, MeshRelay asks "Allow this ATAK to control MeshRelay?" as the last step of first-run set-up, instead of waiting until Lite first tries to connect.
- If an ATAK asks for control while MeshRelay is open, the question shows straight away instead of the next time you open the app.
- New **Settings > ATAK control** lists the ATAK builds you allowed or refused. **Forget** removes an answer, and MeshRelay asks again the next time that ATAK connects.
- An ATAK you have not allowed is told only that your approval is needed (or that you refused), so Lite can say so instead of "Connecting...". It still gets nothing else.
- MeshRelay tells Lite which server you are signed in to, so Lite offers play only on that server's radio channel markers.

Includes everything in V4.0.4.

## What's new in V4.0.4

The first public release.

- **Licence and privacy.** Settings > About now shows the app's licence, a privacy note and the open-source licences of the components it uses.
- **Map attribution.** The map credits OpenStreetMap contributors and USGS The National Map.
- **Share my position.** A new switch in Settings (on by default) stops sending your position to other phones and to TAK. You still see everyone else. During your own emergency alert your position is still sent.
- **Housekeeping.** Removed an unused sound. Tightened what the accessibility service and hardware-key broadcasts can do. Button presses are no longer written to the system log, except for your PTT buttons and while Button diagnostics is open. The link screen MeshRelay Lite uses to find the app no longer does anything when another app opens it.

Includes everything in V4.0.3.

## What's new in V4.0.3

MeshRelay Lite (ATAK plugin) now shows every channel, and your own emergency shows in TAK.

**ATAK link**
- Fixed: MeshRelay Lite could show an old, shorter channel list (for example 10 of 20 channels) when the MeshRelay screen was closed. Lite now always gets the full, current list, with MeshRelay in the background.

**TAK**
- When you raise an emergency in MeshRelay and TAK is connected, your position in TAK shows a standard 911 alert, visible to every TAK user. It clears when the emergency is cleared. A cancelled countdown sends nothing.

## What's new in V4.0.2

MeshRelay Lite (ATAK plugin) can now listen to a radio channel from its map marker, and keeps playing with MeshRelay in the background.

**ATAK link**
- Press play on a radio channel's map marker in ATAK to listen to it through MeshRelay. Audio keeps playing with the MeshRelay screen closed. It is listen-only: the microphone is never opened for it.
- Channels you listen to this way are not added to your own always-listen list in MeshRelay.
- Listening stops when the channel is removed by the server or MeshRelay disconnects from the server.

## What's new in V4.0.1

**Update if you use a large TAK server.**

**TAK**
- Large servers: contacts and map markers no longer flash on and off on servers with around a thousand or more units. V4.0 kept at most 1,000 and kept swapping them; V4.0.1 holds up to 5,000 and keeps the nearest.
- People, not feeds: only real TAK users are listed. A position must come from a TAK app with a team set, so tracks added by gateways such as APRS feeds or sensors are hidden.
- With many contacts: the map draws the nearest 300 in view. Messages lists the nearest 200 plus anyone you have a conversation with; Contacts lists the nearest 200. A new **Search callsign** box on both screens finds anyone.
- TAK reports with impossible positions are ignored (one could freeze the Map screen), and a contact can no longer stay listed for more than 24 hours without reporting again.

**If someone is missing from your TAK list:** V4.0.1 hides anything that is not a TAK app with a team set. If a real user is hidden, tell your administrator.

**Map and contacts**
- Satellite and Topo map types were blank (the map service behind them had been retired, and a zoom limit stopped Topo loading close in). Both work again, and a map type that cannot load falls back to the street map with a notice.
- The Map button on a MeshRelay contact now centres the map on that contact's last position.
- The Contacts list no longer blinks when it refreshes.

**Large text**
- At a large font or display size, Settings rows no longer squeeze their titles into a one-letter column. Labels shrink instead of breaking mid-word, and the status line stays on one line.

## What's new in V4.0

**Update now if you use a TAK server.** Every earlier version could crash after a few minutes connected to a busy TAK server. V4.0 fixes this.

**New look**
- One-line status bar, with a lock icon when the server connection is encrypted.
- The menu and the status panel slide up from the bottom, and every pop-up in the app is now a bottom panel.
- Redesigned Settings screen.
- Landscape Mode: a two-pane layout, with a setting to put the PTT button on the left or the right.
- Tactical Mode now covers every screen: red only, with the screen dimmed all the way down.

**TAK**
- Fixed the crash on busy TAK servers (see above).
- Much lower battery and data use: position reports adapt to movement, speed and battery level, and the phone is no longer kept awake.
- All 14 TAK team colours, including Dark Blue and Brown.
- TAK users show in Messages and Contacts with a TAK tag, with direct messaging and a map button.
- The TAK map shows your team-mates' positions only.
- "All Chat Rooms" is removed.
- The TAK certificate confirmation can no longer be missed if you leave Settings while the app checks the server.

**Audio and connection**
- Smoother audio on unstable Wi-Fi: audio packets that arrive late or out of order are put back in order instead of being dropped.
- A dead server connection is noticed sooner and the app reconnects faster.
- Less battery use when no nearby phones are around.

**Security and keys**
- Channel key updates sent between phones are now signed.
- Create Key Group lists only the channels that exist on the phone.

## Licence

MeshRelay is closed source. It is free to use, and you may redistribute unmodified copies of the published APK (for example in an app catalogue or MDM) as long as the licence and third-party notices go with it and no fee is charged for the app. See [LICENSE](LICENSE) for the full terms, including the warranty disclaimer.

## Privacy

MeshRelay has no analytics, advertising or crash reporting. See [PRIVACY.md](PRIVACY.md) for what is sent where and what each permission is used for.

## Third-party software

MeshRelay uses open-source components under their own licences. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt), also shown in the app under Settings > About.

## Support

Report problems and ask questions on the [Issues](https://github.com/RyanR3/MeshRelay/issues) page. For accounts, channels or server problems, contact your agency's MeshRelay administrator.

## Trademarks

MeshRelay is not affiliated with or endorsed by the TAK Product Center, Zello, Samsung or any radio manufacturer. Names such as ATAK, TAK, Zello, Samsung and XCover are trademarks of their respective owners.
