# B3-1 클라우드 웹 서비스 인프라 (AWS)

AWS 서울 리전에 VPC를 직접 만들고, EC2(Ubuntu + Nginx)를 올려 외부에서 접속할 수 있는 웹 서비스를 구성한다.
보안 그룹은 필요한 포트만 열고, IAM 사용자는 EC2/VPC 작업에 필요한 권한만 갖는다.

> 2026-11-28 동료 평가를 통과한 뒤 이 과제로 만든 AWS 리소스(EC2·EBS·보안 그룹·키 페어·VPC·서브넷·라우팅 테이블·인터넷 게이트웨이·IAM 사용자와 정책)를 모두 지웠다. 그래서 아래 주소는 지금 열리지 않는다. 지운 과정과 증빙(모든 리전 요약, 11월 청구 USD 0.00)은 [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md) §3 에 있다.

## 아키텍처

![B3-1 아키텍처](docs/architecture.png)

- 요청(①): 브라우저 → 인터넷 게이트웨이 → 퍼블릭 서브넷 → 보안 그룹(80·443) → EC2 의 Nginx → 컨테이너 `127.0.0.1:4801`. 응답은 보안 그룹이 연결 상태를 기억해 같은 길로 나간다
- 관리(②): 맥 → 인터넷 게이트웨이 → 보안 그룹(22, 내 네트워크 `/26`) → EC2
- 서버가 밖으로(③): LH 수집·apt·Docker Hub·Let's Encrypt 는 아웃바운드 80·443 과 라우팅 `0.0.0.0/0 → b3-1-igw` 로 나간다
- 원본은 `docs/architecture.html`(SVG). 고친 뒤 Chrome 헤드리스로 다시 만든다: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=2 --window-size=1600,1000 --virtual-time-budget=6000 --screenshot=docs/architecture.png docs/architecture.html`

## 외부 접속 검증

- 방식: **B** — `GET http://<퍼블릭IP>/health` 호출이 200과 `OK`를 반환
- 접속 정보: `http://13.124.254.235/health` (EC2 `b3-1-web` i-05fa5f4c3b4581c90, 2026-11-12. 인스턴스를 중지했다 켜면 공인 IP 가 바뀐다)
- 결과 스크린샷: `docs/screenshots/08-external-health.png` (맥에서 `curl -i http://13.124.254.235/health` → `HTTP/1.1 200 OK`, 본문 `OK`), `docs/screenshots/09-lh-http.png` (브라우저로 연 `http://13.124.254.235/` LH 매물 지도), 인스턴스 안 점검 `docs/screenshots/07-instance-checks.png` (2026-11-12)
- 웹 화면: LH 전세임대 매물 지도 서비스판(2026-10-26 결정, ~/Documents/project/lh_finder). Docker 컨테이너로 실행하고 Nginx 가 앞에서 받는다(setup-guide 5-1). 캡스톤 "방 미리보기"(A안)는 쓰지 않는다
- HTTPS 주소(보너스 1): `https://codyssey.duckdns.org` (`/health` 200, 2026-11-12)

## 보너스

### 보너스 1 — HTTPS

