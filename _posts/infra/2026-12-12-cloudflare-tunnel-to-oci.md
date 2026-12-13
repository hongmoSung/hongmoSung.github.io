---
title: "Cloudflare Tunnel에서 OCI 무료 VM으로 홈서버 진입점을 옮긴 이유"
date: 2026-12-12
categories:
  - infra
tags: ["OCI", "Network", "Tailscale", "Caddy", "Cloudflare"]
toc: true
toc_sticky: true
excerpt: "홈서버의 API는 그대로 두고 진입점을 Cloudflare Tunnel에서 도쿄 OCI로 옮겼다. 유선과 모바일에서 헬스 체크 API의 TTFB p95는 새로 연결할 때 34.5~39.6%, 기존 연결을 재사용할 때 17.7~28.1% 줄었다."
---

## 같은 코드인데 왜 운영에서만 느릴까?

사이드 프로젝트의 API를 집에 있는 Mac mini에 배포해 홈서버로 운영하고 있다. 외부에서 API에 접근할 수 있도록 [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/){: target="_blank" rel="noopener" }을 사용했다.

로컬에서는 API 응답이 빨랐다. 그런데 같은 코드를 배포하고 운영 주소로 호출하면 응답을 받기까지 **약 400ms**가 걸렸다.

데이터는 오히려 로컬에 훨씬 많았다. 로컬에서 부하 테스트를 하면서 데이터를 대량으로 쌓아 뒀기 때문이다. 데이터 양만으로는 운영에서만 응답이 느린 이유를 설명하기 어려웠다.

그래서 운영 주소로 `/actuator/health`도 호출해 봤다. 서버 상태를 확인하는 요청인데도 새로 연결하면 첫 바이트를 받기까지 수백 ms가 걸렸다.

클라이언트와 홈서버 사이에서 요청과 응답이 오가는 데 얼마나 걸리는지 궁금해졌다. ==홈서버의 앱과 DB는 건드리지 않고, 트래픽이 지나가는 구간만 바꾸면 얼마나 빨라질까?==

## Cloudflare Tunnel에서 요청은 어디를 거칠까?

클라이언트가 `https://api.example.com`을 호출할 때 요청 경로를 두 구간으로 나눠 봤다.

1. **클라이언트에서 Cloudflare 엣지까지**는 클라이언트가 연결한다. 프록시를 켜 둔 도메인을 조회하면 Cloudflare의 IP가 돌아온다. 클라이언트는 이 주소로 접속해 엣지와 TLS 연결을 맺는다.
2. **Cloudflare에서 홈서버까지**는 `cloudflared`가 미리 맺어 둔 터널을 이용한다. Cloudflare가 터널로 요청을 보내면 홈서버의 `cloudflared`가 `http://localhost:80`으로 넘긴다.

여기서 클라이언트가 TCP 연결을 마쳤다는 건 Cloudflare에 도달했다는 뜻이다. 집까지 요청이 갔다 오는 시간은 어디에 들어갈까? [curl의 시간 측정 항목](https://curl.se/docs/manpage.html#-w){: target="_blank" rel="noopener" }을 기준으로 새 HTTPS 연결에서 각 값이 기록되는 시점을 정리했다.

| 측정 항목 | 측정 종료 시점 |
| --- | --- |
| DNS (`time_namelookup`) | 호스트 이름을 IP 주소로 해석한 시점 |
| TCP (`time_connect`) | TCP 연결을 맺은 시점 |
| TLS (`time_appconnect`) | TLS 협상을 마친 시점 |
| TTFB (`time_starttransfer`) | 응답의 첫 바이트를 받은 시점 |
| 전체 요청 시간 (`time_total`) | 응답을 끝까지 받은 시점 |

이 값들은 모두 **요청 시작부터 잰 누적 시간**이다. 새 연결에서는 엣지까지 여러 번 왕복해야 TCP 연결과 TLS 협상을 마칠 수 있다. 엣지까지의 왕복 시간이 길면 API 요청을 보내기 전부터 그 영향을 받는다. 연결을 재사용해도 엣지를 거쳐 집까지 요청을 보내고 응답을 기다리는 시간은 TTFB(Time To First Byte)에 포함된다.

## Wi-Fi에서 보낸 요청이 로스앤젤레스로 갔다

홈서버까지 가지 않고 Cloudflare까지만 요청을 보내 보면 어떨까? Cloudflare가 직접 응답하는 [`/cdn-cgi/trace`](https://developers.cloudflare.com/fundamentals/reference/cdn-cgi-endpoint/){: target="_blank" rel="noopener" }에서 `colo` 값을 보면 요청을 처리한 데이터센터를 알 수 있다.

처음 지연 원인을 찾을 때 Wi-Fi에 연결한 상태에서 운영 API 도메인의 `/cdn-cgi/trace`를 호출해 봤다. 응답에 찍힌 값은 **`colo=LAX`(미국 로스앤젤레스)**였다. 새 연결로 호출했을 때 응답을 받기까지 약 **450ms**가 걸렸다. 홈서버까지 요청을 보내지 않아도 이미 수백 ms가 걸린 셈이다.

같은 네트워크에서도 [요청마다 다른 Cloudflare 데이터센터에 연결될 수 있다](https://developers.cloudflare.com/support/troubleshooting/general-troubleshooting/geographic-traffic-routing/){: target="_blank" rel="noopener" }. 그렇다면 클라이언트가 접속할 위치를 직접 정하면 응답 시간이 줄어들까?

## 월 0원으로 가능한 대안은 무엇일까?

월 추가 비용을 0원으로 유지하고 집 공유기에도 포트를 열지 않는 게 조건이었다.

| 대안 | 고려한 점 |
| --- | --- |
| Cloudflare Tunnel 유지 | 클라이언트가 접속할 엣지를 서울(ICN)로 고정하고 싶었다. 하지만 Cloudflare는 Anycast로 트래픽을 분산하기 때문에 도메인별로 특정 데이터센터를 지정할 수 없었다. |
| 홈서버 직접 공개 | 집의 공인 IP가 노출되고 DDoS 공격을 받으면 집에서 쓰는 인터넷까지 영향을 받을 수 있어 제외했다. |
| 무료 VM으로 연결 | 집의 포트를 열지 않고 접속 지점을 바꿀 수 있다. 대신 VM과 집 사이의 연결을 직접 관리해야 한다. |

당시 알아본 곳 중 한국 리전에서 무료 VM을 제공하는 곳은 OCI뿐이었다. [OCI의 Always Free VM](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm){: target="_blank" rel="noopener" }은 가입할 때 정한 홈 리전에서만 만들 수 있다. 당시 한국 리전에는 무료 VM 물량이 없어 가까운 도쿄를 홈 리전으로 선택했다.

## 도쿄 OCI를 거쳐 홈서버에 연결하기

클라이언트가 호출하는 주소는 `api.example.com` 그대로다. 전환 전에는 Cloudflare가 HTTPS 요청을 받아 터널로 홈서버에 전달했다. 전환 후에는 도쿄 OCI의 Caddy가 요청을 받아 Tailscale을 통해 홈서버에 전달한다.

<figure class="oci-diagram">
  <a href="/assets/images/infra/oci-api-routes.svg" target="_blank" rel="noopener">
    <img src="/assets/images/infra/oci-api-routes.svg" width="900" height="550" alt="클라이언트는 Cloudflare DNS에서 api.example.com을 조회한다. TLS 종료 지점은 Cloudflare 프록시에서 도쿄 OCI의 Caddy로 바뀌었다. 홈서버까지 요청을 전달하는 경로는 Cloudflare Tunnel에서 Tailscale(WireGuard)로 바뀌었다.">
  </a>
  <figcaption>주황색은 전환 전, 파란색은 전환 후의 경로다. 점선은 DNS 조회를, 실선은 홈서버로 향하는 API 요청을 나타낸다.</figcaption>
</figure>

이 구조를 만들기 위해 DNS, Caddy, Tailscale 세 가지를 설정했다.

Cloudflare DNS에서 프록시를 끄고 도메인이 도쿄 VM의 고정 공인 IP를 가리키도록 설정하면 클라이언트가 VM에 직접 접속한다.

VM에는 리버스 프록시로 **Caddy**를 설치했다. HTTPS 인증서를 자동으로 발급·갱신하고, 클라이언트의 요청을 홈서버로 전달하기 위해서다.

집 공유기에 포트를 열지 않고도 VM에서 홈서버에 접속할 수 있도록 두 장비를 **Tailscale**로 연결했다.

실제 Caddy 설정에서 요청을 전달하는 부분만 간추리면 다음과 같다.

```conf
api.example.com {
    reverse_proxy http://100.64.x.x:18080
}
```

`100.64.x.x`는 홈서버의 Tailscale IP이고, `18080`은 홈서버가 도쿄 VM에서 보낸 HTTP 요청을 받는 포트다. 기존에는 홈서버에서 실행 중인 `cloudflared`가 `localhost:80`으로 요청을 넘겼다.

클라이언트와 Caddy 사이에서는 HTTPS를 사용하고, Caddy가 홈서버로 전달하는 HTTP 트래픽은 Tailscale이 WireGuard로 암호화한다.

<figure class="oci-diagram">
  <a href="/assets/images/infra/oci-caddy-tailscale.svg" target="_blank" rel="noopener">
    <img src="/assets/images/infra/oci-caddy-tailscale.svg" width="900" height="510" alt="클라이언트는 프록시가 꺼진 Cloudflare DNS에서 도쿄 VM의 고정 공인 IP를 받아 Caddy에 직접 HTTPS 요청을 보낸다. Caddy는 인증서를 자동으로 발급·갱신하고 홈서버에 HTTP로 요청을 전달한다. Tailscale이 이 구간을 WireGuard로 암호화하며 집 공유기에는 포트를 열지 않는다.">
  </a>
  <figcaption>클라이언트는 도쿄 VM의 공인 IP로 접속하고, Caddy는 홈서버의 Tailscale IP로 요청을 전달한다.</figcaption>
</figure>

### 도쿄 VM의 접근 범위 제한

Tailscale의 [초기 정책](https://tailscale.com/docs/reference/examples/grants#allow-all){: target="_blank" rel="noopener" }은 같은 네트워크에 등록한 기기 간의 모든 연결을 허용한다. 도쿄 VM에서 Caddy가 요청을 전달하는 데 필요한 건 홈서버의 TCP `18080` 포트 하나다.

예를 들어 도쿄 VM과 홈서버의 Tailscale IP가 각각 `100.64.0.10`, `100.64.0.20`이라면 다음과 같이 접근 범위를 제한할 수 있다.

```json
{
  "grants": [
    {
      "src": ["100.64.0.10"],
      "dst": ["100.64.0.20"],
      "ip": ["tcp:18080"]
    }
  ]
}
```

Tailscale은 [한 연결에 적용되는 모든 규칙의 권한을 합친다](https://tailscale.com/docs/features/access-control/grants/grants-explained){: target="_blank" rel="noopener" }. 기존의 전체 허용 규칙을 남겨 두고 위 규칙만 추가하면 다른 포트로의 연결도 여전히 허용된다. 관리용 접속 등 필요한 권한은 별도 규칙으로 지정하고, 도쿄 VM에 더 넓은 권한을 주는 규칙은 제거해야 한다.

### 도쿄 VM과 홈서버의 연결 확인

두 장비를 Tailscale에 등록했다고 해서 처음부터 직접 연결되는 것은 아니다. 중계 서버(DERP)를 거치면 응답 시간에도 영향을 줄 수 있어 처음 구성할 때 도쿄 VM에서 연결 상태를 확인했다.

```bash
tailscale ping 100.64.x.x
```

처음 세 번은 도쿄의 중계 서버를 거쳤고, 네 번째 응답부터 두 장비가 직접 연결됐다.

이어서 도쿄 VM에서 홈서버의 Tailscale IP로 직접 요청을 보내 API에 도달하는지 확인했다. IP로 요청하면 `curl`은 기본적으로 `Host` 헤더에 IP와 포트를 넣는다. 운영 주소로 호출할 때와 같은 호스트 이름을 전달하려고 `Host` 헤더에 `api.example.com`을 지정했다.

```bash
curl -i -H 'Host: api.example.com' \
  http://100.64.x.x:18080/actuator/health
```

`200 OK`가 돌아왔다. 성능을 측정할 때도 두 장비가 직접 연결된 상태인지 확인했다.

## 여러 네트워크 환경에서 얼마나 빨라졌을까?

운영 DNS를 바꾸기 전에 서비스에 영향을 주지 않고 두 경로의 응답 시간을 비교하고 싶었다.

그래서 운영 도메인은 Cloudflare Tunnel에 연결해 두고, 도쿄 VM을 가리키는 시험용 도메인을 따로 준비했다.

| 도메인 | 요청 경로 |
| --- | --- |
| `api.example.com` | Cloudflare Tunnel → 홈서버 |
| `api-edge.example.com` | 도쿄 OCI → Tailscale → 홈서버 |

시험용 도메인에서는 Caddy가 `/actuator/health` 요청만 전달하고 나머지 요청에는 404를 반환하도록 했다.

두 주소 모두 홈서버의 같은 헬스 체크 API를 호출한다. 덕분에 애플리케이션과 DB는 그대로 두고 요청 경로에 따른 응답 시간 차이를 비교할 수 있었다.

앞서 `colo=LAX`가 찍힌 건 `/cdn-cgi/trace` 요청이었다. 이번에 측정한 헬스 체크 요청도 로스앤젤레스를 거쳤는지는 알 수 없다. 따라서 두 경로의 TTFB 차이를 특정 데이터센터의 영향으로 단정할 수는 없다.

Wi-Fi, 유선, 모바일에서 `curl`로 두 경로의 TTFB를 각각 **새 연결로 30회, 기존 연결을 재사용해 30회** 측정했다. 응답이 느린 경우도 비교하려고 측정값을 작은 순서로 정렬했을 때 95% 지점에 있는 값(p95)을 봤다. 조건별로 30회씩 측정했기 때문에 느린 응답 한두 건만으로도 p95가 크게 달라질 수 있다.

표의 TTFB p95는 **Cloudflare Tunnel → 도쿄 OCI** 순서이며, 단위는 ms다.

| 측정 환경 | 새 연결 | 연결 재사용 |
| --- | ---: | ---: |
| 개발 Mac Wi-Fi | 334.6 → 194.4 | 141.7 → 81.3 |
| LG U+ 유선 | 290.3 → 175.4 | 112.5 → 80.9 |
| LG U+ 모바일 | 442.5 → 289.8 | 147.9 → 121.7 |

유선에서는 두 경로 모두 공개 DNS와 인증서를 사용했고, 모바일에서는 아이폰 핫스팟에 연결해 두 경로 모두 IPv4로 측정했다.

Wi-Fi에서는 도쿄 경로에만 `curl --resolve`로 IP를 지정해 DNS 조회를 생략하고 Caddy 내부 CA로 인증서를 검증했다. 따라서 Wi-Fi의 새 연결에서 나타난 개선 폭에는 DNS 조회를 생략한 영향도 포함될 수 있다.

Cloudflare Tunnel을 기준으로 도쿄 OCI를 거쳤을 때 TTFB p95가 얼마나 줄었는지 계산했다.

| 측정 환경 | 새 연결 개선율 | 연결 재사용 개선율 |
| --- | ---: | ---: |
| Wi-Fi (참고) | 41.9% | 42.6% |
| 유선 | 39.6% | 28.1% |
| 모바일 | 34.5% | 17.7% |

새 연결과 연결 재사용을 같은 기준으로 비교하려고 두 경우 모두 Wi-Fi 결과는 참고로만 남겼다. **유선과 모바일에서** TTFB p95는 새로 연결할 때 **34.5~39.6%**, 기존 연결을 재사용할 때 **17.7~28.1%** 줄었다.

## 운영 도메인을 도쿄 OCI로 전환했다

유선과 모바일에서는 기존 연결을 재사용할 때도 헬스 체크 API의 TTFB p95가 줄었다. 이 결과를 확인한 뒤 운영 도메인도 도쿄 OCI의 고정 공인 IP를 가리키도록 변경했다.

대신 직접 관리해야 할 부분이 늘었다. 도쿄 VM에 장애가 발생하면 홈서버가 정상이어도 외부에서 API에 접근할 수 없다. Cloudflare 프록시를 끄면서 기존에 사용하던 Cloudflare의 프록시 보호 기능도 적용되지 않는다.

인터넷에 공개한 도쿄 VM이 침해되면 공격자가 그 VM에 허용된 범위에서 홈서버에 접근할 수 있다. Tailscale에서 VM의 접근 범위를 제한해야 하는 이유다.

홈서버의 앱과 DB는 그대로 두고 요청 경로만 바꿨다. 처음 세운 두 가지 조건도 지켰다. 월 추가 비용은 0원이었고 집 공유기에 포트도 열지 않았다.
