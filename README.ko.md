[English](README.md) | [한국어](README.ko.md)

<h1 align="center">
  <br>
  <img src="https://raw.githubusercontent.com/moparisthebest/xmpp-proxy/master/contrib/logo/xmpp_proxy_color.png" alt="xmpp-proxy 로고" width="200">
  <br>
  xmpp-proxy
  <br>
</h1>

<p align="center">
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge" alt="라이선스: AGPLv3"></a>
  <a href="Cargo.toml"><img src="https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"></a>
  <a href="#빌드-기능"><img src="https://img.shields.io/badge/TLS-rustls%20%2B%20ring-blueviolet?style=for-the-badge" alt="TLS: rustls + ring"></a>
</p>

**XML 파서 없이 [STARTTLS], [Direct TLS], [QUIC], [WebSocket C2S], [WebSocket S2S], [WebTransport]를 지원하고 stanza 크기를 제한하는 XMPP 서버 및 클라이언트용 리버스 프록시 겸 아웃고잉 프록시.**

<table>
<tr><td><b>TLS 종료</b></td><td>인터넷에서 암호화된 연결을 수락하고 로컬 XMPP 서버로 일반 텍스트 TCP를 전달합니다. 서버 자체에는 TLS 설정이 필요하지 않습니다.</td></tr>
<tr><td><b>아웃고잉 프록시</b></td><td>로컬 XMPP 서버로부터 일반 텍스트 TCP를 수락하고, SRV / host-meta / POSH 조회를 수행한 후 원격 서버에 TLS로 연결합니다. 실패 시 전체 SRV 체인을 순서대로 시도합니다.</td></tr>
<tr><td><b>S2S 인증서 검증</b></td><td>CA, host-meta, host-meta2, POSH를 사용하여 서버 간 연결의 클라이언트 인증서를 요구하고 검증합니다.</td></tr>
<tr><td><b>PROXY 프로토콜</b></td><td>선택적으로 PROXY 프로토콜 v1 헤더를 전송하여 업스트림 XMPP 서버가 로깅 및 속도 제한에 실제 클라이언트 IP를 사용할 수 있게 합니다.</td></tr>
<tr><td><b>Stanza 크기 제한</b></td><td>XML 파서 오버헤드 없이 바이트 스트림에서 설정 가능한 stanza 크기 제한을 적용합니다.</td></tr>
<tr><td><b>다중 프로토콜</b></td><td>STARTTLS, Direct TLS, QUIC (XEP-0467), WebSocket (RFC 7395 / XEP-0468), WebTransport를 단일 바이너리로 지원합니다.</td></tr>
<tr><td><b>컴파일 타임 기능 플래그</b></td><td>필요한 방향과 프로토콜만 활성화합니다. TLS 제공자 선택 가능: ring, aws-lc-rs, aws-lc-rs-fips.</td></tr>
</table>

---

## 아키텍처

```mermaid
flowchart LR
    subgraph Internet["인터넷"]
        C[XMPP 클라이언트]
        RS[원격 XMPP 서버]
    end

    subgraph xmpp-proxy
        IN["수신 리스너\n:5222 STARTTLS\n:5223 Direct TLS\n:5269 S2S TLS\n:443/udp QUIC\n:5280 WebSocket\n:443/udp WebTransport"]
        OUT["아웃고잉 프록시\n(SRV / host-meta / POSH\n조회 + TLS 연결)"]
    end

    subgraph Prosody ["Prosody (localhost 전용)"]
        C2S[":15222 C2S"]
        S2S[":15269 S2S"]
        POUT[":15270 → 아웃고잉"]
    end

    C -->|"TLS / QUIC / WS"| IN
    RS -->|"S2S TLS"| IN
    IN -->|"일반 TCP\n+ PROXY 프로토콜 v1"| C2S
    IN -->|"일반 TCP\n+ PROXY 프로토콜 v1"| S2S
    POUT -->|"일반 TCP"| OUT
    OUT -->|"TLS (SRV 체인)"| RS
```

> **PROXY 프로토콜 v1**은 실제 클라이언트 IP를 Prosody에 전달하여 속도 제한과 로깅이 올바르게 동작하도록 합니다. TLS 키는 xmpp-proxy가 보유하며, Prosody는 localhost에서 평문으로 동작합니다.

---

## 빠른 설치

```bash
# crates.io에서 설치
cargo install xmpp-proxy

# 또는 릴리즈에서 정적 바이너리 다운로드
# https://github.com/moparisthebest/xmpp-proxy/releases
```

---

## 구성

```bash
mkdir /etc/xmpp-proxy/
cp xmpp-proxy.toml /etc/xmpp-proxy/
```

