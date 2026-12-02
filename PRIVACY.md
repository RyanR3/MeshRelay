# MeshRelay privacy note

This note describes what the MeshRelay Android app (V4.3.0) does with your data. It is published by R3 Systems, the maker of the app. The app itself sends nothing to R3 Systems: it talks only to the server it is set up with. Who can see your data depends on who runs that server. Most servers are run by the agency that uses them. Where R3 Systems hosts the server for an agency, R3 Systems is that server's operator.

## In short

- No analytics, no advertising, no crash reporting, no tracking. The app does not report to R3 Systems on its own.
- What you say, type and share goes only to the places listed below: the MeshRelay server your agency set up, an optional TAK server you set up, other phones on your channels, the optional MeshRelay Lite plugin in ATAK on the same phone, map tile providers, and Google Play services.

## Where data goes

**The MeshRelay server your agency configures.** Its operator receives:
- your sign-in (username and password, or the one-time QR enrollment and the device key created from it);
- your voice transmissions, text messages, delivery and read marks, unit status and channel activity, including the shared channels you add from the server's channel list;
- emergency alerts, which include your location;
- your position for the agency's dispatch console map. **Share location with dispatch** is on by default and can be switched off in Settings.

The app also downloads from the server the small pictures (logos) your agency set for its channels.

The app also asks the server how many other people are listening on each of your channels. The server sends back only numbers: a count per channel, and whether a radio gateway or a dispatch console is on it. No names are sent with them. In the same way, other people's phones and the dispatch console see you counted in the number for a channel you are on, never your name. Nearby phones on the local Wi-Fi or LAN and over Nearby Connections are counted from the presence messages they already send. The counts are kept in memory only.

The server can record transmissions and create transcripts. How long recordings, transcripts, messages and positions are kept is decided by the server's operator under their own policy.

**Servers hosted by R3 Systems.** Some agencies have R3 Systems host their MeshRelay server. On a hosted server, R3 Systems has administrator access and can see everything the server holds: accounts, recordings, transcripts, messages and positions. That data is on the server only because the service needs it to work. R3 Systems uses its access only to run and support the service. It does not sell the data, does not use it for advertising or any other purpose, and does not share it with anyone outside your agency unless the law requires it. If you are not sure who runs your server, ask your agency's administrator.

**A TAK server (optional).** Only if you set one up in Settings. It receives your position (unless Share my position is off), callsign, team colour and role, the messages you send to TAK users, and, while your own emergency is active, a 911 alert with your position. TAK certificates you enroll are stored on the phone.

**Other phones.** Your voice, messages, callsign and position are shared with other MeshRelay phones on your channels: over the server, over the local Wi-Fi or LAN (multicast), and phone to phone using Google Nearby Connections (Bluetooth and Wi-Fi). On an encrypted channel these are encrypted with the channel key. **Share my position** in Settings (on by default) controls whether your position is sent to other phones and to an optional TAK server. When it is off, your position is not sent to them, except while your own emergency alert is active, when it is still sent. Positions of others are still received and shown.

**Nearby emergency alerts.** While your own emergency is active, the phone also announces it to nearby MeshRelay phones over the local Wi-Fi or LAN (multicast) and phone to phone (Nearby Connections), every few seconds until it ends, with or without a server: your callsign, your channel, your last known position (and how old that position is), the time on your phone's clock when each announcement was sent, and a one-time public key with a signature that lets nearby phones check that later announcements and the end of the alert come from the same phone. A new key is made for every emergency and thrown away when it ends; it is not linked to you or your phone in any other way. Your phone also keeps the random numbers that name its own last few emergencies (no other details) for a day, so it can tell its own announcements from those of another unit that uses the same callsign. These nearby phones may belong to other agencies or use no server at all, and they hear your audio as emergency audio. On an encrypted channel the announcement is encrypted with the channel key, so only phones holding that key can read it; on an unencrypted channel it is sent in clear and any nearby MeshRelay phone can read it. Announcements from other phones are shown on your phone the same way; they are not sent on to a server or a TAK server.

**MeshRelay Lite in ATAK (optional).** MeshRelay Lite is a plugin that lets ATAK on the same phone control MeshRelay. MeshRelay passes it, inside the phone and not over the network: whether you are connected and transmitting, your callsign, your channels and the selected one, who is talking, the volume, full-duplex and dual-watch settings, which of your channels are shared channels, with their area and whether they are listen only, how many shared channels you have added, the radio channels and shared channels you listen to from ATAK, and the public identity key of the server you are signed in to, which the plugin uses to check that a radio channel's or shared channel's map marker belongs to that server. This goes only to an ATAK that MeshRelay trusts: one signed with the official ATAK release key, or one you allowed when MeshRelay asked "Allow this ATAK to control MeshRelay?". An ATAK you have not allowed learns only that your approval is waiting or that you refused, nothing else.