- 도메인: `codyssey.duckdns.org` (DuckDNS, 2026-11-12 사용자가 새로 만듦) → EC2 퍼블릭 IP `13.124.254.235`. 기존 `momin-myu.duckdns.org` 아래 이름은 와일드카드라 전부 오라클 서버를 가리켜 쓸 수 없었다
- 인증서: Let's Encrypt (`certbot --nginx --no-redirect`). http → https 리디렉션은 켜지 않는다(`http://<퍼블릭IP>/health` 200 유지)
- 결과 스크린샷: `docs/screenshots/10-lh-https.png`(https 로 연 LH 지도), `docs/screenshots/10b-lh-https-cert.png`(인증서 검증: 발급 Let's Encrypt, 만료 2027-02-10, `SSL certificate verify ok`, https `/health` 200, http `/health` 200·리디렉션 없음)
- 보안 그룹에 인바운드 HTTPS 443 ← 0.0.0.0/0 추가(설명 `HTTPS for bonus 1`). 인증서 자동 갱신은 `certbot.timer`(하루 두 번)가 하고, `sudo certbot renew --dry-run` 갱신 시험이 성공했다(2026-11-12)

### 보너스 2 — Docker 컨테이너로 웹 서비스 배포

- 이미지: `lh-finder:latest` — `lh_finder/Dockerfile` 로 EC2 에서 빌드. 기반 `python:3.12-slim`, 코드만 넣고 데이터·설정은 밖에서 붙인다
- 실행 방식:

  ```bash
  docker run -d --name lh-finder --restart unless-stopped \
    -p 127.0.0.1:4801:4801 \
    -v /srv/lh-finder/data:/app/data \
    -v /srv/lh-finder/config.json:/app/config.json:ro \
    --memory 600m lh-finder:latest
  ```

  설치·실행은 `lh_finder/deploy/install.sh` 가 한다(setup-guide 5-1)
- 포트 매핑: 호스트 `127.0.0.1:4801` → 컨테이너 `4801`. 외부 요청은 Nginx(80·443)가 받아 넘긴다. 4801 은 밖에서 안 보인다(보안 그룹에도 없음)
- 검증: 인스턴스 안 `curl -I http://localhost` → 200, 외부 `curl -i http://<퍼블릭IP>/health` → 200 `OK`
- 결과 스크린샷: `docs/screenshots/11-docker-ps.png`(컨테이너 `lh-finder` Up·healthy, `127.0.0.1:4801->4801/tcp`), `docs/screenshots/12-docker-external.png`(외부 → Nginx → 컨테이너, `/health` 200) (2026-11-12)

## 제출물

| 제출물 | 위치 | 상태 |
|---|---|---|
| 아키텍처 다이어그램 | `docs/architecture.png` (원본 `docs/architecture.html`) | 완료 (2026-11-12) |
| 외부 접속 증빙 | 이 README + `docs/screenshots/` 07·08·09 (HTTPS 10·10b, Docker 11·12) | 완료 (2026-11-12) |
| 트러블슈팅 보고서 | `docs/troubleshooting.md` | 사례 2건 (2026-11-12) |
| 리소스 정리 체크리스트 | `docs/cleanup-checklist.md` | 생성 기록 완료, 2026-11-28 정리 완료·증빙 첨부 |

작업 문서
- `docs/setup-guide.md` — 콘솔 작업 순서 (단계마다 명세 조항, 확인, 캡처)
- `docs/iam-policy.json` — 실습용 IAM 사용자에 붙이는 최소권한 정책
- `docs/peer-review.md` — 동료 평가 시트 17문항 답변·시연·근거 (2026-10-18)
- `project.md` — 과제 명세 (원문 문장 그대로, 서식만 정리). 2026-10-18에 다시 붙여 넣은 원문은 `project.md.bak`. 둘 다 저장소에 올리지 않는다

## 결정 기록

- 2026-10-01 클라우드는 AWS 새 계정(Free plan)
  - 운영진이 AWS 외 무료 클라우드도 허용했다(Codyssey 디스코드, 2026-09-04)
  - 그래도 명세 조항(서울 리전 `ap-northeast-2`, AdministratorAccess, EC2/EBS/EIP)과 동료 평가 질문이 AWS 용어라, 문구 그대로 맞출 수 있는 AWS를 택함
- 2026-10-01 구축은 콘솔에서 하나씩
  - 리소스를 직접 보며 만들어야 평가 때 각각의 역할을 설명할 수 있고, 화면이 그대로 증빙이 된다
- 2026-10-01 외부 접속 검증은 방식 B (`/health`)
  - curl 출력에 상태 코드 200이 남아 증빙이 분명하고, Nginx에 무엇을 설정했는지 설명할 거리가 생긴다
- 2026-10-01 OS는 Ubuntu 24.04 LTS
  - 자료가 많고 apt로 Nginx를 바로 설치할 수 있다
- 2026-10-02 평가 준비까지 Claude에게 맡김
  - 가입·MFA·IAM 사용자 생성(비밀번호·카드 입력)은 직접, 네트워크·EC2·Nginx·문서는 Claude가 진행
  - 그 과정에서 Claude가 정한 것은 아래 표에 "바꿀 수 있음"으로 따로 적는다
- 2026-10-22 A안: 웹 화면은 캡스톤 앱 "방 미리보기" 정적 빌드, `/health`(방식 B)는 그대로, 보너스 1(HTTPS) 시도, 평가가 끝나면 모두 삭제
  - 사용자가 캡스톤 기획 세션에서 골랐다("A로 진행"). 앱의 3D 화면은 WebGPU라 https에서만 돌고, `http://<퍼블릭IP>`로는 2D 대체 화면이 나온다
  - 올릴 것은 캡스톤 저장소 `web/dist-room/`(`index.html` + `assets/` 2개, 약 268KB)이다. scp로 Nginx 웹 루트에 복사하므로 서버 코드·빌드·S3 권한이 필요 없다. 캡스톤 쪽 파일은 읽기만 한다(setup-guide 5-1)
  - HTTPS를 붙이면 보안 그룹 인바운드에 443 ← `0.0.0.0/0`을 더한다(서비스 포트라 §4.3 "필요한 포트"에 맞다). http → https 리디렉션은 켜지 않는다. 켜면 `http://<퍼블릭IP>/health`가 200이 아니라 301이 되어 방식 B 증빙이 깨진다(setup-guide 6-1)
  - 캡스톤의 오래 쓸 주소는 사용자가 따로 Cloudflare Pages에 올린다. 그래서 B3-1 서버는 평가가 끝나면 지운다(§4.6). 아래 "결정 예정"의 정리 시점이 이것으로 정해졌다

- 2026-10-26 웹 화면을 캡스톤 "방 미리보기"에서 **LH 전세임대 매물 지도 서비스판**으로 바꿈 (사용자 결정: "기존 방 3d 이건 b3-1 과제로 안 할거야")
  - 올릴 것: `lh_finder` 의 서비스판(`server.py --public`, 다방 데이터 없음·중개사 연락처 숨김)을 Nginx 뒤에 띄운다. 데이터는 공개판만 담은 DB 를 따로 만들어 올린다(다방 데이터가 서버에 가지 않게)
  - `/health`(방식 B)·보너스 1(HTTPS, DuckDNS + Let's Encrypt)·http→https 리디렉션 끄기는 A안 결정 그대로
  - 평가가 끝나면 B3-1 리소스는 체크리스트대로 모두 지우고, LH 실제 서비스는 `lh-*` 이름·`Project=lh-finder` 태그·별도 IAM 사용자로 **새로 만들어** 다시 올린다(2027-04 까지, lh_finder/배포_계획.md 11장). 같은 순서라 B3-1 이 배포 연습이 된다
  - setup-guide 5-1(캡스톤 올리기)은 LH 올리기로 다시 써야 한다 — LH 배포 준비할 때 함께 → 2026-11-07 다시 씀(5-1·6-1·6-2)

- 2026-11-07 보너스 1(HTTPS)·보너스 2(Docker) 둘 다 진행 (사용자: "보너스도 진행")
  - 앱은 컨테이너, Nginx 는 호스트에 둔다. `/health` 는 Nginx 가 직접 답해서 앱이 멈춰도 방식 B 고정 응답은 그대로고, 앱 포트(4801)는 127.0.0.1 에만 열어 보안 그룹에 새 포트를 만들지 않는다
  - 서버 데이터는 `lh_finder/export_public.py` 로 만든 공개판 DB(다방·중개사 연락처·글 속 전화번호 없음, 내보낼 때 자동 검사). 매일 04:10 cron 이 LH 포털만 다시 받는다
  - 로컬 검증(11/07): Python 3.12 기동, 이미지 빌드(약 210MB), 컨테이너 + Nginx 이어 붙여 `/health`·첫 화면·지역 페이지·sitemap 200, 컨테이너 메모리 약 130MB, LH 점검 중 수집은 0.5초 만에 멈추고 데이터 그대로. AWS 에서의 LH 포털 접속은 EC2 를 만든 뒤 설치 스크립트 마지막 확인 줄로 본다

- 2026-11-09 AWS 새 계정 가입, **Free plan 확인** (사용자: "무조건 무료로, 돈 안나가게")
  - 루트로 Billing 확인: 무료 플랜 상태, 남은 크레딧 US$100.00, 남은 일수 182일. 무료 이용은 **2027-05-09** 또는 크레딧을 다 쓰면 끝난다. 크레딧(AWS Free Tier) 자체의 만료일은 2027-11-09로 나오지만 무료 플랜이 먼저 끝난다
  - Free plan은 청구하지 않고, 크레딧이 떨어지거나 기간이 끝나면 계정이 멈춘다. 돈이 나가는 길은 **플랜 업그레이드**와 **AWS Organizations 가입**(둘 다 Paid plan으로 바뀜)뿐이라 둘 다 하지 않는다(setup-guide 0-5)
  - 예상 사용: t3.micro + 공인 IPv4 + 8GiB gp3 ≈ 월 $14 → 크레딧 $100으로 약 7개월, 무료 플랜 6개월보다 길다
  - 실수로 큰 인스턴스를 띄워 크레딧이 한 번에 줄지 않게 IAM 정책에 **t3.micro 말고는 실행 거부**(`OnlyT3Micro`)를 더했다
  - 위 2026-10-26 기록의 LH 실제 서비스(2027-04까지)도 무료 플랜이 끝나는 2027-05-09 전에 AWS에서 내린다
- 2026-11-12 네트워크·보안 그룹·EC2 구축 (모두 `b3-1-operator`, 캡처 02~06, ID 는 체크리스트)
  - EC2 `b3-1-web`: Ubuntu 24.04(콘솔 기본값 26.04 대신 설계대로), t3.micro, 크레딧 Standard(기본값 무제한 대신), gp3 8GiB
  - SSH 가 시간 초과 → 맥 공인 IP 가 NAT 로 바뀌는 게 원인 → 사용자 승인 뒤 SSH 소스를 `/26` 대역으로(트러블슈팅 사례 2)
  - 서버 점검: `curl https://example.com` 200, apt 저장소 200, Docker Hub·Let's Encrypt 연결 OK, SSH 비밀번호 로그인 꺼짐
  - 첫 수집(EC2, 11/12 14:39~15:29, `--all-details`): 72개 지역 실패 0, 현재 매물 6,280건, 상세 5,162건. 끝난 뒤 서버 DB 검사 통과(다방 0·중개사 연락처 0·전화번호 0). 이후 매일 04:10 cron
  - LH 전세 포털(`jeonse.lh.or.kr`)이 `curl` 기본 이름의 요청에만 응답하지 않는다. 처음엔 "브라우저만 받는다"로 봤지만 다시 재 보니, 이름을 밝힌 `lh-finder/0.1`·파이썬 기본 이름에는 맥·EC2 모두 200(EC2 1.1초). robots.txt 도 우리 경로를 막지 않는다. 그래서 수집기가 LH 에 보낼 때는 브라우저 흉내 대신 이 이름을 쓰게 바꾸고(`fetchutil.LH_UA`), EC2 에서 수집한다(사용자: "수집 서버를 EC2 에 넣으면 되잖아")
- 2026-11-09 공부·진행 글은 블로그 `~/Documents/project/tech_blog/content/codyssey/b3-1/` 에 쓴다(로컬 전용, GitHub 에 안 올림). 사용자: "사람이 이해한 것, 설계한 것 위주로, 너무 세세한 건 빼고". 클릭 순서 같은 절차는 이 저장소 문서(setup-guide)에만 둔다

## 진행하며 정한 것 (바꿀 수 있음)

| 항목 | 정한 것 | 이유 | 바꾸려면 |
|---|---|---|---|
| 인스턴스 | t3.micro | 명세 예시(t2/t3.micro) 중 Free plan 대상 | setup-guide 4-2 |
| 주소 대역 | VPC `10.0.0.0/16`, Subnet `10.0.1.0/24`, `ap-northeast-2a` | 명세 결과 예시 그림과 같게 | setup-guide 2-1, 2-2 |
| 이름·태그 | `b3-1-*`, `Project=B3-1` | 정리할 때 태그로 한 번에 찾기 | setup-guide 맨 위 |
| 만드는 방법 | VPC 마법사 대신 하나씩 | 마법사는 Private Subnet·NAT·S3 엔드포인트가 딸려 온다 | setup-guide 2 |
| Elastic IP | 쓰지 않음 | 명세 필수가 아니고, 할당하면 정리·과금 대상이 하나 늘어난다. 대신 인스턴스를 Stop/Start하면 IP가 바뀐다 | — |
| t3 크레딧 | Standard | 기본값 Unlimited는 CPU를 오래 쓰면 추가 요금 가능 | setup-guide 4-2 |
| IAM 정책 | 조회는 EC2 전체, 변경은 필요한 action만, 서울 리전 조건, t3.micro 말고는 실행 거부 | §4.4 최소권한. Elastic IP·S3·RDS·IAM 권한 없음. 큰 인스턴스로 크레딧이 줄지 않게 | `docs/iam-policy.json` |
| SSH 소스 | 내 네트워크의 NAT 주소 대역 `/26` (주소는 문서에서 가림) | 맥의 공인 IP가 접속마다 바뀌어 `/32` 하나로는 SSH가 막혔다. 관측한 주소를 모두 덮는 가장 작은 대역. 로그인은 키로만 | 트러블슈팅 사례 2. 장소를 옮기면 다시 재서 고친다 |
| 보안 그룹 아웃바운드 | 기본 규칙(전체 허용)을 지우고 HTTP 80·HTTPS 443만 | §4.3 "0.0.0.0/0 전체 포트 허용 규칙 금지"를 아웃바운드까지 문구 그대로 지키고, apt·curl https에는 이 둘이면 충분 | setup-guide 3 |
| SSH 키 | Mac에서 `ssh-keygen`으로 만들고 공개 키만 Import | 개인 키가 브라우저 다운로드를 거치지 않는다. 그래서 정책에 `CreateKeyPair` 대신 `ImportKeyPair` | setup-guide 4-1 |
| 앱 실행 | Docker 컨테이너 `lh-finder` + 호스트 Nginx 프록시 | 보너스 2. 데이터는 `/srv/lh-finder` 에 두어 컨테이너를 다시 만들어도 남는다 | `lh_finder/deploy/install.sh` |
| 스왑 | 1GB (`/swapfile`) | t3.micro 1GiB 에서 매일 수집(약 200MB)과 화면이 겹칠 때 대비 | install.sh 1단계 |
| 매일 수집 | 04:10 (서울 시간), LH 포털만 | 다방 데이터는 서버에 두지 않는다. LH 점검일엔 건너뜀 | `lh_finder/deploy/cron-lh-finder` |

## 결정 예정

- Billing 화면 확인: 루트로 볼지, IAM 사용자에게 결제 읽기 권한을 줄지
- ~~정리 시점~~ → 2026-10-22 A안으로 정함: 평가 때 살아 있는 화면으로 시연하고, 끝나면 바로 지운 뒤 정리 증빙을 채운다
  - 시트 1-1~1-4는 리소스가 살아 있어야 보여 줄 수 있고, 1-5는 지운 뒤에야 채워진다 (`docs/peer-review.md` "시연 전에 알아 둘 네 가지")

## 명세와 플랫폼 원문 차이 (2026-10-18 대조)

- 2026-10-18에 다시 붙여 넣은 원문(`project.md.bak`)과 `project.md`는 글자가 같다. 다른 곳은 플랫폼 화면 이름표(문제기술·개발환경·제약조건·Test Case)뿐이다.
- 플랫폼 원문(`original-questions-markdown/all-in-one/15_클라우드_환경에서_웹_서비스_인프라_구축.md`)에만 있는 것: 목표 수행 시간 40시간, **#9 동료 평가 질문 17문항** → `docs/peer-review.md`.
- 명세에만 있는 것: §1 첫 문단("일단 서버에 올렸는데 외부에서 안 들어와요…"), §6 개발 환경(Amazon Web Service).
- §1의 나머지 문단은 표현이 조금 다르다(원문 "웹 서버를 배포해" ↔ 명세 "애플리케이션을 배포해", 마지막 문장). 요구사항(§2·§4·§5·§7) 문장은 같다.