`/etc/xmpp-proxy/xmpp-proxy.toml`을 편집하세요 — 모든 옵션이 파일 내에 주석으로 설명되어 있습니다.

TLS 키와 인증서를 `/etc/xmpp-proxy/`에 배치하세요:

```
/etc/xmpp-proxy/le.key
/etc/xmpp-proxy/fullchain.cer
```

예제 systemd 유닛이 `xmpp-proxy.service`에 제공되며 최소 권한으로 설정되어 있습니다. 시작 전에 소유권을 설정하세요:

```bash
chown -Rv 'systemd-network:' /etc/xmpp-proxy/
```

```
사용법: xmpp-proxy [/path/to/xmpp-proxy.toml]
       (기본값: /etc/xmpp-proxy/xmpp-proxy.toml)
```

---

## Prosody 연동

### 리버스 프록시 + 아웃고잉 프록시

이 모드에서 Prosody는 TLS를 전혀 처리하지 않으며 xmpp-proxy가 모두 담당합니다. Prosody의 TLS 키를 `/etc/xmpp-proxy/le.key`로, 인증서를 `/etc/xmpp-proxy/fullchain.cer`로 이동하세요.

`/etc/prosody/prosody.cfg.lua`를 편집하세요:

```lua
-- modules_enabled에 추가 (업스트림 머지 전까지 포크 사용):
"net_proxy";  -- https://raw.githubusercontent.com/moparisthebest/xmpp-proxy/refs/heads/master/contrib/prosody-modules/mod_net_proxy.lua

-- localhost에서만 수신 대기
interfaces = { "127.0.0.1" }

-- 암호화 비활성화 (xmpp-proxy가 처리)
s2s_require_encryption = false
s2s_secure_auth = false
c2s_require_encryption = false
allow_unencrypted_plain_auth = true

-- xmpp-proxy 아웃고잉
proxy_out = { "127.0.0.1", 15270 }
proxy_secure = true

-- PROXY 프로토콜 포트 매핑
proxy_port_mappings = {
    [15222] = "c2s",
    [15269] = "s2s"
}

-- xmpp-proxy가 표준 포트 담당
c2s_ports = {}
legacy_ssl_ports = {}
s2s_ports = {15268}  -- 아웃고잉 S2S에 최소 하나 필요
```

### 리버스 프록시만

이 모드에서는 Prosody와 xmpp-proxy 모두 유효한 TLS 인증서가 필요합니다.

`/etc/prosody/prosody.cfg.lua`를 편집하세요:

```lua
-- modules_enabled에 추가:
"net_proxy";

-- 프록시 연결을 안전한 것으로 표시
proxy_secure_in = true

-- PROXY 프로토콜 포트 매핑
proxy_port_mappings = {
    [15222] = "c2s",
    [15269] = "s2s"
}

-- xmpp-proxy가 표준 포트 담당
c2s_ports = {}
legacy_ssl_ports = {}
s2s_ports = {15268}
```

---

## 빌드 기능

xmpp-proxy는 Cargo 기능 플래그로 빌드합니다. 필요한 것만 선택하세요.

**방향** (하나 이상 필수):

| 기능 | 설명 |
|------|------|
| `c2s-incoming` | 수신 클라이언트-서버 연결 수락 |
| `c2s-outgoing` | 아웃고잉 클라이언트-서버 연결 생성 |
| `s2s-incoming` | 수신 서버-서버 연결 수락 |
| `s2s-outgoing` | 아웃고잉 서버-서버 연결 생성 |

**프로토콜** (하나 이상 필수):

| 기능 | 설명 |
|------|------|
| `tls` | STARTTLS 및 Direct TLS |
| `quic` | QUIC (XEP-0467) |
| `websocket` | WebSocket (RFC 7395 / XEP-0468); 수신 TLS도 활성화 |
| `webtransport` | WebTransport — `quic` 필요 |

**CA 루트** (정확히 하나 선택, `c2s-incoming`만 사용 시 불필요):

| 기능 | 설명 |
|------|------|
| `tls-ca-roots-native` | OS에서 CA 인증서 로드 |
| `tls-ca-roots-bundled` | webpki-roots CA 인증서를 바이너리에 번들 |

**TLS 제공자** (정확히 하나 선택):

| 기능 | 설명 |
|------|------|
| `tls-ring` | ring (기본값) |
| `tls-aws-lc-rs` | AWS libcrypto |
| `tls-aws-lc-rs-fips` | FIPS 인증 AWS libcrypto |

**예시:**

