# Bikar Server

A Mac app that helps run the network behind [Bikar](https://www.bikar.app), the free and open-source indoor cycling
app. Riders' devices find each other and race directly, with no company servers in between. Bikar Server is a helper
that anyone can run on a spare Mac.

**[Download it](https://www.bikar.app/downloads)** · **[How the network works](https://www.bikar.app/network)** ·
**[Bikar itself](https://www.bikar.app)**

> **Looking for the code?** Bikar Server is part of the [main Bikar project](https://github.com/tomfry/bikar), in its
> [`Monitor`](https://github.com/tomfry/bikar/tree/main/Monitor) folder, and shares the app's networking and race rules.
> It's open source under the Apache 2.0 licence. Please open issues there too.

## What it does

- **Helps riders connect.** Some mobile and office networks stop riders linking directly, so the server passes their
  packets on. Each packet is signed, or carries a code only the two riders' devices can make, so a relay can't change
  what it carries. Packets aren't encrypted, so whoever runs a relay could read them. At the usual setting it carries
  16 riders at once.
- **Keeps the ledger.** It holds a copy of the network's records (ride counts, race results, best laps and map ratings,
  each signed by the rider who made it) and copies them to and from other servers. You can turn this off.
- **Shows who's riding.** Which maps have riders on them, live races and their standings, and how healthy the links are.
- **Adds computer racers, if you want them.** Set up a fleet of up to 300, and choose their strength, riding styles and
  maps. They're marked as bots in every result.

## Running it

It needs a Mac on macOS 15 Sequoia or later, with Apple silicon or Intel. Open the disk image and drag Bikar Server into
Applications. It's signed, and notarised by Apple.

To relay for riders anywhere, the internet has to be able to reach your Mac on **UDP port 46881**. The app can ask your
router to open it; if the router refuses, forward the port yourself. The app says "Relay reachable from the internet"
once it works. Without it, the server still watches the network and
runs your bots.

Close the window and it carries on in the menu bar. Settings can open it at login and keep the Mac awake while it relays.

**On Linux?** `bikar-relay` is the relay on its own, for a small server with a public address. It's on the same
[downloads page](https://www.bikar.app/downloads), with its install steps.

## What it doesn't do

- It has no accounts, and it never receives anyone's saved rides or heart rate. While it runs it sees what other riders'
  devices see: names, live position, speed and power, weight and age band where they're given, and internet addresses.
  With the ledger on, it also keeps the signed records above, which include the days of recent rides on each course.
- The network doesn't depend on it. Riders find each other through a public directory (BitTorrent's Mainline DHT) and
  their own Wi-Fi, whether or not any server is running.
- It never runs code that another device sends it.

What it sees and keeps is set out in the [privacy policy](https://www.bikar.app/privacy).

## Help

[Support](https://www.bikar.app/support) · support@bikar.app

Found a security problem? Please report it privately: Bikar's
[SECURITY.md](https://github.com/tomfry/bikar/blob/main/SECURITY.md) says how.
