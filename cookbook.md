# BitBang Cookbook

Here are some things people actually do with `bitbang`, with a short recipe for each.

Every recipe has been tested unless marked **community**. If one doesn't work for you, please [open an issue](https://github.com/richlegrand/bitbang/issues) -- reproducing specific setups can be challenging, so you may be asked to run a test build.

---

## Why use bitBang

- **Share with people who aren't on your network.** Send a URL, and they open it in a browser. Nobody joins your network, creates an account or installs anything, and the link reaches only what you chose. 
- **Links can expire (if you want).** Make one that stops working Monday, without having to remember to revoke it.
- **No account, no signup.** Nothing to create, nothing to log in to, nothing that lapses when you stop paying.
- **It runs on a $5 microcontroller.** An ESP32 serves its own pages, console, settings and firmware updates, to any browser. See [bitbang-esp32](https://github.com/richlegrand/bitbang-esp32).
- **No lock-in.** Everything here works out of the box against `bitba.ng`, with no server to run. The signaling server is open source, so you can run your own if you like and point your devices at it.

If you already run a mesh VPN for your own machines, it covers much of the "reach my own stuff" part of this cookbook. BitBang provides a URL, which makes access simple -- that's largely where bitBang differs. 

---

## How a recipe works

Every recipe ends the same way: you get a URL, and whoever opens it in a browser, on a
computer or a phone, reaches what you shared. They get instant access (they install nothing and need no account).

Each recipe names, under its title, which of four ways into bitBang it uses:

- **bitBang CLI**, for a computer. Install it with `curl -sSfL bitba.ng/install | sh`
  on Linux or macOS ([Windows](https://github.com/richlegrand/bitbang-cli#install)).
  `bitbang serve`, followed by what to share, prints a URL and a QR code and keeps
  running: the URL works while that terminal is open, Ctrl-C stops it, and running it
  again later gives the same URL. That URL reaches everything you served, so keep it
  for yourself. For someone else, press Enter in the terminal running `serve` and type
  `add`: it makes them a URL of their own, limited to part of what you serve if you
  like, and set to stop working on a date.
- **Python** (`pip install bitbang`). Run one of its apps, such as `bitbang-webcam`, or
  wrap your own Flask or FastAPI app in one line. It prints a URL and a QR code; with a
  PIN, the URL alone isn't enough to get access.
- **ESP32.** To try it, the [web installer](https://bitba.ng/setup/) puts one of
  bitBang's examples (a camera, a GPIO scope) on a board: plug the board in, open the
  installer in Chrome or Edge, and it installs the example, gives the board your Wi-Fi,
  and shows its URL. For a program of your own,
  [Adding bitBang to a project](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/api.md#adding-bitbang-to-a-project)
  has the steps. Either way the board has two URLs: the owner URL, which can change
  anything on it, and a share URL to hand out, which uses the device but can't change it.
- **OctoPrint.** Install the BitBang plugin from OctoPrint's Plugin Manager. It asks for
  a PIN, and its URL is under the BitBang button in OctoPrint's menu bar.

Some recipes forward a port instead, for things a browser can't use (SMB, RDP, SSH, a
database). There, the connecting machine runs `bitbang connect <url>`, so it needs the
CLI installed too. In every recipe, `<url>` is the URL `serve` printed.

## Contents

**Share with someone else**
- [Share your media library with family (Jellyfin)](#share-your-media-library-with-family-jellyfin)
- [Share files without uploading them anywhere](#share-files-without-uploading-them-anywhere)
- [Show someone your project](#show-someone-your-project)
- [Show someone the error you are stuck on](#show-someone-the-error-you-are-stuck-on)
- [Give someone a shell without giving them an account](#give-someone-a-shell-without-giving-them-an-account)
- [Give several people shells, each as their own user](#give-several-people-shells-each-as-their-own-user)
- [Give someone access that expires](#give-someone-access-that-expires)
- [Check your agent session from your phone (Claude Code, tmux)](#check-your-agent-session-from-your-phone-claude-code-tmux)
- [Fix someone else's router](#fix-someone-elses-router)

**Reach a service at home**
- [Mount your home NAS from anywhere (SMB)](#mount-your-home-nas-from-anywhere-smb)
- [Watch your media library from anywhere (Jellyfin)](#watch-your-media-library-from-anywhere-jellyfin)
- [Watch your own library at someone else's house (Jellyfin on a TV)](#watch-your-own-library-at-someone-elses-house-jellyfin-on-a-tv)
- [Use your own LLM from anywhere (Ollama, Open WebUI)](#use-your-own-llm-from-anywhere-ollama-open-webui)
- [Check your security cameras (Frigate)](#check-your-security-cameras-frigate)
- [Reach your home automation without exposing it (Home Assistant)](#reach-your-home-automation-without-exposing-it-home-assistant)
- [Check on a 3D print from work (OctoPrint)](#check-on-a-3d-print-from-work-octoprint)
- [Print to your home printer (IPP, CUPS)](#print-to-your-home-printer-ipp-cups)

**Get on a machine**
- [Get a shell on a machine behind NAT](#get-a-shell-on-a-machine-behind-nat)
- [Get a shell from your phone](#get-a-shell-from-your-phone)
- [Remote desktop into a Windows machine (RDP)](#remote-desktop-into-a-windows-machine-rdp)
- [Reach a Linux or Mac desktop (VNC)](#reach-a-linux-or-mac-desktop-vnc)
- [SSH to a machine with no open port (OpenSSH)](#ssh-to-a-machine-with-no-open-port-openssh)
- [Get files onto your Raspberry Pi](#get-files-onto-your-raspberry-pi)

**Development and devices**
- [Reach a database from your dev machine (Postgres, MySQL)](#reach-a-database-from-your-dev-machine-postgres-mysql)
- [Sync devices that cannot find each other (Syncthing)](#sync-devices-that-cannot-find-each-other-syncthing)
- [Watch a robot from a browser (ROS, Foxglove)](#watch-a-robot-from-a-browser-ros-foxglove)

**On an ESP32**
- [Watch and listen from anywhere on a tiny camera board](#watch-and-listen-from-anywhere-on-a-tiny-camera-board)
- [Drive a board's pins from your phone](#drive-a-boards-pins-from-your-phone)
- [Give your ESP32 project a page you can reach from anywhere](#give-your-esp32-project-a-page-you-can-reach-from-anywhere)
- [Show off your device without getting together](#show-off-your-device-without-getting-together)
- [Debug a device you can't plug into](#debug-a-device-you-cant-plug-into)
- [Update a device in the field from your browser](#update-a-device-in-the-field-from-your-browser)

**From Python**
- [Set up an impromptu security cam](#set-up-an-impromptu-security-cam)
- [Show off your Flask or FastAPI app before you deploy it](#show-off-your-flask-or-fastapi-app-before-you-deploy-it)
- [Share a live dashboard from a Raspberry Pi](#share-a-live-dashboard-from-a-raspberry-pi)

**Techniques**
- [What a forwarding listener exposes](#what-a-forwarding-listener-exposes)
- [Let other machines on your LAN use a forward](#let-other-machines-on-your-lan-use-a-forward)
- [Known not to work](#known-not-to-work)
- [Contributing a recipe](#contributing-a-recipe)

---

# Share with someone else

## Share your media library with family (Jellyfin)

*bitBang CLI*

Your brother-in-law wants to watch your movies. You don't want him on your VPN, and he doesn't want to install anything.

On the machine running Jellyfin, or any machine on its LAN:

```
bitbang serve proxy jellyfin.local:8096
```

It prints your URL and a QR code. Open it yourself first: you get your Jellyfin's sign-in page, from anywhere.

Don't send him that one; it's yours. Make him a URL of his own: in the terminal running `serve`, press Enter and type `add`. Keep the grant it offers (the proxy), give it an end date such as `2027-01-01`, and label it `brother-in-law`. It prints his URL. Send it however you like. He opens it in his browser and gets your Jellyfin's sign-in page, and nothing else on your network. On New Year's Day it stops working, whether you remember or not, and `rm brother-in-law` at the same console ends it sooner.

Make him a Jellyfin user of his own, too, so he isn't signed in as you.

His TV's Jellyfin app can't open a bitBang URL; [Jellyfin on a TV](#watch-your-own-library-at-someone-elses-house-jellyfin-on-a-tv) has the workaround, and the note on home upload speed applies here as well. More on links in [access that expires](#give-someone-access-that-expires).

---

## Share files without uploading them anywhere

*bitBang CLI*

Files transfer directly from your machine to the recipient. Nothing touches a third-party service.

```
bitbang serve files ~/share                  # read-only
bitbang serve files ~/share -files-upload    # allow uploads back
```

Send the URL. They open it in a browser and see the folder: they can browse, preview
and download, and upload too if you allowed it. Or, with the CLI, copy files directly:

```
bitbang cp <url>:/app.log ./app.log
bitbang cp ./firmware.bin <url>:/firmware.bin
```

Remote paths are relative to the shared directory, so `<url>:/app.log` is `~/share/app.log`, and copying in needs `-files-upload` on the listener. `-` works for stdin and stdout, so `bitbang cp <url>:/f -` streams to a pipe.

---

## Show someone your project

*bitBang CLI*

You built something with a web interface and you want to show it to people who are not in your house.

```
bitbang serve proxy localhost:8080
```

Post the URL. They open it and see the live thing, not a screenshot.

Two cautions. The URL is a bearer credential, so anyone who has it gets whatever you are serving -- post a URL to something read-only, not a shell. And it works only while your machine is running and the process is up.

---

## Show someone the error you are stuck on

*bitBang CLI*

A build fails, or something crashes, and you want another pair of eyes. The usual move is
to paste the error into Slack or an issue -- which sends the twelve lines you thought
mattered and throws away everything around them: the command you actually ran, the two
hundred lines before it, the environment, and any ability to try one more thing without
another round trip.

From inside tmux:

```
bitbang share -ttl 2h
```

You get two URLs: one that can type, one that can only watch. Send the watch-only one and
they see your terminal, live, including **a screenful of what came before they connected** --
so the error that just happened is right there, without you reproducing it for them.

They install nothing. No ssh, no account, no screen-sharing app, no joining your network.
It opens in a browser, which means the person helping can be on a phone on a train.

If they need to try something rather than just read, send the control URL instead. One
controller at a time and the newest wins, so you can take the keyboard back by opening
your own control URL again.

The `-ttl` matters more here than elsewhere. Debugging help is a favor with a natural end,
and a share that dies by itself two hours later is one less thing to remember. `bitbang
share stop` ends it immediately.

**One caution, and it is the whole caution.** They see the session, not a curated slice of
it: everything in the scrollback, everything you type next, anything a command prints. If
that session has been used for anything with credentials in it -- an exported token, a
`.env` you `cat`-ed an hour ago, a database URL -- start a fresh one to share instead:

```
tmux new -s help
bitbang share -ttl 2h
```

---

## Give someone a shell without giving them an account

*bitBang CLI*

Someone needs to get onto a machine you run -- a contractor, a friend debugging your
server, a colleague who needs to look at one thing. The usual answer is a Unix account, a
key you have to collect from them, and a port open or a VPN they have to join.

```
bitbang serve shell
```

Send the URL. They open it and get a terminal in the page: no SSH client, no key exchange,
no account of their own, and nothing to install. It works from a phone.

**They get your shell, not their own.** The process runs as the user running the listener,
with that user's files and permissions. Two things worth doing about that:

```
bitbang serve shell -pin 4821
bitbang serve shell /usr/local/bin/deploy-status
```

A command after `shell` is the command that runs, so
`connect <url> -- cat /etc/passwd` is refused rather than quietly running
something else. There is no flag for this and no mode where the connector
gets to substitute its own -- naming one is the whole gesture. It is a pin
and not a jail, though: if the command you pin can spawn a shell, pinning it
buys nothing.

**Make them log in.** Pinning the command to a login program turns the URL into the
first factor and a password into the second, so the URL alone reaches nothing:

```
bitbang serve shell "su - alice"          # prompts for alice's password
sudo bitbang serve shell /bin/login       # prompts for a username, then a password
```

`su -` is the one most people can run: the listener stays as your own user, and whoever
opens the URL needs that account's password before they get a shell. Note the quotes --
`su - alice` is three words, and a command of more than one word is quoted.

`/bin/login` is the real thing: a getty-style prompt, the connector picks the user, and
PAM does the rest. It refuses to start without effective root, though -- as yourself you
get `login: Cannot possibly work without effective root` over the wire instead of a
prompt -- so the listener has to run under `sudo`.

If you want the connector to choose the user but cannot run the listener as root, three
lines get you there, because `su` asks for the password of whoever it is switching *to*:

```sh
#!/bin/sh
printf 'login: '
read user || exit 1
[ -n "$user" ] || exit 1
exec su -l -- "$user"        # `--`, or a username starting with - is read as an option
```

```
bitbang serve shell /usr/local/bin/bblogin
```

That is a second factor, not a privilege boundary. `/bin/login` starts a real session --
utmp, `/etc/nologin`, `pam_access`, no relationship to the listener's user -- while `su`
begins from the account the listener is already running as. Some systems also gate `su`
behind a wheel group with `pam_wheel`, in which case knowing the password is not enough.

The pin is what makes any of these a factor rather than a suggestion, since a connector
asking for `/bin/bash` is refused instead of being handed one. Worth keeping in mind with
the `sudo` form, where the pin is the only thing between a URL and root.

For access that should stop on its own, mint a link granting `shell` with an `expires`
rather than sending the device URL. See [access that expires](#give-someone-access-that-expires).

If you would rather not hand over your own account at all, run the listener as a user
created for the purpose. BitBang has no privilege model of its own -- the shell is exactly
the user it was started as.

---

## Give several people shells, each as their own user

*bitBang CLI*

A box with accounts on it -- a NAS, a lab machine, a family server -- and several people
who should each land in their own account rather than sharing yours.

One listener, and one link per person pinned to `su`:

```
bitbang serve shell
```

```json
[
  {"label": "alice", "grant": "shell \"su - alice\""},
  {"label": "ben",   "grant": "shell \"su -l ben\""}
]
```

Add them with `bitbang link edit`, then press Enter at the listener's console and type
`reload`. It mints a URL for each:

```
  0) owner  shell
     https://bitba.ng/XhJ6Fp...#L2SFNNVT7FU
  1) alice  shell "su - alice"
     https://bitba.ng/XhJ6Fp...#BCs7EuqKXGE
  2) ben    shell "su -l ben"
     https://bitba.ng/XhJ6Fp...#-Vd5VlJaIjw
```

Send each person their own URL, and keep `owner` -- it grants everything the listener
offers.

`su` asks for the password of the account it is switching *to*, so the URL is the first
factor and that account's password is the second, and neither is enough alone. The
listener stays as your own user throughout: no `sudo`, nothing running as root.

**A link cannot change the command it was minted with**, which is what keeps the accounts
apart. Alice's URL cannot become Ben's:

```
$ bitbang connect <alice-url> -- /bin/echo hello
connect: server: this listener runs a fixed command and does not accept one
(it runs: su - alice)
```

Each link revokes and expires on its own: `rm ben` at the listener's console ends Ben's
access, including a session he has open at the time, and leaves everyone else alone. Add `expires` to any entry for access that stops by itself -- see
[access that expires](#give-someone-access-that-expires).

Worth knowing:

- **Unix only.** Windows has no `su`, and `runas` reads its password from the console
  rather than from the connection, so this shape does not carry over.
- **`su` may be gated.** Some systems put it behind a wheel group with `pam_wheel`, where
  knowing the password is not enough.
- **A second factor, not a privilege boundary.** `su` begins from the account the listener
  runs as, and the pin is what makes it a factor at all -- see
  [give someone a shell](#give-someone-a-shell-without-giving-them-an-account) for how
  that differs from `/bin/login`, and for the single-account version of this.

---

## Give someone access that expires

*bitBang CLI*

A contractor needs one thing for one day. A friend wants to grab files this weekend.

Expiry is a property of a link, not of the listener, so a listener can hand out several
URLs that grant different things and lapse at different times.

Start the listener:

```
bitbang serve files ~/share
```

Then add a link and reload. `bitbang link edit` opens the table in `$EDITOR`:

```json
[
  {"label": "friend", "grant": "files", "expires": "2027-08-21T00:00:00Z"}
]
```

Press Enter at the listener's console and type `reload`. It mints a code for the new entry
and prints the table:

```
  0) owner   files
     https://bitba.ng/pLC8mt...#XTzRmmZiBgw
  1) friend  files  expires in 2d
     https://bitba.ng/pLC8mt...#uJCeY2hcnIc
```

Send the `friend` URL, not the `owner` one. `owner` is the identity's own code and grants
everything the listener offers; the link you minted grants only what its `grant` says,
and stops working at `expires` -- including for whoever is connected at the time, whose
session is closed and told why.

A `grant` is written in the words `serve` takes, and can only narrow what the listener
already serves -- so `"grant": "files ~/share/photos"` hands over one subdirectory of a
larger share, and `"grant": "forward 127.0.0.1:5432"` picks one of several forward
targets. Omit it and the link grants everything the listener offers.

Revoking works the same way: `rm friend` at the listener's console. (From another terminal,
`bitbang link rm friend`, then `reload` at the console.)

Expiry retires the code rather than pausing it. Extending a lapsed entry mints a fresh
one, so the URL you already sent stays dead and renewing means sending a new link -- which
is what "expires" ought to mean.

This is the thing the alternatives cannot do without adding someone to your network. A mesh VPN share means they install a client and create an account, and the share persists until you manually revoke it.

---

## Check your agent session from your phone (Claude Code, tmux)

*bitBang CLI*

Start a long agent task, walk away, watch it finish from wherever you are.

If you are already inside tmux, suspend with Ctrl-Z, then:

```
bitbang serve shell "tmux attach"
```

`fg` to resume. The remote browser attaches as a second tmux client on the same session, so you see the same terminal.

For a session you want other people watching rather than just yourself, `bitbang share` is
the purpose-built version: run it from inside tmux and it publishes that session with two
URLs, one that can type and one that can only watch, plus `-max-viewers`, `-read-only`,
and a `-ttl` for the share's lifetime. `bitbang share status|stop|rotate` manages it, and
it returns your prompt immediately -- the worker runs on in a detached tmux session, so
the share outlives the terminal you started it from.

One controller at a time, and the newest wins: opening the control URL again takes the
keyboard, and whoever had it is told so and disconnected. That is what makes the control
URL usable from a second machine without first closing the tab on the first one.

If you are not in tmux there is no way to capture a session already in progress -- the running program owns the PTY. Start agent sessions inside `tmux new -A` if you want the option later.

Works for any long-running terminal program, not just agents.

---

## Fix someone else's router

*bitBang CLI*

Their router's admin page is on their LAN and nowhere else. You are not on their LAN.

Have them run, on any machine in their house:

```
bitbang serve proxy 192.168.1.1
```

They send you the URL. You open it and you are on their router's admin page.

The hard part of remote family tech support is usually the connection, not the fix. When they close the terminal, the access is gone.

---

# Reach a service at home

## Mount your home NAS from anywhere (SMB)

*bitBang CLI*

Your NAS speaks SMB on the LAN and nothing else. You want it from a coffee shop.

On any Linux machine on the same LAN as the NAS:

```
bitbang serve forward nas.local:445
```

On the machine you're connecting from:

```
bitbang connect <url> -L 4450:nas.local:445
sudo mount -t cifs //127.0.0.1/share /mnt/nas -o port=4450,username=you
```

Windows can't set a client SMB port before 24H2. On 24H2 or later:

```
New-SmbMapping -LocalPath Z: -RemotePath \\127.0.0.1\share -TcpPort 4450
```

On older Windows, run the forward on a Linux box with `-g` and connect to that machine's standard 445 -- see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward). The port restriction never applies, because you're connecting to a different host.

---

## Watch your media library from anywhere (Jellyfin)

*bitBang CLI*

Jellyfin has no built-in remote access. The usual answers are a reverse proxy with a domain and certificates, a tunnel service with an account, or a VPN client on every device you watch from.

On the machine running Jellyfin, or any machine on its LAN:

```
bitbang serve proxy jellyfin.local:8096
```

Open the printed URL in any browser. Logins, cookies, and streaming all work.

For 4K direct-play, check you're getting a direct connection rather than a relay -- relayed video is slow. Bring your own TURN server if you're consistently relayed.

---

## Watch your own library at someone else's house (Jellyfin on a TV)

*bitBang CLI*

You are at a friend's place and you want your own movies, or your DVR, on their TV. There
is nothing to sign into and nothing of yours on their network.

Before you leave, on the machine running Jellyfin or any machine on its LAN:

```
bitbang serve proxy jellyfin.local:8096
```

**On their browser or laptop**, open the URL. That is the whole setup -- Jellyfin's web
player works in the page, and they install nothing.

**On their TV**, it takes one more step. A Roku, Android TV or Fire TV Jellyfin app wants a
server address like `http://192.168.1.50:8096`; it cannot open a bitBang URL. So run the
forward on a laptop you brought, bound to their LAN, and point the TV app at the laptop:

```
bitbang serve forward jellyfin.local:8096          # at home, before you leave
bitbang connect <url> -L 8096:jellyfin.local:8096 -g   # on the laptop, at their house
```

The TV app's server address is then `http://<laptop-lan-ip>:8096`. This is the general
trick for devices that can never run a tunnel client -- see
[letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

Mint a link with an `expires` rather than sending the device URL, and it stops working
when you go home whether you remember to revoke it or not.

**What actually limits this is your home upload**, not the tunnel. Direct-playing a large
remux wants more than most residential uplinks have; let Jellyfin transcode to something
your connection can carry, and it behaves like any other remote stream.

**Check you are not relayed.** Video through a relay is slow and goes through someone
else's infrastructure. `bitbang connect` says so when a session ends up relayed without
being asked, and `-norelay` settles the question by refusing to connect at all rather than
relaying. If you are consistently relayed, bring your own TURN server.

One caution on `-g`: it exposes the forwarded port to everyone on *their* LAN, which is not
your network to make that decision about. Fine at a friend's house; think twice in an
office or a rental.

---

## Use your own LLM from anywhere (Ollama, Open WebUI)

*bitBang CLI*

You run Ollama and Open WebUI on a machine with a GPU. You want it from your laptop and your phone without putting a chat interface on the public internet.

```
bitbang serve proxy localhost:8080
```

Open the URL and you have your own models from any browser.

Long generations stream continuously, so this is a case where a relayed connection is noticeably worse than a direct one. Same caution as video.

---

## Check your security cameras (Frigate)

*bitBang CLI*

Frigate's web UI is on your LAN. The alternatives are exposing it, running a reverse proxy, or a VPN on every device you check from.

```
bitbang serve proxy frigate.local:5000
```

Live views and recorded clips work in the browser.

Camera streams are the most bandwidth-heavy thing in this cookbook. Verify you're direct rather than relayed before leaving this running.

**community**

---

## Reach your home automation without exposing it (Home Assistant)

*bitBang CLI*

Home Assistant's remote options are Nabu Casa's subscription, a reverse proxy you maintain, or a VPN. All three work; all three are more setup than this.

```
bitbang serve proxy homeassistant.local:8123
```

The companion mobile apps expect a URL they can reach, so this works best for browser access. If you want the app working too, you still want one of the conventional approaches.

---

## Check on a 3D print from work (OctoPrint)

*OctoPrint*

Use the [OctoPrint plugin](https://github.com/richlegrand/OctoPrint-BitBang) rather than
a proxy. In OctoPrint, open Settings, then Plugin Manager, search for BitBang, and
install it. A setup wizard asks for a PIN, since the URL controls your printer. Then
the BitBang button in OctoPrint's menu bar shows the URL.

Open it from work and you get your OctoPrint as if you were home: the job, the
temperatures, and the printer camera's live video, hardware-encoded on a Pi 4. The
plugin's README lists what the camera needs.

---

## Print to your home printer (IPP, CUPS)

*bitBang CLI*

Your printer speaks IPP on port 631. Forward it and it appears as a local printer.

```
bitbang serve forward printer.local:631
bitbang connect <url> -L 6310:printer.local:631
```

Then add a printer at `ipp://127.0.0.1:6310/ipp/print` in CUPS or your OS printer settings.

Expect friction. Driverless printing works best; anything needing a vendor driver or relying on mDNS discovery is harder, and discovery will not traverse the link. Worth it mainly when you genuinely need paper to appear at home while you are elsewhere.

To let other machines on your LAN use the forward, see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

**community**

---

# Get on a machine

## Get a shell on a machine behind NAT

*bitBang CLI*

No SSH server, no open port, no router configuration.

```
bitbang serve shell
```

From a browser, open the printed URL and you get a terminal in the page. From another machine:

```
bitbang connect <url>                              # interactive
bitbang connect <url> -- tail -f /var/log/syslog   # one-shot
```

`bitbang` runs as an ordinary user. No root, no daemon, no config file.

---

## Get a shell from your phone

*bitBang CLI*

Type a URL that long on your phone and your thumbs might press charges. Use the pairing code.

```
bitbang serve shell
```

It prints a URL and a 6-digit pairing code, good for 5 minutes. On the phone, open `bitba.ng` and enter the code. Your phone shows a second 6-digit number -- read it back and type it on the machine to approve.

The read-back number is a short authentication string computed independently on both ends. A machine-in-the-middle cannot make the two numbers match.

---

## Remote desktop into a Windows machine (RDP)

*bitBang CLI*

RDP is already running on the Windows box. It just isn't reachable.

On a machine on the same LAN:

```
bitbang serve forward windows-pc:3389
```

From a Linux or Mac client:

```
bitbang connect <url> -L 3389:windows-pc:3389
```

Point your RDP client at `127.0.0.1:3389`.

**If the connecting machine is Windows,** it already has 3389 bound by its own RDP service. Use a different local port:

```
bitbang connect <url> -L 13389:windows-pc:3389
```

and connect to `127.0.0.1:13389`. Or run the forward on a Linux box with `-g` and point Windows at that machine's 3389.

To let other machines on your LAN use the forward, see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

---

## Reach a Linux or Mac desktop (VNC)

*bitBang CLI*

Same shape as RDP. Any VNC server -- TightVNC, TigerVNC, x11vnc, RealVNC -- listens on 5900 with no way to be reached from outside.

```
bitbang serve forward desktop.local:5900
bitbang connect <url> -L 5900:desktop.local:5900
```

Point your VNC client at `127.0.0.1:5900`.

**Note on VNC security.** RFB's built-in authentication is weak and its base form is unencrypted. The bitBang connection encrypts the transport end to end, but anyone holding the URL reaches the VNC server. The URL is now your real access control -- consider a [temporary link](#give-someone-access-that-expires).

To let other machines on your LAN use the forward, see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

---

## SSH to a machine with no open port (OpenSSH)

*bitBang CLI*

Yes, this is SSH over bitBang, and it isn't circular. SSH needs an inbound path; bitBang provides one without a port forward, a static IP, or a VPN.

```
bitbang serve forward localhost:22
bitbang connect <url> -L 2222:localhost:22
ssh -p 2222 user@127.0.0.1
```

Useful when SSH is already configured and you simply cannot reach the machine -- a box behind CGNAT, or on a network where opening a port is not your call.

To let other machines on your LAN use the forward, see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

---

## Get files onto your Raspberry Pi

*bitBang CLI*

You're on a Raspberry Pi (keyboard and monitor) and you want to get some files onto it
from your laptop. You usually need a thumb drive for this. The alternative is SSH, which
Raspberry Pi OS turns off by default.

On the Pi, in your home directory:

```
curl -sSfL bitba.ng/install | sh
~/.local/bin/bitbang serve -files-upload
```

(After your next login, plain `bitbang` works too.)

It prints a URL, a QR code and a 6-digit pairing code. The pairing code saves typing the
URL: on your laptop, go to `bitba.ng/<code>`, and the laptop shows a second number, which
you type on the Pi to approve. Then drag files onto the page, and they land in your home
directory on the Pi. Downloading works the other way, and the same page has a terminal on
the Pi too. Uploads are off unless you ask for them, which is what `-files-upload` is for.

When you're done, press Ctrl-C on the Pi.

Release builds cover 64-bit and 32-bit Raspberry Pi OS (`arm64` and `armv7`).

---

# Development and devices

## Reach a database from your dev machine (Postgres, MySQL)

*bitBang CLI*

Your Postgres is on a private network. You want psql on your laptop.

```
bitbang serve forward db.internal:5432
bitbang connect <url> -L 5432:db.internal:5432
psql -h 127.0.0.1 -p 5432 -U you dbname
```

Works for MySQL, Redis, MongoDB, anything speaking TCP.

Use `-pin` and consider a short-lived link -- a database port is not something to leave reachable by anyone holding a URL.

To let other machines on your LAN use the forward, see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

---

## Sync devices that cannot find each other (Syncthing)

*bitBang CLI*

Syncthing finds peers by local discovery or through public relays. Devices on different networks often fall back to relaying, which is slow.

```
bitbang serve forward localhost:22000
bitbang connect <url> -L 22000:localhost:22000
```

Then add `127.0.0.1:22000` as the peer address in Syncthing's config. Direct rather than relayed, without a VPN.

To let other machines on your LAN use the forward, see [letting other machines use a forward](#let-other-machines-on-your-lan-use-a-forward).

**community**

---

## Watch a robot from a browser (ROS, Foxglove)

*bitBang CLI*

`foxglove_bridge` exposes a WebSocket that Foxglove connects to for live visualization. On a LAN this is easy. Across the internet it is a VPN or a hosted service.

```
bitbang serve proxy localhost:8765
```

Connect Foxglove's browser version to the resulting URL and you get live topics, camera feeds, and 3D views from a robot on someone else's network.

This covers observation and teleoperation, not ROS-to-ROS communication -- DDS discovery is multicast and assumes a LAN, and forwarding it over a WAN link is not something to attempt here.

**community**

---

# On an ESP32

## Watch and listen from anywhere on a tiny camera board

*ESP32*

An ESP32-S3 camera board costs about as much as a cheeseburger, and some have a microphone too. The Seeed XIAO ESP32S3 Sense is about the size of a postage stamp. With bitBang's camera program on it, you watch and listen from any browser, with no camera company's cloud in between.

Plug the board into a computer and open the [web installer](https://bitba.ng/setup/) in Chrome or Edge. Pick your board, choose the camera program, and give it your Wi-Fi. When it's done, the installer shows the board's owner URL and a QR code. That URL can change anything, firmware included, so keep it to yourself. To let someone else watch, give them the [share URL](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/api.md#the-devices-links), on the board's settings page, Device tab, under "Shareable link".

To build it yourself, or change it, the source is [examples/camera](https://github.com/richlegrand/bitbang-esp32/tree/main/examples/camera) in bitbang-esp32.

---

## Drive a board's pins from your phone

*ESP32*

You're wiring something up and want to flip an output, set a PWM duty cycle or watch an input, without writing firmware first.

Put the waveforms program on any ESP32 or ESP32-S3 board with PSRAM, from the [web installer](https://bitba.ng/setup/). Open its URL, and each pin can be an input, an output or PWM, with a logic scope above them to watch what they're doing. It works from across the bench or across town.

The source is [examples/waveforms](https://github.com/richlegrand/bitbang-esp32/tree/main/examples/waveforms) in bitbang-esp32, and a good starting point for a device of your own.

---

## Give your ESP32 project a page you can reach from anywhere

*ESP32*

You've built something with an ESP32 and a web page, and you'd like to check on it from
work, or wherever you are. If it serves its page with ESP-IDF's `esp_http_server`, the
page stays as it is, and two calls put it online:

```c
bitbang_config_t cfg = BITBANG_CONFIG_DEFAULT();
ESP_ERROR_CHECK(bitbang_init(&cfg));      /* at startup */
/* start esp_http_server and register your pages, as you do now */
ESP_ERROR_CHECK(bitbang_start(server));
```

At boot the board prints its two URLs in a box on the serial port, with a QR code.
Open the owner URL anywhere and you get your page, served by the board, along with a
settings page, the console and firmware updates that come with bitBang.
[Adding bitBang to a project](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/api.md#adding-bitbang-to-a-project)
has the setup.

---

## Show off your device without getting together

*ESP32*

You've made something, a camera rig or a robot or a light show, and a friend across the
country wants to see it. Send them the board's share URL: it's on the board's settings
page (add `/*settings` to your owner URL), Device tab, under "Shareable link". They open
it in a browser and see your device's own page, live, with its controls.

The share URL uses the device but can't change how it's set up, restart it or update
it. When the demo is over, switch "Share link" off on the same tab: their tab closes,
and the share URL is refused until you switch it back on.

---

## Debug a device you can't plug into

*ESP32*

The board is in the attic, at a customer's, or sealed in a box, and something is wrong.
Add `/*console` to its owner URL and you get its log in the browser: the same lines
`idf.py monitor` shows, from early in the boot. If the program allows it, you can type
commands too, as at the serial port.

If it crashed, the console says so in a strip at the top ("Crash in boot #41, 3 boots
ago: panic after 12.2 min") with Show and Download: the end of the crashed boot's log,
and the backtrace from its core dump. It's saved where a power cycle can't erase it, so
it's still there when you finally look.
[console.md](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/console.md) has
the details.

---

## Update a device in the field from your browser

*ESP32*

You've fixed the bug, and the device is across town. Add `/*ota` to its owner URL,
choose the new `.bin`, and press Install. The device writes it, restarts into it, and
the page tells you how it went.

If the new firmware can't get back online, the device goes back to the old one by
itself after 10 minutes, and the page says the update was rolled back. A bad update
can't strand a device you can't reach. The installer's camera and waveforms programs
have updates on; for your own program,
[ota.md](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/ota.md) shows how.

---

# From Python

## Set up an impromptu security cam

*Python*

Going away for the weekend and leaving the cat on its own? An old laptop with a webcam
will do:

```
pip install bitbang
bitbang-webcam --pin 4821
```

It prints a URL and a QR code. Scan it with your phone, enter the PIN, and you're
watching the webcam live, from anywhere. The video goes straight from the laptop to your
phone: it isn't recorded, and it isn't uploaded anywhere. Ctrl-C ends it.

---

## Show off your Flask or FastAPI app before you deploy it

*Python*

You've got a web app running on your laptop, and a friend or colleague wants to try it
before it's deployed anywhere. Change one line:

```python
from bitbang import BitBangWSGI

app = Flask(__name__)
# ... your routes ...
BitBangWSGI(app).run()          # instead of app.run()
```

It prints a URL and a QR code. They open the URL and use your app, running on your
laptop, as if it were deployed. Add `pin='4821'` for a PIN. Stop it and the URL stops
working; run it again and it's the same URL. For FastAPI or Quart, use `BitBangASGI`,
after `pip install "bitbang[fastapi]"`.

---

## Share a live dashboard from a Raspberry Pi

*Python*

A Pi in the greenhouse is logging temperatures, and you'd like to see them from the
kitchen, or from a trip. A small Flask app that shows the latest readings, run the same
way:

```python
from flask import Flask
from bitbang import BitBangWSGI

app = Flask(__name__)

@app.route('/')
def readings():
    return f'<h1>{read_temperature():.1f} °C</h1>'   # your sensor

BitBangWSGI(app, program_name='greenhouse').run()
```

`program_name` gives the dashboard its own identity, and so its own URL, separate from
any other bitBang app on the Pi. Run it from a systemd unit to keep it up across reboots.

**community**

---

# Techniques

## What a forwarding listener exposes

Worth reading before handing out a URL for any of the forwarding recipes above.

**By default the listener never names a target.** Only the connector does, in `connect -L`.
So a plain `bitbang serve forward` reaches any host and port that machine can route to, and
whoever holds the URL chooses. The port in a recipe is the connector's choice, not a
restriction -- a link handed out for a database also reaches the rest of that network.

**Name the targets and it stops being a general-purpose door:**

```
bitbang serve forward db.internal:5432
bitbang serve forward 127.0.0.1:22,printer.local:631   # more than one
bitbang serve forward nas.local                          # any port on one host
```

Anything else is refused, with the listener saying what it does allow. The recipes above
pin their target for this reason. A bare host with no port allows every port on that host,
which is the jump-host shape -- convenient, and worth choosing deliberately.

Targets are matched as written and never resolved, so allowing `192.168.1.50:22` does not
allow `nas.local:22` even when the name points there. Write the target the way the
connector will.

**Forwarding is its own mode.** `bitbang serve forward` never starts a shell, so a listener
meant to be a wire has nothing to escalate to. `bitbang serve shell` is the reverse -- a
shell and no forwarding. `bitbang serve` offers both, along with files and the proxy.

Two more ways to hand out less:

- **A narrowed link.** A link's `grant` takes the same words `serve` does, so
  `"grant": "forward"` forwards ports and cannot open a shell even on a listener that
  serves both -- and `"grant": "forward db:5432"` picks a single target out of the ones
  the listener reaches. See [access that expires](#give-someone-access-that-expires); the
  same table takes it with or without an `expires`. Such a link is CLI-only -- there is
  nothing for a browser to render.
- **A PIN.** `-pin` on the listener adds a second factor to everything it serves.

The proxy works the same way: `bitbang serve proxy host:port` pins one, and a
comma list offers a choice.

---

## Let other machines on your LAN use a forward

`bitbang` does not have to run on the machine doing the connecting. Run it on one always-on box -- a Pi, a NAS, an old laptop -- with the forwarded port bound to the LAN interface, and other devices on that network reach the service with nothing installed.

```
bitbang connect <url> -L 3389:windows-pc:3389 -g
```

`-g` binds the forwarded port to the LAN rather than loopback. Any machine on your network now points its RDP client at `linux-box:3389`.

This is how you get around Windows' SMB port restriction, and how devices that can never run a tunnel client -- a smart TV, a printer, a borrowed laptop -- reach a remote service.

Each forward is one service at one address. This is not a route to the whole remote network; it is one port made local.

**Two cautions.** The forwarding machine should be Linux, macOS, or a Pi rather than Windows, since Windows binds 445 for its own SMB server. And `-g` exposes the forwarded service to everyone on that LAN. Fine at home. Not fine on a shared or office network.

---

## Known not to work

**Plex.** Its client apps expect to reach the server through Plex's own account infrastructure, and the web UI makes assumptions that do not survive proxying. Jellyfin works; Plex has other plans and doesn't like to be proxied.

**Anything needing a stable public hostname.** BitBang gives you an unguessable URL on `bitba.ng`, not a domain with a certificate. If you need `myapp.example.com`, you want a reverse proxy or a tunnel service.

**Unattended devices with no always-on process.** BitBang runs while `serve` runs. If the process dies, the URL is dead until it restarts. Use a systemd unit for anything you expect to be up.

**Mobile apps that hardcode a server address.** Proxying works for browsers. An app expecting `homeassistant.local:8123` will not find it through a bitBang URL.

*Found something else that does not work? [Open an issue](https://github.com/richlegrand/bitbang/issues) -- this section is more useful than the ones above.*

---

## Contributing a recipe

Open a PR adding a section to this file. Keep it to the problem, the commands, and any gotchas -- if a recipe needs three screens, it is a tutorial rather than a recipe.

Mark it **community** unless it has been verified on more than one setup. Recipes tested by someone other than their author get the mark removed.