**Shared channels from ATAK.** Newer versions of MeshRelay Lite can also find and add shared channels and use shared-channel map markers in ATAK. When you search for shared channels there, MeshRelay sends your search words and the area you picked to the MeshRelay server you are signed in to, as Find Channels does, and passes the results back to ATAK: each channel's name, number, area, kind, whether you can talk on it and whether you have added it. When you use a shared channel's map marker, MeshRelay looks that channel up on the same server and passes back its name, area, location (if the server has one), whether you can talk on it and whether you have added it. Adding, removing, listening to or selecting a shared channel from ATAK works as it does on MeshRelay's own screen. MeshRelay answers these requests only for a trusted ATAK as described above, sends each answer only to the ATAK that asked, and does nothing with shared channels from ATAK unless ATAK asks. Listening to a radio channel or a shared channel from a map marker is temporary: it is not saved, and it ends when ATAK stops asking for it, when the server removes the channel, or when MeshRelay stops.

**Map tile providers.** When you open the map, tiles are downloaded from OpenStreetMap (street map) and the U.S. Geological Survey's The National Map (satellite and topo). These providers see your IP address and the map area you view.

**Google Play services.** Used for location (the fused location provider) and for Nearby Connections. Google's handling of that data is covered by Google's own terms.

## Running in the background

- MeshRelay stays signed in and keeps listening after you leave its screen or swipe it away, so calls and PTT keys keep working. Android shows this as a notification for as long as it runs. **Stop MeshRelay** in that notification, or in the app, shuts it down completely.
- With its screen closed, the microphone is used only while you hold a PTT key, while Full Duplex is on, during a voice call you made or answered, or while the open mic of your own emergency is on. That open mic keeps running with the screen closed, the app swiped away or the phone locked, until the emergency is cleared; the emergency notification shows whether the microphone is on. **Stop MeshRelay** closes it.
- **Start on boot** (Settings > Connection) is off by default. When you turn it on, MeshRelay signs in again after the phone restarts, without opening its screen, and plays incoming audio. The microphone stays off until you tap **Enable talking** in the notification or open the app. While the switch is off, nothing runs when the phone starts.

## Permissions and what they are used for

| Permission | Used for |
|---|---|
| Microphone | Transmitting voice when you press PTT, voice calls, and the optional open mic after an emergency, which keeps running in the background until the emergency is cleared. |
| Location (precise and approximate) | Your position for the map, dispatch, other phones, emergency alerts and an optional TAK server. The app does not ask for Android's "allow all the time" background location; it keeps using location with the screen off only while its foreground service runs, which Android shows as a notification. |
| Camera | Scanning QR codes (sign-in, server setup, TAK enrollment, key sharing). No photos or video are stored or sent. |
| Bluetooth and Nearby devices | Finding and connecting to nearby phones with Nearby Connections, and Bluetooth PTT accessories. |
| Notifications | Showing the connection status, incoming calls, group invites, messages, emergency alerts, and your own emergency with the state of its open mic. |
| Display over other apps | The optional floating PTT button. |
| Accessibility service (optional, off until you turn it on) | Receiving the hardware PTT key you assigned while the app is in the background or the screen is off, and checking which app is in front so the key can be left to the ATAK plugin when ATAK is open. It does not record, store or send what is on your screen. |
| Battery optimisation exemption | So the connection can stay up in the background. The app asks for it only when you turn on Start on boot; you can grant or remove it in Android's battery settings. |
| Run at startup | Only when Start on boot is on: signing in again after the phone restarts. |
| Full-screen notifications | Showing an incoming voice call over the lock screen, or as a banner while the phone is in use. |
| USB | Optional USB audio and USB PTT accessories. |

## What stays on the phone

- Settings, sign-in details, channel keys, contacts, text message history, the channel you last selected and the channel pictures downloaded from the server are stored in the app's private storage. Android backup is disabled for the app.
- Audio the phone itself received for a channel's History is kept in memory only, up to 20 transmissions per channel, and is gone when the app closes. History from the server is fetched from the server when you open it.
- Your answer to "Allow this ATAK to control MeshRelay?" is stored on the phone, for that ATAK build. Settings > ATAK control lists the ATAK builds you allowed or refused; Forget removes an answer, and MeshRelay asks again the next time that ATAK tries to connect.
- Always listen on radio-bridge, Zello and mutual-aid channels is remembered so it comes back after MeshRelay restarts. For each of those channels the phone stores its number, kind and name, together with the server address and port, username and agency it was set under. It is saved only after the server has confirmed the channel, is removed when you turn always listen off or when the server removes the channel or gives its number to another channel, and is kept for one sign-in at a time, for up to 64 channels. Always listen on a group someone invites you to lasts only for the session. Listening started from a map marker in ATAK is never saved.
- While your own emergency is active, the phone saves its channel, when it was raised, when the phone last knew it was still active and whether the open mic was wanted, so the emergency comes back if MeshRelay is restarted. It is removed when the emergency ends, and is discarded instead of restored when MeshRelay starts more than 35 minutes after the phone last knew the emergency was active. The random numbers that name your last few nearby emergency alerts are kept for a day (see Nearby emergency alerts).
- The diagnostic log is written to the phone and leaves it only if you share it yourself (Settings > View logs > Share).

## Contact

- For your account, recordings, transcripts, messages or positions held on a server: contact the operator of that server: your agency's administrator, or R3 Systems where it hosts the server for your agency.
- For the app itself: open an issue at <https://github.com/RyanR3/MeshRelay/issues>.
