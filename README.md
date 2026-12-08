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

### On an ESP32 (2 minutes)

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
- **[The road to the stack](road-to-the-stack.md)** -- how bitBang came to run on Amazon's KVS WebRTC SDK, and why it's open.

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

- **Encrypted end to end.** WebRTC requires it: DTLS for data, SRTP for media. When a relay is needed, it carries only ciphertext.
- **The device owns its identity.** It generates its own keypair, and its ID is the hash of the public key. The browser checks that the device holds that key before trusting it.
- **The link is the key.** The access code lives after the `#`, which browsers never send to a server, and the device checks it itself. Links can be narrowed to one thing, revoked, or set to expire, and a PIN adds a second factor.
- **Nothing listens.** The device connects out, so there's no open port to scan.
- **The server introduces, and that's all.** It can't read the traffic or insert itself into a connection. It does see IP addresses and when connections happen, and a browser loads bitBang's page from it -- that's where the trust it needs lives. You can [run your own](https://github.com/richlegrand/bitbang-server).

[Minimal-Trust Signaling](trustless-signaling.md) draws the exact lines. To report a problem, see [SECURITY.md](SECURITY.md).

## Who's behind this

BitBang is made by me. My company (Charmed Labs) makes the
[Pixy line of cameras](https://pixycam.com), which we have been shipping for
12 years. The next Pixy version is in the works and will use bitBang.
[Why I'm doing this](FAQ.md#why-are-you-doing-this).

## License

MIT, across all repositories. Third-party libraries retain their own licenses.
These include Amazon's KVS WebRTC SDK (Apache 2.0), and usrsctp and libsrtp
(both BSD 3-Clause), which bitbang-esp32 bundles.

## Contributing

Questions, ideas and show-and-tell go in
[Discussions](https://github.com/richlegrand/bitbang/discussions). Issues and PRs
are welcome.