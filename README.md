[English](README.md) | [한국어](README.ko.md)

<h1 align="center">
  <br>
  <img src="https://raw.githubusercontent.com/moparisthebest/xmpp-proxy/master/contrib/logo/xmpp_proxy_color.png" alt="xmpp-proxy logo" width="200">
  <br>
  xmpp-proxy
  <br>
</h1>

<p align="center">
  <a href="https://ci.moparisthe.best/job/moparisthebest/job/xmpp-proxy/job/master/"><img src="https://ci.moparisthe.best/job/moparisthebest/job/xmpp-proxy/job/master/badge/icon?style=for-the-badge" alt="Build Status"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge" alt="License: AGPLv3"></a>
  <a href="Cargo.toml"><img src="https://img.shields.io/badge/Rust-2018_edition-orange?style=for-the-badge&logo=rust&logoColor=white" alt="Rust 2018"></a>
</p>

**A reverse proxy and outgoing proxy for XMPP servers and clients — handles [STARTTLS], [Direct TLS], [QUIC], [WebSocket C2S], [WebSocket S2S], and [WebTransport] without an XML parser, and enforces stanza size limits.**

<table>
<tr><td><b>TLS termination</b></td><td>Accepts encrypted connections from the internet and forwards plain TCP to a local XMPP server. No TLS configuration needed on the server itself.</td></tr>
<tr><td><b>Outgoing proxy</b></td><td>Accepts plain TCP from a local XMPP server, performs SRV / <a href="#link-refs">host-meta</a> / <a href="#link-refs">POSH</a> lookups, establishes TLS to remote servers, and falls back through the full SRV chain on failure.</td></tr>
<tr><td><b>S2S certificate validation</b></td><td>Requires and validates client certificates for server-to-server connections using CA, host-meta, host-meta2, and POSH.</td></tr>
<tr><td><b>PROXY protocol</b></td><td>Optionally sends PROXY protocol v1 headers so the upstream XMPP server sees the real client IP for logging and rate limiting.</td></tr>
<tr><td><b>Stanza size limiting</b></td><td>Enforces configurable stanza size limits on the byte stream — no XML parser overhead.</td></tr>
<tr><td><b>Multiple protocols</b></td><td>STARTTLS, Direct TLS, QUIC (XEP-0467), WebSocket (RFC 7395 / XEP-0468), and WebTransport in a single binary.</td></tr>
<tr><td><b>Compile-time features</b></td><td>Enable only the directions and protocols you need. TLS provider is selectable: ring, aws-lc-rs, or aws-lc-rs-fips.</td></tr>
</table>

---

## Quick Install

```bash
# From crates.io
cargo install xmpp-proxy

# Or download a static binary from releases
# https://github.com/moparisthebest/xmpp-proxy/releases
```

---

## Configuration

```bash
mkdir /etc/xmpp-proxy/
cp xmpp-proxy.toml /etc/xmpp-proxy/
```

Edit `/etc/xmpp-proxy/xmpp-proxy.toml` — every option is documented inline in the file.

Place your TLS key and certificate in `/etc/xmpp-proxy/`:

```
/etc/xmpp-proxy/le.key
/etc/xmpp-proxy/fullchain.cer
```

A sample systemd unit is provided in `xmpp-proxy.service`, locked down to minimal privileges. Set ownership before starting:

```bash
chown -Rv 'systemd-network:' /etc/xmpp-proxy/
```

```
Usage: xmpp-proxy [/path/to/xmpp-proxy.toml]
       (default: /etc/xmpp-proxy/xmpp-proxy.toml)
```

---

## Prosody Integration

### Reverse Proxy + Outgoing Proxy

In this mode Prosody handles no TLS at all — xmpp-proxy does everything. Move Prosody's TLS key to `/etc/xmpp-proxy/le.key` and the certificate to `/etc/xmpp-proxy/fullchain.cer`.

Edit `/etc/prosody/prosody.cfg.lua`:

```lua
-- Add to modules_enabled (use this fork until upstream merges):
"net_proxy";  -- https://raw.githubusercontent.com/moparisthebest/xmpp-proxy/refs/heads/master/contrib/prosody-modules/mod_net_proxy.lua

-- Listen on localhost only
interfaces = { "127.0.0.1" }

-- Disable encryption (xmpp-proxy handles it)
s2s_require_encryption = false
s2s_secure_auth = false
c2s_require_encryption = false
allow_unencrypted_plain_auth = true

-- xmpp-proxy outgoing
proxy_out = { "127.0.0.1", 15270 }
proxy_secure = true

-- PROXY protocol port mapping
proxy_port_mappings = {
    [15222] = "c2s",
    [15269] = "s2s"
}

-- Let xmpp-proxy own the standard ports
c2s_ports = {}
legacy_ssl_ports = {}
s2s_ports = {15268}  -- at least one needed for outgoing S2S
```

