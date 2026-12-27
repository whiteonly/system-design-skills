# TLS, HTTPS, mTLS and certificates

## SSL, TLS and mTLS

TLS gives a connection **confidentiality**, **integrity** and **authentication of the server**; with mTLS, of the client too.

| Version | Status |
|---|---|
| SSL 2.0, 3.0 | Broken, forbidden |
| TLS 1.0, 1.1 | Deprecated by RFC 8996, disable |
| TLS 1.2 | Acceptable with ECDHE key exchange and AEAD ciphers |
| TLS 1.3 (RFC 8446) | Default: faster, no weak options, forward secrecy always |

"SSL certificate" is just an old name: the X.509 certificate does not depend on the protocol version.

TLS protects bytes between two endpoints. It does not say the site is honest, protect data after termination, hide which IP you contacted, or fix application flaws. A padlock on a phishing page is genuine.

## How HTTPS works

Plain HTTP has [two separate gaps](https://newsletter.systemdesign.one/p/how-does-https-work) (2025, public part), and it helps to keep them apart. Anyone on the path can read or alter the traffic, and nothing shows that the server is the right one. Encryption alone closes only the first: an encrypted connection to an impostor is private and worthless. That is why switching off certificate verification "just to get it working" removes nearly all the protection, even though the traffic is still encrypted.

HTTPS is HTTP inside TLS, normally on port 443. TLS 1.3 over TCP:

1. TCP connect (1 round trip).
2. **ClientHello**: supported ciphers, a random value, the server name (SNI), protocols (ALPN), and *key shares* (ephemeral Diffie-Hellman public values).
3. **ServerHello** with its key share. Both now derive the same secrets; everything after this is encrypted.
4. Server sends its **certificate**, a **CertificateVerify** signature over the handshake transcript (proves it holds the private key), and **Finished**.
5. Client validates the certificate and signature, sends **Finished** and the first request together.

> Source correction: sources describe the client choosing a session key and encrypting it with the server's public key. That is the RSA key transport of older TLS, removed in 1.3. Modern handshakes *agree* a key with ephemeral Diffie-Hellman; the certificate key only signs. This gives forward secrecy: stealing the server key later does not decrypt recorded traffic.

**Why symmetric encryption for the data?** Speed: AES-GCM with hardware support runs at gigabytes per second per core, while public-key operations handle small inputs at thousands per second. A source adds that asymmetric encryption works in only one direction; the server could use a client key pair, so cost is the actual reason.

### Handshake cost

At 80 ms round trip, time to first response byte (ignoring server time):

| Protocol | Round trips | Time |
|---|---|---|
| TCP + TLS 1.2 full | 1 + 2 + 1 | 320 ms |
| TCP + TLS 1.3 full | 1 + 1 + 1 | 240 ms |
| TCP + TLS 1.3 with 0-RTT | 1 + 1 | 160 ms |
| QUIC (HTTP/3) full | 1 + 1 | 160 ms |
| QUIC 0-RTT | 1 | 80 ms |

Terminate near users, keep connections alive, use resumption. **0-RTT data can be replayed** by an attacker, so permit it only for safe idempotent requests; the origin can answer `425 Too Early`.

## Certificates and chain validation

A certificate binds names to a public key, signed by a CA. The client checks:

1. A chain from leaf through intermediates to a root in its trust store.
2. Signatures, and validity dates.
3. The hostname matches a **SAN** entry (the common name is ignored). `*.example.com` covers one label only.
4. Key usage, CA constraints.
5. Revocation, in whatever way the client does it, and Certificate Transparency proofs in major browsers.

The server must send intermediates. Leaving them out works in some browsers and fails in API clients, a classic puzzle.

**Revocation is weak.** CRLs are large and OCSP checks were commonly ignored on failure; major CAs have moved away from OCSP. The industry answer is short lifetimes. Under CA/Browser Forum ballot SC-081v3 the maximum for public certificates falls to 200 days (15 March 2026), 100 days (15 March 2027) and 47 days (15 March 2029). Verify current dates. Manual renewal is therefore finished: automate with ACME.

Renew at about two thirds of life: for 47 days, day 31, leaving 16 days to notice a failure.

| Challenge | Proves by | Use |
|---|---|---|
| HTTP-01 | File on port 80 | Simple single hosts |
| DNS-01 | TXT record | Wildcards, private hosts. Delegate `_acme-challenge` by CNAME so the client cannot edit the whole zone |
| TLS-ALPN-01 | Special handshake on 443 | Port 80 closed |

Add **CAA** records to restrict which CAs may issue, and watch **Certificate Transparency** logs for certificates you did not request. Internal hostnames in public certificates are published there.

## Is HTTPS safe from interception?

Interception needs the client to *trust the interceptor's certificate*. Debugging proxies such as Fiddler, and corporate inspection products, install their own root CA on the machine, terminate TLS, and open a second TLS connection to the real server. There are two sessions with two different keys. Without that trusted root the client rejects the certificate.

> Source correction: the described attack passes one session key along and re-encrypts it for the server. With modern key agreement each side of the proxy has its own independent keys. The prerequisite is right: a trusted root on the client.

So the defences are:

- Protect trust stores: device management, no user-installed roots for apps (Android apps ignore them by default since Android 7).
- **HSTS** so that a first plain-HTTP request cannot be downgraded: `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`. Start with a small `max-age`; preload is hard to undo and breaks any HTTP-only subdomain.
- Never disable verification in code (`verify=False`, `InsecureSkipVerify`). Scan for it. Add your internal CA to the trust store instead.
- Pinning in mobile apps: stops many interceptors but bricks the app if pins go stale. If needed, pin to a CA or backup keys, ship an expiry. Do not use it on the web.
- Where intermediaries (CDN, corporate proxy) must not read a field, encrypt it at the application layer.

SNI exposes the hostname; Encrypted Client Hello hides it where client, DNS and server support it.

## Server configuration

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/tls/fullchain.pem;   # leaf + intermediates
    ssl_certificate_key /etc/tls/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_session_cache   shared:tls:10m;
    ssl_session_tickets off;     # or rotate ticket keys across the fleet daily
    add_header Strict-Transport-Security "max-age=63072000" always;
}
server { listen 80; server_name api.example.com; return 301 https://$host$request_uri; }
```

Generate from Mozilla's SSL Configuration Generator and check with `testssl.sh` or SSL Labs. For APIs, close port 80 rather than redirect: a redirect hides clients that already leaked a token in plain text.

**Where to terminate**

| Choice | Use when | Note |
|---|---|---|
| At CDN or load balancer, plain behind | Rarely | Internal traffic readable |
| Terminate and re-encrypt | Default | Verify the origin's certificate, not just encrypt |
| Passthrough (L4) | Service must see the client certificate or provider must not see content | Lose L7 routing and WAF |

If you use a CDN, block direct access to the origin (authenticated origin pull with mTLS or a private tunnel), or attackers go around it.

## Mutual TLS

The server also sends a `CertificateRequest`; the client proves possession of its key. This gives strong **workload or device identity** with no bearer secret to steal from a log.

Use it for service-to-service traffic, B2B APIs with few partners, managed devices, IoT. Avoid it for consumers (browser prompts, device changes).

Verifying the chain is only half. You must also **authorize the identity** in the certificate:

```yaml
# Istio: only the checkout workload may call payments, over mTLS
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: {name: default, namespace: payments}
spec: {mtls: {mode: STRICT}}
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: {name: payments-allow, namespace: payments}
spec:
  action: ALLOW
  rules:
  - from: [{source: {principals: ["cluster.local/ns/shop/sa/checkout"]}}]
    to: [{operation: {methods: ["POST"], paths: ["/v1/charges"]}}]
```

**SPIFFE** standardises names (`spiffe://trust-domain/ns/shop/sa/checkout`) and short-lived certificates (SVIDs); **SPIRE** issues them after attesting node and workload, so there is no first secret to distribute. Meshes do this for you.

Practical points:

- **Use a private CA.** Public CAs are dropping the client-authentication usage from TLS certificates because of Chrome root programme rules (reported final date for new certificates 15 March 2027; Let's Encrypt has already changed its default). Partners who present public web certificates as client certificates will break. Check your CA's notice.
- Keep the root offline or in an HSM; issue from intermediates; one trust domain per environment.
- Certificates of 1 to 24 hours, rotated automatically, replace revocation. Processes must reload without restart.
- If a proxy terminates mTLS and forwards identity in a header, strip that header from inbound requests and accept it only from the proxy.
- mTLS says which *service* called, not which *user*. Pair with a user token (`tokens.md`).
- Roll out: permissive mode, measure plaintext, strict per namespace.

Rotation of a CA: distribute new root *alongside* old, wait until everywhere, issue from new, wait for old leaves to expire, remove old. Skipping the first step is a full outage.

## Post-quantum transition

Recorded traffic could be decrypted by a future quantum computer ("harvest now, decrypt later"), so key exchange moves first. The hybrid **X25519MLKEM768** combines classical and ML-KEM; it is enabled by default in current major browsers and large CDNs. It adds 1,184 bytes to the ClientHello and 1,088 to the reply, which can split the ClientHello across packets and break old middleboxes. Signatures (ML-DSA) are bigger and less urgent, since forging needs a quantum computer at the time of connection. Action now: inventory where cryptography is used, enable hybrid at the edge, prioritise data that must remain secret for ten years or more.

## TLS failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Sudden total outage, "certificate expired" | Renewal failed silently, or renewed but not reloaded | Monitor the *served* certificate from outside; reload hook |
| Works in browser, fails in curl or Java | Missing intermediate, old trust store | Serve full chain; update store |
| Handshake failures after hardening | Old clients | Measure versions in logs before disabling |
| CPU spike after restart | All clients do full handshakes | Resumption, ECDSA, connection reuse, jittered reconnects |
| Intermittent `certificate unknown` in mesh | Partial CA rotation or clock skew | Trust both roots; NTP |
| Works on small requests, hangs in handshake | MTU or middlebox dropping a large ClientHello | Fix MTU, test hybrid groups |

Monitor: days to expiry on every endpoint including internal and databases (alert at a third of life left), handshake error rate by reason, protocol versions, resumption rate, unexpected CT entries, share of plaintext internal traffic.

Go further: RFC 8446; RFC 9325 (secure use of TLS); the free walkthrough "The Illustrated TLS 1.3 Connection"; SPIRE's source for attestation.
