# bitBang FAQ

**How it compares**
- [How is this different from Tailscale?](#how-is-this-different-from-tailscale)
- [ngrok, Cloudflare Tunnel, tmate, Gradio's share links?](#ngrok-cloudflare-tunnel-tmate-gradios-share-links)
- [Why not a DHT, like Iroh or eMule?](#why-not-a-dht-like-iroh-or-emule)
- [Doesn't IPv6 fix this?](#doesnt-ipv6-fix-this)

**Trust and security**
- [If there's a central server, is it really peer to peer?](#if-theres-a-central-server-is-it-really-peer-to-peer)
- [Do I have to trust bitba.ng?](#do-i-have-to-trust-bitbang)
- [Can I run my own server?](#can-i-run-my-own-server)
- [Isn't this a hole in my firewall? Couldn't attackers use it?](#isnt-this-a-hole-in-my-firewall-couldnt-attackers-use-it)
- [What if someone gets my link?](#what-if-someone-gets-my-link)

**Relays and cost**
- [What if a direct connection isn't possible?](#what-if-a-direct-connection-isnt-possible)
- [Who pays for the relay?](#who-pays-for-the-relay)

**Getting it**
- [Isn't `curl | sh` risky?](#isnt-curl--sh-risky)
- [Was it written with AI?](#was-it-written-with-ai)

**On the ESP32**
- [Which boards does it run on?](#which-boards-does-it-run-on)
- [How much flash, RAM and CPU does it take?](#how-much-flash-ram-and-cpu-does-it-take)
- [Why does it need so much flash?](#why-does-it-need-so-much-flash)
- [How do I add it to my project?](#how-do-i-add-it-to-my-project)
- [I already have a web UI on esp_http_server. Does it still work?](#i-already-have-a-web-ui-on-esp_http_server-does-it-still-work)
- [How many people can connect at once?](#how-many-people-can-connect-at-once)
- [Can I update the firmware remotely?](#can-i-update-the-firmware-remotely)
- [Arduino IDE support?](#arduino-ide-support)
- [Battery power and deep sleep?](#battery-power-and-deep-sleep)
- [What's the license?](#whats-the-license)

**Does XYZ work?**
- [Jellyfin, Home Assistant, my NAS, RDP...?](#jellyfin-home-assistant-my-nas-rdp)

---

## How it compares

### How is this different from Tailscale?

Tailscale is a network you join. bitBang is closer to a link you hand someone.
For your own machines, a mesh VPN is a fine answer. But to let a friend in, they
need the client and an account, and they're on your network. With bitBang they
open a link in a browser, it reaches only what you chose, and it can expire.

### ngrok, Cloudflare Tunnel, tmate, Gradio's share links?

All of them carry your traffic through their servers. Some decrypt it there
(ngrok and Cloudflare terminate TLS at their edge). bitBang's server only makes
the introduction. After that, the browser and the device talk directly,
encrypted end to end. tmate is the closest in spirit for terminals, and the same
bitBang link also gives you a file browser and a web-app proxy.

### Why not a DHT, like Iroh or eMule?

A browser can't join a DHT, because it can't open raw UDP sockets. WebRTC still
needs somewhere to swap connection details (SDP and ICE candidates), so there
has to be a rendezvous point. Drop the browser and DHT discovery works fine,
which is roughly what Iroh does. bitBang keeps the browser and keeps the broker
small enough to run yourself.

### Doesn't IPv6 fix this?

It helps, but it doesn't open the firewall, and it doesn't decide who's allowed
in. Routers still block incoming connections by default, as they should. And on
IPv4, carrier-grade NAT puts many customers behind one address, so even port
forwarding is off the table.

---

## Trust and security

### If there's a central server, is it really peer to peer?

Every peer-to-peer system needs a rendezvous point. bitBang's holds no accounts
and no registry -- it's a phonebook, not a keyring -- and once the connection is
up, it's out of the data path.

### Do I have to trust bitba.ng?

Less than you'd trust most services, but not zero. The access code lives in the
part of the link after `#`, which browsers never send to a server. The device
checks the browser's code itself, and the browser checks the device's key, so the
server can't quietly insert itself into the connection.

Two honest limits. The server sees both ends' IP addresses, which is why we call
it minimal trust rather than "trustless." And a browser loads bitBang's page from
bitba.ng, so a compromised server could serve a page that leaks the code. The CLI
has no such dependency. [Minimal-Trust Signaling](trustless-signaling.md) draws
the exact line.

### Can I run my own server?

Yes. It's open source and builds to a single binary of about 10 MB. Point your
devices at it, and they keep their IDs and access codes. Only the address in the
link changes.

### Isn't this a hole in my firewall? Couldn't attackers use it?

It opens no listening port, so there's nothing to scan. The device makes an
outbound connection, the same as ssh or a browser does. Reaching it takes the
link, which is a long random credential the device checks itself, not a password
to guess. A program that's already on your machine could phone home without
bitBang, so it doesn't hand an attacker anything new.

### What if someone gets my link?

A link works like a key, so treat it like one. You can:

- revoke it (`rm <label>` at the listener's console, which closes sessions
  already open),
- give it an expiry date,
- narrow what it reaches (one folder, one port, one command),
- add a PIN as a second factor (`-pin`).

---

## Relays and cost

### What if a direct connection isn't possible?

Some networks won't allow a direct path, usually because of a strict firewall or
a symmetric NAT on one end (common on corporate and some mobile networks). It
depends on the networks, not on luck, so the same two places usually connect the
same way each time. When there's no direct path, traffic goes through a TURN
relay. It's still encrypted end to end, so the relay only sees ciphertext.
Depending on where the relay is and how busy it is, it can add some latency or
limit bandwidth, which matters most for video.

### Who pays for the relay?

bitba.ng runs one, with limits to keep it affordable. For heavy use, like video,
bring your own TURN server with `-ice-servers`. See
[Bring your own TURN](https://github.com/richlegrand/bitbang-cli#bring-your-own-turn)
in the CLI's README, or [TURN](https://github.com/richlegrand/bitbang-python#turn)
in the Python package's.

---

## Getting it

### Isn't `curl | sh` risky?

It can be. Our install command never asks for `sudo`. The installer puts one
binary in `~/.local/bin` (change it with `--prefix`), checks its SHA-256 against
the release checksums, and installs no service or daemon. To uninstall, delete
the file. If you'd rather read it first, download the script, or grab the binary
from Releases.

### Was it written with AI?

Partly. I use Claude Code for much of the coding, and I review what it writes.

---

## On the ESP32

### Which boards does it run on?

The ESP32 and ESP32-S3, with PSRAM and at least 4 MB of flash. The
[web installer](https://bitba.ng/setup/) lists the boards we've tested, but just
about any board with one of those chips and PSRAM should work. Boards without
PSRAM, and other chips (C3, C6, S2, P4), aren't supported yet.

### How much flash, RAM and CPU does it take?

Measured on an ESP32-S3, against the same program without bitBang:

- **Flash:** about 950 KB more.
- **Internal RAM:** about 80 KB less free, plus about 6 KB per connected viewer.
- **PSRAM:** about 0.4 MB, plus about 0.47 MB per viewer.
- **CPU:** about 1% of one core per idle viewer.

These are early numbers, and they'll shrink.
[bitbang_resources.md](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/bitbang_resources.md)
has the details and how they were measured.

### Why does it need so much flash?

WebRTC isn't one protocol, it's a stack of them (ICE, STUN, TURN, DTLS, SCTP,
SRTP, SDP), and a browser won't talk to the device until every one of them
works. Add TLS for the signaling connection and that's most of it. The ESP32 is
up to it, with two cores, PSRAM and hardware crypto, and 4 MB of flash comes
standard.

### How do I add it to my project?

It's an ESP-IDF component. Add it with
`idf.py add-dependency "richlegrand/bitbang"`, copy in its settings and
partition table, and call two functions: `bitbang_init` at startup and
`bitbang_start` once your web server is up. The
[README](https://github.com/richlegrand/bitbang-esp32#add-bitbang-to-your-project)
walks through all six steps. You'll need ESP-IDF v5.5 or later.

### I already have a web UI on esp_http_server. Does it still work?

Yes. Register your handlers on the server as you always have, and hand the
server to `bitbang_start`. Your pages come over the link, from anywhere.

### How many people can connect at once?

Three by default. Each viewer costs about half a megabyte of PSRAM, so the limit
is a setting, not a wall.

### Can I update the firmware remotely?

Yes, from the browser, over the same link, with rollback if the new image doesn't
start. Turn on `CONFIG_BITBANG_OTA`; it's off by default.

### Arduino IDE support?

Not yet, but it's planned.

### Battery power and deep sleep?

A sleeping board can't answer, so bitBang suits boards that stay on. For a
battery sensor, something that stays on (a Pi, say) can keep its readings.

### What's the license?

MIT. The WebRTC stack underneath is Amazon's KVS WebRTC SDK, which is Apache 2.0.

---

## Does XYZ work?

### Jellyfin, Home Assistant, my NAS, RDP...?

Most things that speak HTTP or TCP do. The [cookbook](cookbook.md) has tested
recipes, and a list of what's known not to work. Plex, for one, and phone apps
that expect a plain server address.

---

Got a question that isn't here? [Open an issue](https://github.com/richlegrand/bitbang/issues).