### Reverse Proxy Only

Both Prosody and xmpp-proxy need valid TLS certificates in this mode.

Edit `/etc/prosody/prosody.cfg.lua`:

```lua
-- Add to modules_enabled:
"net_proxy";

-- Mark proxy connections as secure
proxy_secure_in = true

-- PROXY protocol port mapping
proxy_port_mappings = {
    [15222] = "c2s",
    [15269] = "s2s"
}

-- Let xmpp-proxy own the standard ports
c2s_ports = {}
legacy_ssl_ports = {}
s2s_ports = {15268}
```

---

## Build Features

xmpp-proxy is built with Cargo feature flags. Pick what you need.

**Direction** (one or more required):

| Feature | Description |
|---------|-------------|
| `c2s-incoming` | Accept incoming client-to-server connections |
| `c2s-outgoing` | Create outgoing client-to-server connections |
| `s2s-incoming` | Accept incoming server-to-server connections |
| `s2s-outgoing` | Create outgoing server-to-server connections |

**Protocol** (one or more required):

| Feature | Description |
|---------|-------------|
| `tls` | STARTTLS and Direct TLS |
| `quic` | QUIC (XEP-0467) |
| `websocket` | WebSocket (RFC 7395 / XEP-0468); also enables incoming TLS |
| `webtransport` | WebTransport — requires `quic` |

**CA roots** (pick exactly one, not needed for `c2s-incoming` only):

| Feature | Description |
|---------|-------------|
| `tls-ca-roots-native` | Load CA certs from the OS |
| `tls-ca-roots-bundled` | Bundle webpki-roots CA certs in the binary |

**TLS provider** (pick exactly one):

| Feature | Description |
|---------|-------------|
| `tls-ring` | ring (default) |
| `tls-aws-lc-rs` | AWS libcrypto |
| `tls-aws-lc-rs-fips` | FIPS-validated AWS libcrypto |

**Examples:**

```bash
# Reverse proxy — STARTTLS/TLS only
cargo build --release --no-default-features \
  --features c2s-incoming,s2s-incoming,tls,tls-ca-roots-native,tls-ring

# Reverse proxy — STARTTLS/TLS/QUIC
cargo build --release --no-default-features \
  --features c2s-incoming,s2s-incoming,tls,quic,tls-ca-roots-native,tls-ring

# Full build (all protocols, both directions)
cargo build --release
```

Use `./check-all-features.sh` to verify all supported feature combinations compile.

---

## Development

```bash
# Unit tests
cargo test

# Network-dependent tests (may be flaky)
cargo test --features net-test

# Integration tests (requires rootless podman)
cd integration && ./test.sh
```

All tests must pass before pushing. See the [Rootless Podman](https://wiki.archlinux.org/title/Podman#Rootless_Podman) wiki for podman setup.

Submit changes as a PR on [GitHub](https://github.com/moparisthebest/xmpp-proxy) or [code.moparisthebest.com](https://code.moparisthebest.com/moparisthebest/xmpp-proxy), or send a patch by email, XMPP, fediverse, or carrier pigeon.

---

## License

GNU AGPLv3 — see [LICENSE.md](LICENSE.md) for details.

Thanks to [rxml](https://github.com/horazont/rxml) for providing afl-fuzz seeds.

---

## TODO

1. Full Tor integration for `.onion` domains
2. Write the WebTransport XEP
3. Document systemd socket activation support
4. Document use as a library

<a name="link-refs"></a>

[STARTTLS]: https://datatracker.ietf.org/doc/html/rfc6120#section-5
[Direct TLS]: https://xmpp.org/extensions/xep-0368.html
[QUIC]: https://xmpp.org/extensions/xep-0467.html
[WebSocket C2S]: https://datatracker.ietf.org/doc/html/rfc7395
[WebSocket S2S]: https://xmpp.org/extensions/xep-0468.html
[WebTransport]: https://www.w3.org/TR/webtransport/
[POSH]: https://datatracker.ietf.org/doc/html/rfc7711
[host-meta]: https://xmpp.org/extensions/xep-0156.html
[host-meta2]: https://xmpp.org/extensions/inbox/host-meta-2.html
[PROXY protocol]: https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt
