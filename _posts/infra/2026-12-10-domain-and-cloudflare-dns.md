---
title: "Cafe24 도메인 구매부터 Cloudflare DNS 위임과 레코드 설계까지"
date: 2026-12-10
categories:
  - infra
tags: ["DNS", "Cloudflare", "Cafe24", "Network"]
toc: true
toc_sticky: true
excerpt: "Cafe24에서 구매한 도메인을 Cloudflare 네임서버로 위임하는 원리와, A·AAAA·CNAME·TTL·192.0.2.1 레코드 설계 이유를 정리한다."
---

> 이 글은 사이드 프로젝트에서 **Cafe24 도메인 구매 → Cloudflare DNS 위임 및 레코드 설계**까지 구성한 내용을 정리하는 글이다. 본문의 도메인·IP·리소스 이름은 예시 값으로 마스킹했다.

## 도메인 구매와 DNS 관리는 왜 별개일까?

처음 도메인을 연결할 때 가장 헷갈리는 지점은 "Cafe24에서 도메인을 샀는데, 왜 DNS 설정은 Cloudflare에서 할 수 있는가?"다. 이 구조가 가능한 이유는 ==도메인 소유권 등록, 최상위 도메인(TLD) 안내, 실제 DNS 레코드 응답을 서로 다른 주체가 나누어 맡고 있기 때문==이다.

먼저 도메인 끝자리(`.com`, `.net`, `.kr` 등)를 **TLD(Top-Level Domain, 최상위 도메인)**라고 부른다. 각 TLD는 Cafe24나 Cloudflare 같은 개별 서비스 회사가 아니라, 국제인터넷주소관리기구(ICANN)의 위임을 받은 **레지스트리(Registry)**라는 운영 기관이 직접 운영하고 관리한다.

- **`.com`, `.net`** → **Verisign(베리사인)**
- **`.kr`** → **KISA(한국인터넷진흥원)**
- **`.dev`, `.app`** → **Google Registry**

우리가 `.com` 도메인을 사용한다는 것은 결국 Verisign이 관리하는 `.com` 원장에 도메인을 등록한다는 뜻이다. 다만 일반 사용자가 Verisign에서 직접 도메인을 결제할 수는 없으므로, 대신 판매와 등록을 대행해 주는 **Registrar(등록 대행자)**를 거친다. Cafe24가 바로 이 역할이다.

여기서 중요한 점은 Verisign이 운영하는 `.com` TLD 네임서버가 ==실제 서버의 IP 주소까지는 알지 못한다==는 것이다. `.com` TLD 네임서버는 `.com`으로 끝나는 모든 도메인에 대해 **"이 도메인의 DNS를 어느 네임서버가 담당하는지(NS 레코드)"**라는 안내 목록만 보관한다. 실제 `api.example.com`이나 `app.example.com`의 IP 주소(정답)는 따로 지정된 **Authoritative Name Server(권한 있는 네임서버)**가 보관하고 응답한다.

정리하면 세 주체의 역할은 다음과 같이 깔끔하게 분리된다.

- **Registry (Verisign 등)**: `.com` 도메인 원장과 **`.com` TLD 네임서버**를 직접 운영·관리하며, 도메인별 담당 NS 목록만 안내한다.
- **Registrar (Cafe24)**: 도메인 소유권 구매·갱신을 대행하고, 사용자가 지정한 네임서버(NS)를 Registry에 등록한다.
- **Authoritative Name Server (Cloudflare)**: `app.example.com`, `api.example.com` 같은 실제 DNS 레코드(A, AAAA, CNAME 등)를 보관하고 최종 질의에 응답한다.

이 분리 덕분에 도메인은 Cafe24에서 구매·갱신하더라도, 관리자 페이지에서 네임서버만 Cloudflare 주소(예: `alice.ns.cloudflare.com`, `bob.ns.cloudflare.com`)로 변경하면 Cafe24가 Verisign의 `.com` TLD 네임서버 안내 목록을 Cloudflare로 업데이트한다. ==그 순간부터 도메인의 DNS 관리 권한은 Cloudflare로 넘어간다.==

