# WebRTC and real-time media

## What WebRTC is

A set of protocols and a browser API for audio, video and data between peers with interactive latency (target under about 400 ms one way, 150 ms for comfortable talk). It covers capture, codecs, NAT traversal, encryption, congestion control and playout. It leaves **signalling** to you: how peers find each other and exchange session descriptions. A classic introduction: [webrtc.org blog](https://webrtc.github.io/webrtc-org/blog/2012/07/23/a-great-introduction-to-webrtc.html).

| Piece | Job |
|---|---|
| SDP offer and answer | describes codecs, keys and transport for each side |
| ICE | finds a working network path |
| STUN | tells a client its public address and port |
| TURN | relays traffic when no direct path works |
| DTLS-SRTP | key exchange, then encrypted media over UDP |
| SCTP over DTLS | data channels, reliable or not, ordered or not |
| RTCP feedback | loss reports, retransmission and keyframe requests, bandwidth estimates |

When not to use it: one-way viewing where seconds of delay are fine. LL-HLS or DASH through a CDN costs far less and scales without effort. Server-to-client text updates want SSE or WebSocket.

## Setting up a call

1. Both clients connect to your signalling service, usually over WebSocket.
2. The caller creates an offer (SDP) and sends it through signalling. The callee answers.
3. Each gathers ICE **candidates**: *host* (local address), *server reflexive* (public address learned from STUN), *relay* (address on a TURN server). They are sent as found ("trickle ICE"), which shortens setup.
4. ICE tests candidate pairs with STUN checks in both directions and selects the best that works. Sending outward opens each NAT's mapping, and so the peer's packets then get in: hole punching.
5. DTLS handshake over the chosen pair, then media flows.

On a network change, an **ICE restart** gathers again and continues the same session.

## NAT behaviour decides who needs a relay

| NAT mapping | Direct connection |
|---|---|
| Endpoint-independent (same public port for all destinations) | works |
| Address- or port-dependent ("symmetric"), one side | often works if the other side is lenient |
| Symmetric on both sides, or UDP blocked | needs TURN |

Common planning figure: 10-20% of peer-to-peer sessions need a relay, more in corporate networks. Measure your own. Offer TURN over UDP 3478, TCP, and **TLS on 443** for strict firewalls.

TURN sizing: a relayed 1:1 call at 1.5 Mbit/s each way passes 3 Mbit/s in and 3 Mbit/s out of the server. 1,000 concurrent relayed calls need 3 Gbit/s egress. Issue short-lived credentials per user (HMAC of an expiry time); a TURN server with a fixed password will be abused as a free proxy, and it must refuse to relay to private address ranges.

## Topologies

For n participants each sending b:

| Topology | Client up / down | Server egress | Use |
|---|---|---|---|
| Mesh | (n-1)b / (n-1)b | 0 | up to 3-4 people |
| SFU (forwards packets) | b / (n-1)b | n(n-1)b | default for groups |
| MCU (decodes, mixes, encodes) | b / b | nb plus heavy CPU | phone bridges, weak clients, recording |

At b = 1.5 Mbit/s and n = 5: mesh needs 6 Mbit/s of upload per person, which home links often lack. An SFU needs 1.5 up and 6 down each, with 30 Mbit/s of server egress. At n = 50 naive forwarding is 50 × 49 × 1.5 = 3,675 Mbit/s, so large rooms limit what each person receives:

- **Simulcast:** the sender encodes two or three sizes, and the SFU forwards the one that suits each receiver.
- **SVC** (VP9, AV1): one layered stream; the SFU drops layers.
- Forward only visible tiles, thumbnails at low rate, and the 3 loudest audio streams.

Beyond one server, cascade SFUs: users join the nearest and servers exchange one copy of each stream between regions. Beyond a few thousand viewers, bridge to HLS or a WebRTC-capable CDN.

An SFU normally holds the media keys, so "encrypted" means to the server. End-to-end encryption needs an extra layer (encoded transforms, SFrame with MLS keys), and costs server-side recording and transcription.

Whether a product should be peer-to-peer at all, how peers find each other (trackers, hash tables), swarm arithmetic and attacks are in `sd-architecture-microservices`, `peer-to-peer.md`.

## Media quality under loss

- **Jitter buffer:** delays playout to smooth arrival times; adapts between roughly 20 and 200 ms.
- **NACK:** request the missing packet. Worth it when RTT is well under the buffer.
- **FEC:** redundant data, for high RTT or burst loss. Opus has it built in.
- **PLI / keyframe request:** restart a broken video. Keyframes are several times larger, so a join storm causes a bitrate spike. Rate limit requests at the SFU.
- **Congestion control:** delay-based estimates (Google Congestion Control with transport-wide feedback) lower the bitrate before loss begins. The video degrades, the call survives.

Priority when capacity falls: audio first, then screen text sharpness, then video frame rate or size.

Audio overhead: Opus at 32 kbit/s in 20 ms packets is 50 packets/s of 80 bytes. RTP, UDP and IPv4 headers add 12 + 8 + 20 = 40 bytes, so the wire rate is 120 × 8 × 50 = 48 kbit/s before the SRTP tag. For low bitrates, longer packets save more than better codecs.

## Data channels

Configurable reliability per channel. For game-like state:

```js
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: "stun:stun.example.com:3478" },
    { urls: ["turn:turn.example.com:3478?transport=udp",
             "turns:turn.example.com:443?transport=tcp"],
      username: creds.user, credential: creds.pass },   // short-lived, from your API
  ],
});
const state = pc.createDataChannel("state", { ordered: false, maxRetransmits: 0 });
const events = pc.createDataChannel("events");           // reliable, ordered
pc.onicecandidate = e => e.candidate && signal.send({ candidate: e.candidate });
pc.oniceconnectionstatechange = () => {
  if (pc.iceConnectionState === "failed") pc.restartIce();
};
```

Check `bufferedAmount` before sending, or a slow peer grows memory. For client-to-server datagrams, WebTransport over HTTP/3 is simpler; check browser support.

For ingest from encoders, WHIP (RFC 9725) standardises signalling as one HTTP POST. WHEP does the same for playback; check its status.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Works at home, fails in offices | UDP blocked, no TURN over TLS 443 | Add `turns:` on 443 |
| Connects, no media | SFU advertises a private address, or media ports closed | Set the public address, open the UDP range or use a single-port SFU |
| One-way audio | Asymmetric firewall, track muted or not negotiated | `chrome://webrtc-internals`, compare packets sent and received |
| Slow join, 5 s or more | Not trickling, dead TURN URL in list | Trickle, prune servers |
| Freezes when somebody joins | Keyframe burst | Rate limit PLI, simulcast |
| Rising delay on an SFU at fine bandwidth | Packets per second or CPU limit | Count packets, spread rooms |

Size SFUs by packets per second as well as bits: 1.5 Mbit/s of video at 1,100 bytes is about 170 packets/s, so 5,000 forwarded streams is 850,000 packets/s.

## What to monitor

From `getStats()`: join success and time to first media, share relayed by TURN, RTT, jitter, loss, freeze count and duration, bitrate against target. From servers: packets per second, egress, rooms per node, keyframe requests. Slice by network and client version, since averages hide the bad calls.

Rooms are stateful: to drain, stop placing new rooms and wait, or move participants with an ICE restart to another node.

## Level 5

- RFC 8825 (overview), 8445 (ICE), 8656 (TURN), 8831 (data channels), 8888 (congestion feedback).
- "WebRTC for the Curious" (free book). Paper: "Analysis and Design of the Google Congestion Control for WebRTC".
- Source: libwebrtc, Pion (Go, readable), mediasoup, LiveKit, Janus.
- Open work: Media over QUIC as a common base for interactive and broadcast media, and practical end-to-end encryption in large rooms.
