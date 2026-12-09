# The road to the stack

How a WebRTC stack written by Amazon found itself running inside bitBang on
the ESP32.

> "It's a mildly interesting story." -- my wife

WebRTC on a microcontroller had its coming-out party in April 2021, when
[libpeer](https://github.com/sepfy/libpeer) (then called "pear") hit the
front page of Hacker News: a small, readable WebRTC stack in plain C, MIT
licensed, streaming H.264 from a Raspberry Pi to a browser. Its author, sepfy,
went on to bring it to the ESP32, and for a lot of us it was the first proof
that this could be done at all.

Why is that such a big deal? WebRTC isn't one protocol, it's a stack of them:
ICE, STUN and TURN to find a way through the routers, DTLS for the handshake,
SRTP to encrypt the media, SCTP to carry the data channels, and SDP to
describe it all. It makes your head swim, and a browser won't talk to you
until every one of them works. Anyone who was around for the first embedded
TCP/IP stacks in the mid-1990s remembers the feeling: a little chip, suddenly
on speaking terms with the internet. (Wow.) Embedded WebRTC is that moment
all over again.

That's what pulled me in. For years I had envisioned a small robot you could
drive from anywhere: no app, no subscription, no lag, just a link and a
browser. libpeer had finally made it possible, and I made some contributions
to the project that were needed, such as adding multiple data channels.
sepfy was a pleasure to work with. The robot became
[Goby](https://hackaday.com/2025/04/17/tiny-hackable-telepresence-robot-for-under-100-meet-goby/),
which launched on Kickstarter in April 2025. It was cuter (and cheaper) than
practically every robot on the market (IMHO), and a bit too niche. But the
part underneath it, a board you can reach from anywhere, peer to peer, for
free, wasn't niche at all. That part became the impetus for bitBang.

Meanwhile, Espressif (the maker of the ESP32) took up libpeer too. Their
[esp-webrtc-solution](https://github.com/espressif/esp-webrtc-solution) says
so plainly: esp_peer is "derived from libpeer" with "enhancements and
optimizations for the ESP32 series." Fair enough, that's what MIT is for. But
the improved peer connection ships only as precompiled libraries, one for each
Espressif chip, under a license that allows its use "EXCLUSIVELY with
Espressif Systems products." The original is still open. The improvements
aren't, and you can't fix what you can't see. When the data channel tops out
at 43 KB/s inside a binary, there's no next move but to file an issue and
hope.

So I went looking for a stack that was open and complete (and maybe even
better than esp_peer), and spent several months of evenings and weekends
porting [libdatachannel](https://github.com/paullouisageneau/libdatachannel) (a
famously well-written C++ implementation of WebRTC) to the ESP32. I got it
working, but it was a tad bit too big and too hungry for a microcontroller.

Then I stumbled onto the
[Amazon Kinesis Video Streams WebRTC SDK](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c),
hiding in plain sight: a complete WebRTC stack in pure C, Apache-2.0
licensed, whose first real commit, in November 2019, came from Sean DuBois,
the creator of [Pion](https://github.com/pion/webrtc). Amazon wrote it from
scratch for the cameras on its Kinesis Video Streams service: baby
monitors, video doorbells, robot vacuums, etc. It's easy to overlook because
of the repo's name -- surely it's tailored for Amazon and their IoT platform 
(one would think),
but it's not. It's a generic WebRTC stack. And here's the most exciting
part: among its nearly 300 branches sits a branch called
[beta-reference-esp-port](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/tree/beta-reference-esp-port).
An Espressif engineer had quietly ported the stack to the ESP32, over a hundred
commits, nearly all his own. An open alternative had been there all along,
reasonably well-camouflaged and (ironically) tied back to Espressif. It just wasn't
on the main branch, a branch which ships in who knows how many
products, has its own test suite, and is actively maintained by Amazon.

bitBang for the ESP32 now runs on it. 
Amazon built it to sell
cloud video for their IoT platform; bitBang uses it to skip the cloud
entirely. Our changes (about 60 commits so far -- DTLS, SCTP, teardown,
instrumentation) live on a
[public fork](https://github.com/richlegrand/amazon-kinesis-video-streams-webrtc-sdk-c/tree/bitbang),
where you're free to browse the code, file an issue, submit a PR, etc. It's a
full, generic WebRTC stack for the ESP32. It's robust, uses a reasonable
amount of memory and CPU
([the numbers](https://github.com/richlegrand/bitbang-esp32/blob/main/docs/bitbang_resources.md)),
and it isn't tied to bitBang. Enjoy! :)