<figure>
  <a href="/assets/images/infra/dns-delegation.png" target="_blank" rel="noopener">
    <picture><img src="/assets/images/infra/dns-delegation.png" width="1600" height="760" alt="Cafe24(Registrar)에서 네임서버 변경을 등록하면 Verisign이 운영하는 .com TLD 네임서버가 example.com의 담당 NS로 Cloudflare를 안내하고, Cloudflare(Authoritative DNS)가 실제 DNS 레코드에 응답하는 위임 구조도"></picture>
  </a>
  <figcaption>Cafe24에서 네임서버를 변경하면 레지스트리(Verisign)가 운영하는 <code>.com</code> TLD 네임서버의 담당 NS 목록이 Cloudflare로 바뀌며 DNS 응답 권한이 위임된다.</figcaption>
</figure>

Cloudflare에서는 이처럼 네임서버 위임이 완료돼 Cloudflare가 도메인의 Authoritative DNS 역할을 맡는 구성을 **전체 설정(Full Setup)**이라고 부른다. [Cloudflare Full Setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/){: target="_blank" rel="noopener" }

네임서버를 바꾼 직후 바로 반영되지 않는 이유는 ==전 세계의 Recursive Resolver가 이전 NS 레코드를 기존 TTL 동안 캐시에 보관하고 있기 때문==이다. 캐시가 만료되면서 점진적으로 새 네임서버를 바라보게 된다.

## 브라우저가 도메인을 IP로 바꾸는 과정

사용자가 브라우저에 `api.example.com`을 입력하면, 클라이언트와 DNS 계층은 아래 순서로 응답을 찾는다.

<figure>
  <a href="/assets/images/infra/dns-resolution-flow.png" target="_blank" rel="noopener">
    <picture><img src="/assets/images/infra/dns-resolution-flow.png" width="1600" height="900" alt="브라우저가 api.example.com을 질의하면 Recursive Resolver가 Root DNS, .com TLD 네임서버, Cloudflare Authoritative DNS를 순서대로 조회해 최종 IP 203.0.113.10을 반환하고 TTL 60초 동안 캐싱하는 흐름도"></picture>
  </a>
  <figcaption>캐시가 비어 있을 때 Recursive Resolver가 Root → <code>.com</code> TLD → Cloudflare 순으로 조회해 최종 IP를 반환하고 TTL 동안 캐싱하는 흐름</figcaption>
</figure>

브라우저는 매번 Root부터 조회하지 않고, ==브라우저·OS 캐시와 Recursive Resolver에 캐시된 결과를 우선 사용==한다(통신사 DNS, `1.1.1.1`, `8.8.8.8` 등). 캐시가 비어 있거나 TTL이 만료됐을 때만 위 계층 조회를 다시 수행한다.

## DNS 레코드란 무엇이고 왜 필요할까?

앞 단계까지 마친 상태는 **"이 도메인의 질문은 Cloudflare에 물어봐라"**라는 위임만 끝난 상태다. 정작 브라우저가 `app.example.com`이나 `api.example.com`을 조회했을 때 어느 서버로 연결해야 하는지 알려줄 매핑 정보가 없으면 접속할 수 없다.

**DNS 레코드**는 Authoritative DNS(Cloudflare)에 등록하는 **==도메인별 연결 규칙(주소록 항목)==**이다. 하나의 도메인 아래에서도 프론트엔드, API 서버, 미디어 저장소, 내부 관리 도구는 서로 다른 서버나 서비스에서 동작하는 경우가 많기 때문에, 서브도메인마다 목적에 맞는 형식(Type)의 레코드를 등록해 트래픽을 각 서버로 연결한다.

### 먼저 알아둘 핵심 레코드 타입과 TTL

실제 프로젝트 레코드 표를 보기 전에, 표준 DNS 레코드 타입과 TTL의 의미부터 짚고 넘어가자.

