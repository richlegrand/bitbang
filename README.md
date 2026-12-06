# bitBang

**bitBang turns any machine into a URL.**

Run bitBang, get a URL, and open it in any browser -- you're connected to the machine, peer-to-peer and end-to-end encrypted. There's no account, no port forwarding, and nothing to install on the connecting side.

This repository is the entry point to the bitBang project. The code lives in the repos below.

## Try it

### On a computer (30 seconds)

On the machine you want to reach (Linux or macOS; Windows has [its own binaries](https://github.com/richlegrand/bitbang-cli#install)):

```
curl -sSfL bitba.ng/install | sh
bitbang serve
```

`serve` prints a link. Open it in any browser for a terminal, a file browser, and a proxy to that machine's network. Full documentation, pairing, and the CLI client: [bitbang-cli](https://github.com/richlegrand/bitbang-cli).

### On an ESP32

Plug an ESP32-S3 or ESP32 board with PSRAM into your computer, open the [web installer](https://bitba.ng/setup/) in Chrome or Edge, and press **Connect**. It uploads the firmware and gives you a link you can open in any browser. No toolchain needed. To build it yourself instead, see the [bitbang-esp32 quick start](https://github.com/richlegrand/bitbang-esp32#quick-start).

## The repositories

**[bitbang-cli](https://github.com/richlegrand/bitbang-cli)** -- start here. Turns any machine into a URL: remote shell, file access, and web-app proxying, from a browser or another terminal. For you if you want remote access to a machine, now.

**[OctoPrint-BitBang](https://github.com/richlegrand/OctoPrint-BitBang)** -- turns your 3D printer into a URL: the full OctoPrint UI, including hardware-encoded H.264 video from the printer's camera. For you if you have a 3D printer.

**[bitbang-esp32](https://github.com/richlegrand/bitbang-esp32)** -- turns an ESP32 into a URL: its own pages, plus a console, settings and firmware updates, from any browser. For you if you build things with microcontrollers.

**[bitbang-python](https://github.com/richlegrand/bitbang-python)** -- turns any Python program into a URL (`pip install bitbang`): wraps any WSGI or ASGI app (Flask, FastAPI, Quart), with live video streaming. For you if you're building something in Python and want to share access without using a cloud service (ngrok, et al).

**[bitbang-server](https://github.com/richlegrand/bitbang-server)** -- the machinery behind the URLs: the signaling server and browser runtime. It powers `bitba.ng`, and you can self-host it -- the whole stack, under your control. For you if you trust no one, which around here is considered a feature.

## Read more

- **[FAQ](FAQ.md)** -- from "how much flash does it take?" to "do I have to trust bitba.ng?"
- **[Whitepaper](whitepaper.md)** -- the ideas: the problem, the design, and why a browser is all you need.
- **[Minimal-Trust Signaling](trustless-signaling.md)** -- the trust model: how browser and device authenticate each other without trusting the server that introduces them.
- **[Device Origins](device-origins.md)** -- the browser side: why each device's pages run in an origin of their own, inside nested frames, and what that keeps them from reaching.

## Why bitBang is needed

The Internet is often thought of as a fully connected network -- every machine accessible from every other machine. But there are rules governing accessibility...

### Rules of Internet Accessibility

1. Machines on the Internet are accessible by other machines on the Internet -- and by machines on your local network.
2. Machines on your local network are only accessible by other machines on your local network.

Because of rule 2, machines on your local network aren't reachable from outside -- nor are the resources they hold: files, cameras, sensors, compute, or the web app you're currently developing. Cloud services exist to fill this gap: Dropbox for files, AWS IoT for sensors, Tailscale for compute, ngrok for web apps. These services apply rule 1, but each comes with the friction of account creation, fees, and your data living on someone else's server.

bitBang takes a different path: devices connect directly to browsers, peer-to-peer, with the server reduced to a brief introduction it can neither read nor tamper with. For a feature-by-feature comparison with ngrok, Cloudflare Tunnel, and Tailscale, see the [bitbang-cli README](https://github.com/richlegrand/bitbang-cli#how-it-compares).

## How it works

Browsers normally connect to web servers over a TCP socket. bitBang replaces this with a WebRTC data channel.

![bitBang block diagram](https://raw.githubusercontent.com/richlegrand/bitbang/refs/heads/main/bitbang_diagram.png)

The signaling server (`bitba.ng`) brokers the WebRTC handshake, then has no further involvement and never sees application data.

### WebRTC?

WebRTC is the technology behind Zoom and Google Meet. It was designed for real-time media -- sub-second latency, high bandwidth -- and it's mature, well-tested, and built into every major browser. Alongside media it carries raw data over "data channels," which is what bitBang uses to proxy HTTP and WebSockets. WebRTC is also notoriously unpleasant to use directly: signaling, SDP, ICE, DTLS fingerprints, TURN. Burying that is most of what bitBang does. You get an address, not a protocol project.

### Signaling server

The signaling server ([source](https://github.com/richlegrand/bitbang-server)) serves the bitBang browser runtime, checks that each device holds the key its ID names, keeps a connection open to each online device, and passes the SDP and ICE messages between browsers and devices. It also hands out credentials for the TURN relay, used when a direct path isn't possible, and keeps the pairing codes. Its [README](https://github.com/richlegrand/bitbang-server) has the full list.

After the P2P connection is established, the signaling server is not involved. We provide one at `https://bitba.ng`; it mostly brokers connections, so its resource needs are small -- and you can run your own.

## Security

WebRTC mandates encryption:

- **Data channels**: DTLS 1.2+
- **Media streams**: SRTP
- **Signaling**: HTTPS and WSS

Each bitBang device generates an RSA keypair. The public key hash becomes its unique 128-bit ID, used in its bitBang URL. A 64-bit access code rides in the URL fragment (after `#`), which browsers never send to a server -- so the signaling server can route connections but cannot initiate them. How the two ends authenticate each other without trusting the server, and exactly where that guarantee's boundary lies, is covered in [Minimal-Trust Signaling](trustless-signaling.md).

## Origin

In 2010, I gave a [Google Tech Talk](https://www.youtube.com/watch?v=OaDNhpWDmyg) with Illah Nourbakhsh of Carnegie Mellon on TeRK (Telepresence Robot Kit), a Google- and Intel-funded project to make educational robotics accessible. Our conclusion had little to do with robots: the internet is broken for devices. NATs and firewalls make every device behind a home router invisible from the outside. Google had recently open-sourced libjingle -- the P2P engine behind Google Talk -- and we wanted to use it for zero-config device connectivity. But it was a C++ library tied to XMPP, and we felt strongly the technology should be browser-friendly. That was too big a problem for our resources.

In the years that followed, connected devices became "IoT" and converged on a single pattern: Platform-as-a-Service. Your device talks to a cloud, your browser talks to the same cloud, and they meet in the middle -- accounts, subscriptions, and your data on someone else's server. At the time it made sense: the microcontrollers of the day had a few kilobytes of RAM, not enough to check a password or hold an encrypted connection, so everything that mattered had to live in the cloud. Today a chip that costs about as much as a cheeseburger has two cores, megabytes of memory and hardware crypto, but the pattern stayed. Meanwhile WebRTC, libjingle's direct descendant, quietly shipped in every major browser. But it was built for video calls, and by the time it arrived, IoT had already settled into its cloud pattern -- peer-to-peer never entered the picture. bitBang is what happens when it does: devices talk directly to browsers, with no cloud in the data path and no account required. bitBang was built for [Goby](https://hackaday.com/2025/04/17/tiny-hackable-telepresence-robot-for-under-100-meet-goby/), a tiny telepresence robot that launched on Kickstarter in 2025 -- the spiritual descendant of TeRK, realized with the technology we had wished for fifteen years earlier. We promised to open-source the networking stack that made it possible. bitBang is that stack.

Getting there took a few detours. Goby ran on [libpeer](https://github.com/sepfy/libpeer), sepfy's small MIT-licensed WebRTC stack in C, the first proof that WebRTC could run on a microcontroller at all. Espressif took up libpeer too, improved it, and shipped the improvements only as precompiled libraries, licensed for Espressif chips alone. So I switched to libdatachannel (another well-known WebRTC implementation) and spent several months porting it to the ESP32 in my spare time, until I stumbled upon an open alternative hiding in plain sight: Amazon's KVS WebRTC SDK, a complete stack written from scratch in C for cameras, under Apache-2.0, started by Sean DuBois of Pion, with an ESP32 port sitting on a beta branch. Amazon built it to sell cloud video. bitBang uses it to skip the cloud entirely, and our changes stay public. The whole exciting story is [here](road-to-the-stack.md).

## License

MIT, across all repositories. Third-party code bundled in them keeps its own license.

## Contributing

Issues and PRs are welcome.