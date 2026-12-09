# bitBang: End-to-End Verified, Browser-Native Remote Access


## The Problem

A field biologist has soil moisture sensors at a remote research station, and the only way to read them is to drive three hours. A professor wants her students to watch live magnetometer readings during a lecture on solar maxima, but IT won't open a port for a Raspberry Pi. A maker's weather station dashboard works beautifully, as long as you're on his home network. A robotics team can watch their rover's camera from across the room, but not from across town.

None of these problems are exotic. Each device sits behind a router or firewall that, by design, lets nothing in. The usual fixes put something in the middle, most often a platform -- the device reports to someone's cloud, you log in to that cloud, and the two meet there. But choosing a platform means letting someone else decide where your data lives and who can read it, what it costs next year, and which features exist. Platforms get discontinued, too -- Revolv's smart home hub, Google Cloud IoT Core and IBM's Watson IoT are gone, and Azure IoT Central is on its way out. It's been called "the internet of lost things." You built the device, wrote the code, and own the data, but if you want to reach it from anywhere, you hand over control.

All any of them really needs is a link -- one that opens in any browser, that they can send to a colleague, a class or a friend, that still works next year, and that shows their data to those people and nobody else. It sounds simple. It turns out to be surprisingly hard.

So the biologist drives three hours each way. The students see static screenshots. The maker sends a screen recording. The rover's camera stays on the local network.


## The Rules of Internet Accessibility

The internet is often imagined as a flat, fully-connected network -- every machine reachable from every other machine. It isn't, of course.

**Rule 1:** Machines on the public internet are accessible from other machines on the public internet -- and from machines on your local network.

**Rule 2:** Machines on your local network are only accessible from other machines on your local network.

IPv6 was supposed to fix this by giving every machine a public address. Where it's deployed, routers still block incoming connections by default, as they should. And much of the internet still runs on IPv4, where many ISPs and mobile carriers put thousands of customers behind one shared address (carrier-grade NAT), so even port forwarding is off the table.

Because of rule 2, machines on your local network aren't reachable from outside -- nor are the resources they hold: files, cameras, sensors, compute, or the web app you're currently developing. It's also the reason the biologist can't check her sensors from home. Cloud services exist to fill this gap: Dropbox for files, AWS IoT for sensors, Tailscale for compute, and ngrok for web apps -- among others. These services apply rule 1, each at a price.


## The Toll Booths

Lots of remote access solutions exist, each with its own costs.

**Cloud platforms (AWS IoT, Azure IoT):** Powerful, and built for enterprise fleets. Every device needs credentials issued by the platform, every message passes through its broker, and the bill grows with every device and every message. Your product ends up built around their APIs, so leaving means rebuilding, and sometimes the platform leaves first.

**Tunneling services (ngrok, Cloudflare Tunnel):** Simpler, but account-gated. ngrok has bandwidth caps and connection limits on free tiers. Cloudflare Tunnel requires a Cloudflare account and DNS configuration. Both terminate TLS at their edge -- your traffic is encrypted in transit to them, but they decrypt it before forwarding to your service, so they're capable of seeing its content.

**Mesh VPNs (Tailscale, ZeroTier):** Excellent for connecting machines you control, but both ends need software to be installed. You can't share access with someone who hasn't installed the client.

**Remote desktop (TeamViewer, AnyDesk, RustDesk):** Built for screen sharing, not service access -- overkill for checking a sensor, and requires software to be installed on both ends. 

**P2P toolkits and overlay networks (libp2p, Iroh, Hyperswarm, Veilid):** These are foundational toolkits and network primitives. To use them you build a custom application, ship clients for every platform you want to support, and operate the discovery and relay infrastructure. 

Notice the common thread: every option requires installing software on the consuming side, creating an account, or both, but it doesn't have to be this way.


## Why the Cloud Is in the Middle

Platforms didn't win by accident. The microcontrollers in early connected products had a few kilobytes of RAM (an Arduino Uno has 2 KB), and a single TLS handshake needs tens of kilobytes on its own. A device like that can't check a password, keep a list of who's allowed in, serve a web page worth looking at, or talk to more than one person at a time. So everything that mattered moved to the cloud. The device's job shrank to one outbound connection to a broker, which also got it past the router, and the platform took the rest -- accounts, permissions, the dashboard, the data, the updates. Given the hardware, it was the only design that worked.

The hardware has moved on. A chip that costs about as much as a cheeseburger now has two cores, megabytes of memory and hardware crypto. The reason for putting the cloud in the middle is gone, but the design stayed, along with the accounts, the subscriptions, and the products that stop working when their company does.

