# bitBang FAQ

**About**
- [Why are you doing this?](#why-are-you-doing-this)

**Trust and security**
- [If there's a central server, is it really peer to peer?](#if-theres-a-central-server-is-it-really-peer-to-peer)
- [Do I have to trust bitba.ng?](#do-i-have-to-trust-bitbang)
- [Can I run my own server?](#can-i-run-my-own-server)
- [Isn't this a hole in my firewall? Couldn't attackers use it?](#isnt-this-a-hole-in-my-firewall-couldnt-attackers-use-it)
- [What if someone gets my link?](#what-if-someone-gets-my-link)

**On the ESP32**
- [Which boards does it run on?](#which-boards-does-it-run-on)
- [How much flash, RAM and CPU does it take?](#how-much-flash-ram-and-cpu-does-it-take)
- [Why does it need so much flash?](#why-does-it-need-so-much-flash)
- [How do I add it to my project?](#how-do-i-add-it-to-my-project)
- [I already have a web UI on esp_http_server. Does it still work?](#i-already-have-a-web-ui-on-esp_http_server-does-it-still-work)
- [How many people can connect at once?](#how-many-people-can-connect-at-once)
- [Can I update the firmware remotely?](#can-i-update-the-firmware-remotely)
- [Arduino IDE support?](#is-there-arduino-ide-support)
- [Battery power and deep sleep?](#battery-power-and-deep-sleep)
- [Doesn't Tailscale run on an ESP32 too?](#doesnt-tailscale-run-on-an-esp32-too)

**How bitBang CLI compares**
- [Why not just use SSH?](#why-not-just-use-ssh)
- [ngrok, Cloudflare Tunnel, tmate, Gradio's share links?](#ngrok-cloudflare-tunnel-tmate-gradios-share-links)
- [Why not a DHT, like Iroh or eMule?](#why-not-a-dht-like-iroh-or-emule)
- [How is this different from iroh, dumbpipe or Magic Wormhole?](#how-is-this-different-from-iroh-dumbpipe-or-magic-wormhole)
- [Doesn't IPv6 fix this?](#doesnt-ipv6-fix-this)
- [How is this different from Tailscale?](#how-is-this-different-from-tailscale)
- [What about Tailcat?](#what-about-tailcat)

**Other**
- [Can I reach Jellyfin, Home Assistant, my NAS or RDP with bitBang CLI?](#can-i-reach-jellyfin-home-assistant-my-nas-or-rdp-with-bitbang-cli)
- [What if a direct connection isn't possible?](#what-if-a-direct-connection-isnt-possible)
- [Who pays for the relay?](#who-pays-for-the-relay)
- [Isn't `curl | sh` risky?](#isnt-curl--sh-risky)
- [What's the license?](#whats-the-license)
- [Was it written with AI?](#was-it-written-with-ai)

---

## About

### Why are you doing this?

Connecting directly to a device on your local network from any browser, anywhere, is
something I've wanted to do for [over fifteen years](whitepaper.md#origin).
Until fairly recently it was impossible or impractical: either browsers didn't
support it, or it was too heavy for the typical embedded system. Neither is true
anymore. I'm a robotics hobbyist and maker, and the problem comes up often --
how do you reach a device,
show off a dashboard, or stream a live camera feed? It currently requires you to
choose a cloud service, create an account, and set it up. It's a chunk of
extra effort, and you end up needing more than one service to stream live
video *and* reach and configure your device *and* share your media server with
your brother-in-law. My hope is that bitBang makes these things simpler.
And there's a larger idea -- what if all of your devices were on the
same (overlay) network, and could talk to each other?

There's a commercial reason too -- my company (Charmed Labs) makes the
[Pixy line of cameras](https://pixycam.com), which we have been shipping since 2014. The next Pixy version is in the works and will use bitBang. "Pixy3" might make it to market one of these days, but much of the software/firmware is available now in these repos.

---

## Trust and security

### If there's a central server, is it really peer to peer?

Your device or computer can't be reached from outside, since it sits behind a
router or firewall. The server is the rendezvous point where the two ends find
each other, and once the connection is established, it steps out of the data
path. [How Does bitBang Work?](whitepaper.md#how-does-bitbang-work) in the
whitepaper walks through it.

### Do I have to trust bitba.ng?

Less than you'd trust most services, but not zero. The access code lives in the
part of the link after `#`, which browsers never send to a server. The device
checks the browser's code itself, and the browser checks the device's key, so the
server can't quietly insert itself into the connection, nor can it access
your device.

The server sees both ends' IP addresses, which is why we call it minimal trust
rather than "trustless." And a browser loads bitBang's page and browser runtime
from bitba.ng, so a compromised server could serve a page that leaks the access
code. bitBang CLI doesn't load any code from the server, so it's more trustless
than bitBang in a browser. (More trustless is a good thing.)
[Minimal-Trust Signaling](trustless-signaling.md) goes into more detail.

### Can I run my own server?

Yes. It's open source and builds to a single binary of about 20 MB. Or
 you can use our server and bring your own TURN relay if you wish. The
[bitbang-server README](https://github.com/richlegrand/bitbang-server#run-a-local-instance)
shows how to run your own server.

### Isn't this a hole in my firewall? Couldn't attackers use it?

Malware that can run bitBang can run `ssh` or `nc` just as well. The question
for any remote-access tool is how the code got to run in the first place.

BitBang devices don't listen on any ports, so there are no ports to open on your
router and none for an attacker to scan. A bitBang device makes an outbound
connection, just as a browser does.

### What if someone gets my link?

A link works like a key, so treat it like one. You can:

- revoke it,
- give it an expiry date,
- narrow what it reaches (one folder, one port, one command),
- add a PIN as a second factor.

The cookbook's [Give someone access that expires](cookbook.md#give-someone-access-that-expires)
shows how it works in practice.

---

## On the ESP32

### Which boards does it run on?

The ESP32 and ESP32-S3, with PSRAM. The
[web installer](https://bitba.ng/setup/) lists the boards we've tested, but just
about any board with one of those chips and PSRAM should work. The
installer's ESP32-S3 images are for octal PSRAM (N8R8 modules and the like); a
board with quad PSRAM (N8R2) needs a build of your own for now. Boards without
PSRAM, and other chips (C3, C6, S2, P4), aren't supported yet. If you'd like
support for your board or processor,
[open an issue](https://github.com/richlegrand/bitbang-esp32/issues).

### How much flash, RAM and CPU does it take?

We measured it on an ESP32-S3 and compared to the same program compiled without bitBang:

- **Flash:** about 890 KB more.
- **Internal RAM:** about 80 KB less free, plus about 6 KB per connected viewer.
- **PSRAM:** about 0.4 MB, plus about 240 KB per viewer.
- **CPU:** about 1% of one core per idle viewer.

These are early numbers, and they'll surely shrink.
[bitbang_resources.md](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/bitbang_resources.md)
has the details and how they were measured.

### Why does it need so much flash?

WebRTC isn't one protocol, it's a stack of them (ICE, STUN, TURN, DTLS, SCTP,
SRTP, SDP), and a browser won't talk to the device until every one of them
works. The signaling connection needs TLS on top. The ESP32 is up to it, though,
with two cores, PSRAM and hardware crypto, and 4 MB of flash comes standard.
The resources doc has
[where the flash goes](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/bitbang_resources.md#flash)
and [how to get some back](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/bitbang_resources.md#getting-flash-back).

### How do I add it to my project?

It's an ESP-IDF component. Add it with
`idf.py add-dependency "richlegrand/bitbang"`, copy in its settings and
partition table, and call two functions: `bitbang_init` at startup and
`bitbang_start` once your web server is up.
[api.md](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/api.md#adding-bitbang-to-a-project)
walks through every step. You'll need ESP-IDF v5.5 or later.

### I already have a web UI on esp_http_server. Does it still work?

Yes. Register your handlers on the server as you always have, and hand the
server to `bitbang_start`. With a couple of calls to bitBang at startup, your
pages come over the link, from anywhere.
[Serving pages](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/api.md#serving-pages)
in the API guide has the details.

### How many people can connect at once?

Three by default, but you can raise the number if you like.
[Planning for your board](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/bitbang_resources.md#planning-for-your-board)
shows what each viewer costs.

### Can I update the firmware remotely?

Yes, from the browser, over the same link, with rollback if the new image doesn't
come back online. [Firmware updates](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/ota.md#enable-updates-in-your-app)
shows how to turn it on in your app.

### Is there Arduino IDE support?

Not yet, but it's planned.

### Battery power and deep sleep?

A sleeping board can't answer, so bitBang suits boards that stay on. Something that stays on (a Pi, say) can keep readings/data from your device, for example. The
whitepaper's [Where the Cloud Still Helps](whitepaper.md#where-the-cloud-still-helps)
says more.

### Doesn't Tailscale run on an ESP32 too?

It does, through [MicroLink](https://github.com/CamM2325/microlink), an
unofficial client that's in beta. If everyone who connects is already on your
tailnet, it's a good choice. The differences show up when you set the board up
and how you share it.

- **Setting it up.** A MicroLink board needs a Tailscale auth key compiled into
  its firmware, or a login link it prints for you to approve. A board that logged
  in that way can't renew its key when it expires (every 180 days, by default). A
  bitBang board makes its own identity the first time it boots, with no account.
- **Sharing it.** Everyone who connects to a MicroLink board needs the Tailscale
  app and permission to join your tailnet. BitBang provides a link that opens in any
  browser.
- **What comes with it.** BitBang's firmware brings the browser runtime, a
  [console](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/console.md), a [settings page](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/settings.md) and firmware updates.

BitBang requires more memory per connection than MicroLink -- each bitBang viewer gets its own
WebRTC session, which currently takes about 240 KB of PSRAM, while WireGuard is
designed to keep little state per peer. The extra RAM is what lets a plain
browser connect to your ESP32.

---

## How bitBang CLI compares

### Why not just use SSH?

The `bitbang` CLI is shaped like ssh -- `serve`, `connect` and `cp` map to
`sshd`, `ssh` and `scp`, and `connect -L` forwards a port with ssh's own
spelling. For a machine you can already SSH into comfortably, that doesn't buy
you much. Four places it does:

- **Reach.** SSH needs an inbound path, and on most networks opening one isn't
  your call -- CGNAT on cellular and Starlink, corporate, university. So you
  bolt on a second system to get one. `bitbang serve` needs no open port.
- **Setup.** SSH is off by default on Raspberry Pi OS and often key-only, so
  first you get your public key onto the machine. BitBang pairs with a 6-digit
  code you can read over the phone, and runs as an ordinary user, with no root,
  daemon or config file.
- **The connecting side.** SSH needs a client and a key or password there.
  BitBang needs a browser, so a phone, a borrowed laptop, or someone who has
  never opened a terminal.
- **Access that ends.** An SSH key works until somebody remembers to remove it.
  A bitBang link can expire, be revoked on its own, and reach only what you
  named -- one directory, one forwarded port, one command.

If you'd still rather use SSH, the cookbook shows how to
[SSH to a machine with no open port](cookbook.md#ssh-to-a-machine-with-no-open-port-openssh).

### ngrok, Cloudflare Tunnel, tmate, Gradio's share links?

All of them carry your traffic through their servers. Some decrypt it there
(ngrok and Cloudflare terminate TLS at their edge). BitBang's server only makes
the introduction. After that, the browser and the device talk directly,
encrypted end to end, and when a relay is unavoidable it carries only
ciphertext.

The other difference is what the browser gets. Those hand back a web server you
were already running. A bitBang link gives a terminal, a file browser, and the
web apps on that machine's network, without your running anything first. tmate
is the closest in spirit, for terminals.
[How it compares](https://github.com/richlegrand/bitbang-cli#how-it-compares)
in bitBang CLI's README has a feature-by-feature table.

### Why not a DHT, like Iroh or eMule?

A browser can't join a DHT, because it can't open raw UDP sockets. WebRTC still
needs somewhere to swap connection details (SDP and ICE candidates), so there
has to be a rendezvous point. Drop the browser and DHT discovery works fine,
which is roughly what Iroh does. BitBang keeps the browser and keeps the broker
small enough to run yourself. The whitepaper's [Why WebRTC?](whitepaper.md#why-webrtc)
explains the choice.

### How is this different from iroh, dumbpipe or Magic Wormhole?

Those are transports, and good ones. iroh's node IDs are public keys, the same
idea as bitBang's device IDs. What they give you is a pipe between two programs
you write. BitBang is a product on top of a transport: a terminal, a file
browser, a proxy to web apps on the far network, port forwarding, and links
that can expire. The far end needs no code at all.

Magic Wormhole is closer in spirit, but it's aimed at sending one file, with
short codes you read aloud. BitBang's 6-digit pairing code is the same idea.

### Doesn't IPv6 fix this?

It helps, but it doesn't open the firewall, and it doesn't decide who's allowed
in. Routers still block incoming connections by default, as they should. And on
IPv4, carrier-grade NAT puts many customers behind one address, so even port
forwarding is off the table. What IPv6 does change is that more connections go
direct instead of through a relay, and bitBang benefits from that.

### How is this different from Tailscale?

Tailscale is a network you join. BitBang is closer to a link you hand someone.
For your own machines, where you can install on every one, a mesh VPN is a good
solution, and bitBang isn't trying to replace it. The two stop overlapping when
someone else is involved:

- **The far end favors a person, not a device.** A friend who wants one file, a
  contractor who needs one port for an afternoon, a relative whose printer
  you're fixing, a camera you want to see. On a mesh they install a client, create an account and join
  something, to look at one thing. With bitBang they open a link.
- **Sharing means letting someone onto your network.** On a mesh, access starts
  from a device on your tailnet, and ACLs narrow it down. A bitBang link starts
  from nothing and reaches only what you named.
- **You can't install anything where you're sitting.** A locked-down work
  machine, a hotel business center, someone else's phone. BitBang needs a
  browser.
- **The access should end by itself.** Tailnet membership lasts until you
  revoke it. A link can expire on the date you set.
- **You'd rather not have an account at all.** A tailnet is tied to an identity
  provider. BitBang has no accounts.

The cookbook's [Share your media library with family](cookbook.md#share-your-media-library-with-family-jellyfin)
shows the difference in practice.

### What about Tailcat?

[Tailcat](https://tailscale.com/tailcat) is Tailscale's own take on the
no-account idea: netcat over WireGuard, between two machines. One end prints an
address that works as the password, and the other connects to it. A Tailscale
relay is the meeting point, and the connection goes direct when the networks
allow. That's the same shape as bitBang.

The difference is the other end. Tailcat runs between two terminals, so both
sides need the tailcat program. Its browser demo is relay-only for now, because
a browser can't connect directly without WebRTC. BitBang's other end is any
browser, connecting directly.

NetBird, ZeroTier and Headscale are closer to Tailscale itself: a network you
join, with a client on each end.

---

## Other

### Can I reach Jellyfin, Home Assistant, my NAS or RDP with bitBang CLI?

Yes. Most things that speak HTTP or TCP work. The [cookbook](cookbook.md) has
tested recipes for
[Jellyfin](cookbook.md#share-your-media-library-with-family-jellyfin),
[Home Assistant](cookbook.md#reach-your-home-automation-without-exposing-it-home-assistant),
[a NAS](cookbook.md#mount-your-home-nas-from-anywhere-smb) and
[RDP](cookbook.md#remote-desktop-into-a-windows-machine-rdp), and a list of
what's known not to work, such as Plex and phone apps that expect a plain server
address.

### What if a direct connection isn't possible?

Some networks won't allow a direct path, usually because of a strict firewall or
a symmetric NAT on one end (common on corporate and some mobile networks). It
depends on the networks, not on luck, so the same two places should connect the
same way each time. When there's no direct path, traffic goes through a TURN
relay, which bitba.ng provides. It's still encrypted end to end, so the relay
sees only ciphertext. It happens transparently except for a small message
while it's connecting saying so.

### Who pays for the relay?

bitba.ng provides one when necessary, and its sessions are time-limited to keep things
affordable for us. For sustained use, like video, you can bring your own TURN server.
Cloudflare has one that's free up to 1,000 GB a month. See
[Bring your own TURN](https://github.com/richlegrand/bitbang-cli#bring-your-own-turn)
in bitBang CLI's README, or [TURN](https://github.com/richlegrand/bitbang-python#turn)
in the Python package's. Bringing your own TURN server to the ESP32 is on the
to-do list.

### Isn't `curl | sh` risky?

It can be. Our install command never asks for `sudo`. The installer puts one
binary in `~/.local/bin` (change it with `--prefix`), checks its SHA-256 against
the release checksums, and installs no service or daemon. To uninstall, delete
the file. If you'd rather read it first, and that's a reasonable instinct:

```
curl -sSfL bitba.ng/install -o install.sh && less install.sh && sh install.sh
```

`bitba.ng/install` is a redirect to
[`install.sh`](https://github.com/richlegrand/bitbang-cli/blob/main/install.sh)
in the CLI's repository, so what you'd pipe is a file you can read. Or grab the
binary from [Releases](https://github.com/richlegrand/bitbang-cli/releases).

### What's the license?

MIT, across all of bitBang's repositories. Third-party code bundled in them keeps
its own license: on the ESP32, for example, the WebRTC stack underneath is
Amazon's KVS WebRTC SDK, which is Apache 2.0.

### Was it written with AI?

This project is a few years old, and all of the code in the first working
version was written by me. But over the last year, I've increasingly used
Claude Code. AI is good at the drudgery, and Claude specifically is quite
skilled at finding security holes. (I'm no slouch when it comes to security, but
it's significantly better than I am.) So yes, at this point much of the code has
been written by AI. All code (regardless) is reviewed by me.

---

Got a question that isn't here? Ask in
[Discussions](https://github.com/richlegrand/bitbang/discussions). Found a bug?
[Open an issue](https://github.com/richlegrand/bitbang/issues).