```bash
# 리버스 프록시 — STARTTLS/TLS만
cargo build --release --no-default-features \
  --features c2s-incoming,s2s-incoming,tls,tls-ca-roots-native,tls-ring

# 리버스 프록시 — STARTTLS/TLS/QUIC
cargo build --release --no-default-features \
  --features c2s-incoming,s2s-incoming,tls,quic,tls-ca-roots-native,tls-ring

# 전체 빌드 (모든 프로토콜, 양방향)
cargo build --release
```

지원되는 모든 기능 조합이 컴파일되는지 확인하려면 `./check-all-features.sh`를 실행하세요.

---

## 개발

```bash
# 유닛 테스트
cargo test

# 네트워크 의존 테스트 (불안정할 수 있음)
cargo test --features net-test

# 통합 테스트 (rootless podman 필요)
cd integration && ./test.sh
```

푸시 전에 모든 테스트가 통과해야 합니다. podman 설정은 [Rootless Podman](https://wiki.archlinux.org/title/Podman#Rootless_Podman) 위키를 참조하세요.

변경 사항은 [GitHub](https://github.com/moparisthebest/xmpp-proxy) 또는 [code.moparisthebest.com](https://code.moparisthebest.com/moparisthebest/xmpp-proxy)에 PR로 제출하거나, 이메일, XMPP, fediverse, 전서구로 패치를 보내세요.

---

## 라이선스

GNU AGPLv3 — 자세한 내용은 [LICENSE.md](LICENSE.md)를 참조하세요.

afl-fuzz 시드를 제공한 [rxml](https://github.com/horazont/rxml)에 감사드립니다.

---

## 프로토콜 명세

| 명세 | 설명 | 사용 용도 |
|---|---|---|
| [RFC 6120](https://datatracker.ietf.org/doc/html/rfc6120) | XMPP Core | STARTTLS 협상 (§5), 스트림 프레이밍 |
| [RFC 7395](https://datatracker.ietf.org/doc/html/rfc7395) | XMPP Subprotocol for WebSocket | WebSocket C2S 전송 |
| [RFC 7711](https://datatracker.ietf.org/doc/html/rfc7711) | POSH | HTTPS를 통한 S2S 인증서 검증 |
| [RFC 7301](https://datatracker.ietf.org/doc/html/rfc7301) | TLS ALPN | `xmpp-client` / `xmpp-server` ALPN 토큰 |
| [RFC 6066](https://datatracker.ietf.org/doc/html/rfc6066) | TLS 확장 | SNI 기반 라우팅 |
| [RFC 6101](https://datatracker.ietf.org/doc/html/rfc6101) | SSL 3.0 | TLS 버전 금지 목록에서 참조 |
| [RFC 6176](https://datatracker.ietf.org/doc/html/rfc6176) | SSL 2.0 사용 금지 | TLS 버전 금지 목록에서 참조 |
| [RFC 9000](https://datatracker.ietf.org/doc/html/rfc9000) | QUIC Transport | QUIC 기능 |
| [RFC 9001](https://datatracker.ietf.org/doc/html/rfc9001) | TLS를 사용한 QUIC 보안 | QUIC 기능 |
| [RFC 9114](https://datatracker.ietf.org/doc/html/rfc9114) | HTTP/3 | QUIC 위의 WebTransport |
| [RFC 2782](https://datatracker.ietf.org/doc/html/rfc2782) | DNS SRV 레코드 | 아웃고잉 서버 탐색 |
| [XEP-0368](https://xmpp.org/extensions/xep-0368.html) | XMPP용 Direct TLS 연결 | Direct TLS (포트 5223) |
| [XEP-0156](https://xmpp.org/extensions/xep-0156.html) | 대체 XMPP 연결 방법 탐색 (host-meta) | 아웃고잉 연결 탐색 |
| [host-meta-2](https://xmpp.org/extensions/inbox/host-meta-2.html) | 대체 XMPP 연결 방법 탐색 (host-meta-2) | 아웃고잉 연결 탐색 |
| [XEP-0467](https://xmpp.org/extensions/xep-0467.html) | XMPP용 QUIC | QUIC 전송 |
| [XEP-0468](https://xmpp.org/extensions/xep-0468.html) | WebSocket S2S | WebSocket 서버 간 전송 |
| [HAProxy PROXY Protocol v1](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt) | PROXY 프로토콜 | Prosody로 실제 클라이언트 IP 전달 |
| [W3C WebTransport](https://www.w3.org/TR/webtransport/) | WebTransport API | WebTransport 전송 |

---

## 할 일

1. `.onion` 도메인 연결을 위한 완전한 Tor 통합
2. WebTransport XEP 작성
3. systemd 소켓 활성화 지원 문서화
4. 라이브러리로 사용하기 문서화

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