BitBang starts from today's hardware and puts the decisions back on the device, where the end-to-end principle (Saltzer, Reed and Clark, 1984)[^2] said they belonged.

| | Platform | bitBang |
|---|---|---|
| Who's allowed in | Accounts and passwords, checked in the cloud | The link's access code, checked by the device |
| The device's identity | Issued by the platform | The device's own key; its ID is the key's hash |
| The interface | An app, or the platform's dashboard | Served by the device, in any browser |
| Your data | Up to the cloud and back down | Straight from the device to you, encrypted end to end |
| The server | Where everything lives | Introduces the browser and the device, then steps aside |
| If the company goes away | The product goes too | Run your own server; it's open source |


## Origin

In 2010, I gave a [Google Tech Talk](https://www.youtube.com/watch?v=OaDNhpWDmyg) with Illah Nourbakhsh of Carnegie Mellon on TeRK (Telepresence Robot Kit), a Google- and Intel-funded project to make educational robotics accessible. An important conclusion had little to do with robots: the internet is broken for devices. NATs and firewalls make every device behind a home router invisible from the outside. Google had recently open-sourced libjingle -- the P2P engine behind Google Talk -- and we wanted to use it for zero-config device connectivity. But it was a C++ library tied to XMPP, and we felt strongly the technology should be browser-friendly. Bridging such a gap was beyond our resources.

In the years that followed, connected devices became "IoT" and settled into the platform pattern. Meanwhile WebRTC, libjingle's direct descendant, quietly shipped in every major browser. But it was built for video calls, and by the time it arrived, IoT had already settled into its cloud pattern -- peer-to-peer never entered the picture. BitBang is what happens when it does: devices talk directly to browsers, with no cloud in the data path and no account required. BitBang was built for [Goby](https://hackaday.com/2025/04/17/tiny-hackable-telepresence-robot-for-under-100-meet-goby/), a tiny telepresence robot that launched on Kickstarter in 2025 -- the spiritual descendant of TeRK, realized with the technology we had wished for fifteen years earlier. We promised to open-source the networking stack that made it possible. BitBang is that stack.


## What Is bitBang?

BitBang is a system for end-to-end verified, browser-native remote access. *End-to-end verified* means the browser and device cryptographically prove their identity to each other, so the signaling path cannot silently insert itself into the connection. The precise boundary of this guarantee is described in detail here: [*Minimal-Trust Signaling: Authentication Without a Central Authority*](trustless-signaling.md).

One definition before going further: in this paper, a *device* is whatever runs bitBang -- the endpoint being reached. That might be a Raspberry Pi at a field station, a workstation, a rack-mounted server, a $4 microcontroller, or simply a program that imports the bitBang library. To bitBang they are all the same thing: an endpoint with a keypair and a URL.

BitBang ships as a [single-binary command-line tool](https://github.com/richlegrand/bitbang-cli), as a [Python package for custom programs](https://github.com/richlegrand/bitbang-python), and as an [ESP-IDF component for the ESP32](https://github.com/richlegrand/bitbang-esp32). All three, along with the signaling server, are fully open source. The signaling server only introduces the browser and the device and never carries their data, so if bitba.ng went away, you could run your own and nothing would be bricked.

A bitBang remote access and video streaming [plug-in](https://plugins.octoprint.org/plugins/bitbang/) for the 3D printer app *OctoPrint* is available too.


## How Does bitBang Work?

BitBang connects a device to a browser through a signaling server via WebRTC. The signaling server brokers the introduction, then steps aside. Data flows directly between peers -- or through an encrypted TURN relay when a direct connection isn't possible.

### Identity and Connection

Each device generates an RSA keypair. The hash of the public key becomes its unique identifier (UID). No account is required -- the device owns its identity.

```
bitbang serve proxy localhost:5000
```

Running this command connects the device to the signaling server and prints a URL: `https://bitba.ng/<UID>#<code>`. The UID (128 bits) identifies the device; the code in the URL fragment authorizes connections. When the device connects to the signaling server, it announces its UID and public key. The server verifies the hash matches, then the device waits for connections.

When a user opens the URL, the browser and device perform a WebRTC handshake -- exchanging ICE candidates and DTLS fingerprints through the signaling server. They establish an encrypted data channel, usually direct peer-to-peer (~75% of networks[^1]), or through a TURN relay. 

### The Data Channel

Once the WebRTC data channel is open, there's a bidirectional pipe between browser and device. Everything else is built on top of this pipe.

**HTTP proxying.** A service worker in the browser -- one per device, in that device's own origin (see *Rendering*) -- intercepts HTTP requests. Instead of going to the network, requests are serialized and sent through the data channel. The device receives them, proxies to the local service (e.g., `localhost:5000`), and sends the response back. The browser deserializes the response and returns it to the page. From the web app's perspective, it's talking to a normal server.

**WebSocket proxying.** The bitBang runtime injects a shim that replaces the WebSocket constructor. When the proxied app opens a WebSocket, the shim routes it through the data channel. The device handles the WebSocket on its end -- typically by bridging to a real WebSocket on the local service -- and messages flow in both directions over the data channel.

**Rendering.** The device's pages load in an iframe with an origin of its own, `https://<label>.bitba.ng`, one per device. That keeps devices apart in the browser: one device's pages can't read another's cookies or storage, or reach bitba.ng's page, and the access code never enters the device's origin. The origin also keeps a cookie jar for the proxied app, so sessions survive page loads. Design and threat model: [device-origins.md](device-origins.md).

All of this happens inside the bitBang *browser runtime* -- a JS layer that's transparent to the user. The result is a seamless browsing experience, delivered through a single encrypted pipe carrying the full web application -- HTML, JavaScript, CSS, API calls, cookies, and WebSockets.

### Media Streaming

WebRTC was designed for video calling, so audio and video media are first-class citizens. BitBang streams video and audio through WebRTC media channels -- separate from the data channel but within the same connection.

For example, video from a Pi camera or a webcam is encoded into H.264 and sent as a WebRTC media track, which all browsers can play natively. Direct peer-to-peer delivery typically yields sub-second latency. A microcontroller without a video encoder, like the ESP32, sends its camera as a stream of JPEG frames over the data channel instead. Newer chips are closing that gap: the ESP32-P4 has a hardware H.264 encoder, which lets a board send the same kind of video track a Pi does.


## Why WebRTC?

Recall the common thread among the Toll Booths: every one requires a client install. The reason is structural. Each built its data plane on a transport that cannot exist inside a browser -- WireGuard tunnels, custom UDP protocols, proprietary agents. A browser can't open a raw socket and can't join a VPN, so any system built on those transports must ship a client. There is exactly one peer-to-peer transport that every browser already contains: WebRTC. Build the data plane there, and the client problem disappears -- the "app" is a URL, on the billions of devices that already have a browser. And the choice isn't limiting: the same protocol runs outside the browser too -- the bitBang CLI can also speak it directly, machine to machine. Browser-friendly, not browser-limited. A mesh VPN ported to the browser must either relay every packet through its own servers, giving up peer-to-peer, or carry its traffic over WebRTC, at which point it looks a lot like bitBang.

Beyond browser reach, WebRTC brings the rest of what the architecture needs:

| Transport | Browser-native? | P2P possible? | Encrypted? |
|---|---|---|---|
| Raw TCP relay | No | No | Manual |
| WebSocket relay | Yes | No | TLS only |
| WebTransport relay | Yes | No | Mandatory |
| WebRTC | Yes | Yes (~75%) | Mandatory |

**NAT traversal:** ICE (Interactive Connectivity Establishment) tries multiple paths -- direct connection, STUN-assisted, and TURN relay as fallback. In ~75% of cases, peers connect directly, and the data takes the shortest path, with no detour through a data center.

**Encryption:** Required DTLS for data channels and SRTP for media. The DTLS fingerprint is the cryptographic binding between signaling and the data channel -- the anchor of bitBang's end-to-end verification.

**Data channels:** WebRTC supports raw bidirectional data in addition to audio and video. BitBang uses data channels to tunnel HTTP and WebSocket data between browsers and devices.

The ~75% P2P success rate covers most home and office networks. For the remaining ~25% (symmetric NAT, restrictive firewalls), a TURN relay provides a secure fallback. The relay only sees encrypted bytes, and the end-to-end verification still holds. BitBang automatically provides TURN or alternatively supports "bring your own TURN" (no corkage fee!).


## What People Use It For

The [cookbook](cookbook.md) has recipes for nearly thirty things people do with bitBang. Here are the ones that are hardest to do any other way.

**Share with someone, on your terms.** You'd like your brother-in-law to watch your media library, but you don't want him on your VPN, and he doesn't want to install anything. So you send him a link. It opens in his browser, reaches only the one service you pointed it at, and can expire on a date you choose. The same goes for a folder a friend needs for the weekend, a project you're building (live, not a screenshot), your terminal when a linker error has you stumped, or a shell for someone who doesn't have an account on your machine.

**Reach things at home without exposing them.**

- *Your NAS, from a coffee shop.* SMB was never meant to face the internet, so the usual answer is a VPN. With bitBang, a machine next to the NAS runs `bitbang serve forward nas.local:445`, and your laptop mounts the share through `bitbang connect <url> -L 4450:nas.local:445`.
- *Your cameras and home automation.* Frigate and Home Assistant live on your LAN. The usual answers are a reverse proxy with a domain and certificates, a subscription, or a VPN on every device you check from. `bitbang serve proxy homeassistant.local:8123` gives you a link that opens in any browser.
- *Your own LLM.* Open WebUI on the GPU box at home, from your phone, without putting a chat interface on the public internet.

**Get on a machine.** A shell on a machine behind NAT, from your phone's browser. Remote desktop into a Windows box without opening port 3389. A long agent session in tmux, checked from wherever you are.

**Build it in.** For custom programs, the Python package does the same job in code: a few lines turn a running program -- a WSGI or ASGI web app, a video source, a sensor loop -- into a bitBang device with a shareable URL.

**Dedicate low-cost hardware to it.** Some jobs deserve a board of their own -- a camera that streams to your phone with nobody's cloud in between, a relay you click from anywhere to start a pump in the basement, sensors at a field station, a panel of switches and gauges for a lab instrument, a robot you drive from a browser. The ESP32 component builds bitBang into the firmware of a board that costs a few dollars.


## Where the Cloud Still Helps

The cloud in the middle is always on, and it has a data center's bandwidth. BitBang trades both for a direct connection, so two jobs take more thought.

- **Devices that sleep.** A battery sensor that wakes once an hour can't answer when you call. A cloud holds its last reading and takes your command for when it wakes.
- **Big audiences.** Each viewer gets their own connection to the device, so the device's upload speed is a ceiling. A home connection can stream to a handful of viewers. A cloud can stream to thousands.

The answer to both is another device (also running bitBang) that stays on, like a Pi. It can keep a sleeping sensor's readings and pass a stream on to many viewers. That software is being built, along with a network layer that extends the same trust model to a virtual network of devices.


## Back to the Biologist

The field biologist installs bitBang on the Raspberry Pi at her research station. She downloads it and runs `bitbang serve proxy localhost:5000`, which proxies her sensor dashboard. She scans the QR code with her phone and bookmarks the URL. From her home, she sees live soil moisture data. She didn't need to sign up for an account or get IT involved. And she didn't need to drive the three hours back to her field station.

The professor runs `bitbang serve proxy localhost:8080` on the Pi connected to her magnetometer. She shares the URL with her class. Thirty students watch live readings during the lecture. The next week she shares it with a colleague at another university.

The maker's weather station runs on an ESP32. He adds the bitBang component to his firmware (only two function calls), and at boot the board prints a link he can share with his friends. They can watch live readings on their phones. Another link lets him change settings, or send new firmware from his laptop straight to the board, even from a hotel room in Las Vegas.

The robotics team's rover carries an ESP32 with a camera. They send the share link to their mentor, who watches the rover's camera live from across town and drives it from the same page, over a direct connection.

And if bitba.ng disappears next year, the biologist's sensors do not. The Pi keeps its key, its ID and its access code. She points it at a signaling server of her own, and only the address in her link changes.


## Going Deeper

This paper opened by claiming bitBang is *end-to-end verified*: the browser and device prove their identity to each other, with no account and no central authority. How that works, and why it holds no matter who runs the signaling server, is covered in detail here: [*Minimal-Trust Signaling: Authentication Without a Central Authority*](trustless-signaling.md).

The [FAQ](FAQ.md) and the [cookbook](cookbook.md) are available too.


## References

[^1]: GetStream, [*STUN and TURN in WebRTC*](https://getstream.io/resources/projects/webrtc/advanced/stun-turn/), citing Chrome UMA data: "direct connections succeed in roughly 75–80% of sessions; the remaining 20–25% require a relay."

[^2]: J. H. Saltzer, D. P. Reed and D. D. Clark, [*End-to-End Arguments in System Design*](https://web.mit.edu/saltzer/www/publications/endtoend/endtoend.pdf), ACM Transactions on Computer Systems 2(4), November 1984, pp. 277-288.