- **`A` / `AAAA`**: 도메인을 서버의 IP 주소에 직접 매핑한다. **`A`**는 32비트 **IPv4**, **`AAAA`**는 128비트 **IPv6** 주소용이다. 같은 호스트명에 둘을 함께 등록하면 IPv6 지원 환경(모바일 망 등)에서는 IPv6로, 그 외 환경에서는 IPv4로 자동 연결되는 **듀얼 스택(Dual-Stack)** 구성이 된다.
- **`CNAME` (Canonical Name)**: 도메인을 IP가 아니라 **다른 도메인 이름**에 연결하는 별칭 레코드다. 참고로 표준 DNS 명세([RFC 1034](https://datatracker.ietf.org/doc/html/rfc1034){: target="_blank" rel="noopener" })는 `example.com` 같은 ==루트(Zone Apex) 도메인에 CNAME을 두는 것을 금지==한다(`NS`, `SOA` 레코드와 공존할 수 없기 때문).
- **`TTL` (Time To Live)**: Recursive Resolver가 DNS 응답을 캐시에 보관할 수 있는 시간(초)이다. 짧게 잡으면 IP 변경이나 장애 우회 시 빠르게 반영되지만 리졸버가 자주 재조회하게 되고, 길게 잡으면 캐시 효율이 높아지는 대신 변경 반영이 늦어진다.
- **메일 관련 레코드 (`MX`, `SPF`, `DKIM`, `DMARC`)**: 도메인 주소(`user@example.com`)로 메일을 받으려면 메일 서버를 지정하는 `MX` 레코드가, 발신자 위조(스푸핑)를 막으려면 `TXT` 기반의 `SPF`·`DKIM`·`DMARC` 레코드가 필요하다. 메일을 쓰지 않는 도메인이라면 `v=spf1 -all` 같은 차단 정책으로 도메인 사칭을 예방할 수 있다.

## 실제 프로젝트 DNS 레코드 설계

실제 Cloudflare에 등록한 핵심 서비스 레코드를 보기 전에, 표에 등장하는 두 컬럼의 의미만 먼저 짚고 넘어가자.

- **`콘텐츠(Content)`**: 해당 도메인(`이름`)을 조회했을 때 연결할 **목적지 값(RDATA)**이다. `A`·`AAAA`에는 서버의 IPv4·IPv6 주소가, `CNAME`에는 대신 참조할 다른 도메인(예: `api-edge.example.com`이나 Cloudflare Pages가 자동 발급하는 `*.pages.dev` 주소)이 들어간다.
- **`프록시 상태` (`프록싱됨` vs `DNS 전용`)**: 표준 DNS 규격이 아니라 **Cloudflare 고유의 설정**으로, 트래픽이 Cloudflare를 거쳐 갈지 말지를 결정한다.
  - **`DNS 전용`**: Cloudflare가 순수한 DNS 역할만 수행한다. 클라이언트는 `콘텐츠`에 적힌 **==원본 IP를 그대로 받아 서버에 직접 연결==**한다.
  - **`프록싱됨`**: Cloudflare가 앞단 리버스 프록시 역할까지 맡는다. 클라이언트는 원본 IP 대신 **==Cloudflare Edge IP를 돌려받으며, HTTP/HTTPS 요청이 Cloudflare Edge를 거쳐 처리==**된다.

이제 사이드 프로젝트의 핵심 서비스 레코드를 마스킹해 정리하면 다음과 같다.

| 이름 | 형식 | 콘텐츠 | 프록시 상태 | TTL | 역할 |
| --- | --- | --- | --- | --- | --- |
| `example.com` | `A` | `192.0.2.1` | 프록싱됨 | 자동 | 루트 도메인 리다이렉트용 더미 IP |
| `api-edge.example.com` | `A` | `203.0.113.10` | DNS 전용 | 1분 | 공인 IPv4 |
| `api-edge.example.com` | `AAAA` | `2001:db8::1` | DNS 전용 | 1분 | 공인 IPv6 |
| `api.example.com` | `CNAME` | `api-edge.example.com` | DNS 전용 | 1분 | 서비스 API 별칭(간접 참조) |
| `app.example.com` | `CNAME` | `example-app.pages.dev` | 프록싱됨 | 자동 | 메인 프론트엔드 (Pages) |

표에서 특히 눈에 띄는 세 가지 설계 포인트를 짚어 보면 다음과 같다.

### 1. `api`를 바로 IP에 묶지 않고 `api-edge` CNAME + `1분` TTL로 분리한 이유

`api.example.com`에 IP를 직접 넣지 않고 `api-edge.example.com`을 가리키게 두면, 추후 API 진입점 VM을 교체하거나 IPv4/IPv6를 변경할 때 실제 인프라 레코드(`api-edge`)만 수정하면 된다. 서비스 주소(`api`)와 인프라 주소(`api-edge`)의 ==역할을 분리해 둔 간접 참조 구조==다.

또한 `api`와 `api-edge`는 `DNS 전용`으로 원본 IP가 클라이언트에 직접 노출되기 때문에 TTL을 **`1분(60초)`**으로 짧게 설정했다. Edge VM IP를 교체하거나 장애 우회(Failover)가 필요할 때 ==TTL 기준 1분 안에 새 IP가 반영==되도록 하기 위함이다. 반대로 `프록싱됨` 레코드는 클라이언트가 어차피 Cloudflare Edge IP로 접속하고 원본 변경은 Edge 내부에서 즉시 반영되므로 `자동` TTL을 그대로 둔다.

### 2. 루트 도메인에 `192.0.2.1`을 넣은 이유

표에서 가장 의아해 보이는 값이 `example.com`의 `A 192.0.2.1`이다. `192.0.2.0/24`는 [RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737){: target="_blank" rel="noopener" }에서 문서화 및 예제 전용(`TEST-NET-1`)으로 예약해 둔 IP 대역으로, 인터넷상에서 실제 서버로 라우팅되지 않는 더미 주소다.

이 패턴을 쓰는 이유는 **Cloudflare Redirect Rule**이 동작하기 위한 전제 조건 때문이다. [Cloudflare Single Redirects](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/){: target="_blank" rel="noopener" }

1. `example.com`으로 접속하면 별도의 원본 서버 없이 `https://app.example.com/`으로 리다이렉트하고 싶다.
2. 브라우저는 먼저 DNS를 조회하기 때문에 `example.com` 레코드가 아예 없으면 ==조회 단계에서 IP를 찾지 못해(NODATA) 접속 자체가 실패==하고, 레코드의 프록시 상태가 **`프록싱됨`**이어야 요청이 Cloudflare Edge로 전달되어 Redirect Rule이 실행된다.
3. 실제 원본 서버가 없으므로 라우팅되지 않는 안전한 예약 IP인 `192.0.2.1`을 플레이스홀더로 두고 `프록싱됨`으로 설정한다.
4. 요청이 들어오면 ==Cloudflare Edge가 192.0.2.1로 연결하기 전에 가로채서 바로 301 리다이렉트 응답을 반환==한다.

### 3. `www.example.com`이 따로 없는 이유

DNS에서 `www`는 루트 도메인(`example.com`)과 자동으로 묶이지 않는 별도의 서브도메인이다. 현재 프로젝트는 `app.example.com`을 진입점으로 쓰기 때문에 `www` 레코드를 두지 않았고, 만약 `www.example.com` 접속도 함께 받으려면 `www` 레코드(예: `A 192.0.2.1` 프록싱됨)와 리다이렉트 규칙을 별도로 추가하면 된다.

## 명령어로 확인하기

실제 설정이 의도대로 동작하는지는 `dig`와 `curl`로 바로 검증할 수 있다. (아래 출력의 도메인·IP·네임서버는 마스킹한 예시다.)

### 1. 네임서버 위임 확인 (`NS`)

```bash
dig +short NS example.com
```

```text
alice.ns.cloudflare.com.
bob.ns.cloudflare.com.
```

Cafe24에서 변경한 Cloudflare 네임서버 두 개가 응답으로 돌아온다.

### 2. `api`의 CNAME 체인과 1분 TTL 확인 (`A`, `AAAA`)

```bash
dig +noall +answer api.example.com A
dig +noall +answer api.example.com AAAA
```

```text
api.example.com.        60  IN  CNAME  api-edge.example.com.
api-edge.example.com.   60  IN  A      203.0.113.10

api.example.com.        60  IN  CNAME  api-edge.example.com.
api-edge.example.com.   60  IN  AAAA   2001:db8::1
```

`api.example.com`이 `api-edge.example.com`을 거쳐 최종 IPv4/IPv6로 해석되고, 두 번째 컬럼의 TTL이 `60`(1분)으로 내려오는 것을 확인할 수 있다.

### 3. 루트 도메인 `192.0.2.1`과 리다이렉트 확인

```bash
dig +short A example.com
```

```text
198.51.100.10
198.51.100.20
```

DNS 레코드에 입력한 `192.0.2.1`이 아니라 Cloudflare Edge의 Anycast IP가 반환된다. 이어서 HTTPS 응답 헤더를 확인하면 Cloudflare Edge가 직접 `301` 리다이렉트를 돌려주는 것을 볼 수 있다.

```bash
curl -I https://example.com
```

```http
HTTP/2 301
location: https://app.example.com/
server: cloudflare
```
