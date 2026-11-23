# AWS 구축 순서

콘솔에서 따라 하는 작업 순서다. `[§4.1]` 같은 표시는 `project.md` 조항 번호다.
단계마다 **확인**과 **캡처**가 있다. 캡처를 모으면 제출물 증빙이 된다.

- 캡처는 `docs/screenshots/`에 `01-iam-user.png`처럼 번호를 붙여 저장한다.
- 캡처에 보이는 12자리 계정 ID는 가린다.
- 리소스를 만들 때마다 `docs/cleanup-checklist.md`의 "생성 기록" 표에 ID를 적는다. [§7 운영/정리: 생성 시점부터 정리 대상으로 추적]

## 이름과 태그 규칙

모든 리소스에 아래 두 가지를 붙인다. 나중에 태그로 검색하면 정리할 리소스가 한 번에 모인다.

- `Name` 태그: `b3-1-` 로 시작
- 추가 태그: `Project` = `B3-1`

| 리소스 | 이름 |
|---|---|
| IAM 사용자 | `b3-1-operator` |
| IAM 정책 | `B3-1-EC2-VPC-LeastPrivilege` |
| VPC | `b3-1-vpc` (10.0.0.0/16) |
| Subnet | `b3-1-public-subnet` (10.0.1.0/24, ap-northeast-2a) |
| Internet Gateway | `b3-1-igw` |
| Route Table | `b3-1-public-rt` |
| Security Group | `b3-1-web-sg` |
| Key pair | `b3-1-key` |
| EC2 | `b3-1-web` (t3.micro, Ubuntu 24.04) |

---

## 0. AWS 가입 (루트 계정)

1. aws.amazon.com에서 가입한다. 플랜을 고르는 화면에서 **Free plan**을 고른다.
2. 루트로 로그인한 뒤 우측 상단 계정 이름 → **Security credentials** → **Assign MFA device**로 MFA를 건다. (명세 필수는 아니지만 루트는 계정 전체 권한이라 걸어 두는 게 맞다)
3. 루트 계정으로는 액세스 키를 만들지 않는다.
4. **플랜 확인**: 루트로 **Billing and Cost Management** → 첫 화면에서 플랜이 **Free plan**인지, 남은 크레딧과 무료 플랜 종료일을 본다. Free plan은 크레딧이 떨어져도 청구 대신 계정이 멈춘다. **Paid plan이면 EC2·공인 IP 요금(월 약 $14)이 실제로 청구**되니 진행하기 전에 멈추고 다시 정한다.
   - 남은 일수와 종료일은 Billing → **계정** 화면의 "무료 플랜 상태"에, 크레딧은 Billing → **크레딧**에 나온다.
5. **하지 않는 것**: Billing의 **플랜 업그레이드** 버튼, **AWS Organizations** 가입. 둘 다 계정을 Paid plan으로 바꿔서, 그때부터는 크레딧을 넘는 사용량이 청구된다.

## 1. IAM 사용자 만들기 (루트로 하는 마지막 작업) [§4.4] [§7 비용/계정]

**1-1. 정책 만들기**

1. IAM → **Policies** → **Create policy** → **JSON** 탭
2. `docs/iam-policy.json` 내용을 통째로 붙여 넣는다.
3. 이름: `B3-1-EC2-VPC-LeastPrivilege` → **Create policy**

정책이 허용하는 범위:

| Sid | 허용하는 것 | 왜 |
|---|---|---|
| `ReadEc2AndVpcInSeoul` | EC2·VPC 조회(`Describe*`, `Get*`) | 콘솔 화면을 띄우려면 목록 조회가 필요하다. 조회만 넓게, 변경은 아래처럼 하나씩 |
| `BuildNetwork` | VPC·Subnet·IGW·Route Table 생성/연결/삭제 | §4.1 네트워크 구성과 정리 |
| `ManageSecurityGroup` | 보안 그룹 생성, 규칙 추가/삭제 | §4.3 접근 제어 |
| `RunAndCleanUpInstance` | 공개 키 등록(Import)/삭제, 인스턴스 실행/중지/종료, 남은 볼륨 삭제 | §4.2 컴퓨트, §4.6 정리 |
| `TagResources` | 태그 붙이기/떼기 | 정리 추적용 `Project` 태그 |
| `OnlyT3Micro` (Deny) | t3.micro 말고는 인스턴스 실행 거부 | 실수로 큰 인스턴스를 띄워 무료 플랜 크레딧이 한 번에 줄지 않게 [§7 비용/계정] |

- 모든 문장에 `aws:RequestedRegion = ap-northeast-2` 조건이 있다. 서울 리전 밖에서는 아무것도 못 한다. [§7 리전]
- S3, RDS, IAM, Elastic IP 권한은 없다. 실습에 필요 없기 때문이다. [§4.4 예: 실습과 무관한 서비스 권한은 부여하지 않음]
- 콘솔에서 "You are not authorized to perform ..." 배너가 떠도 바로 정책을 넓히지 않는다. 아래 7번을 따른다.

**1-2. 사용자 만들기**

1. IAM → **Users** → **Create user**
2. User name: `b3-1-operator`
3. **Provide user access to the AWS Management Console** 체크 → **I want to create an IAM user** 선택
4. **Custom password** 입력, **Users must create a new password at next sign-in** 체크
   - 이 옵션을 켜면 AWS가 `IAMUserChangePassword` 정책을 자동으로 붙인다. 자기 비밀번호만 바꿀 수 있는 정책이다.
5. Permissions → **Attach policies directly** → `B3-1-EC2-VPC-LeastPrivilege`만 체크
   - **AdministratorAccess는 체크하지 않는다.** [§4.4]
6. Tags: `Project` = `B3-1` → **Create user**
7. IAM 대시보드의 **Sign-in URL for IAM users** 를 복사해 둔다.
8. 루트에서 로그아웃한다. 이후 작업은 모두 `b3-1-operator`로 한다. [§7 루트 계정 미사용]
9. Claude 앱의 브라우저 패널에서 Sign-in URL로 `b3-1-operator`로 로그인해 둔다. 2~6단계는 Claude가 이 로그인 상태로 진행한다.

**캡처** `01-iam-user.png`: 사용자 → Permissions 탭. 정책이 `B3-1-EC2-VPC-LeastPrivilege`와 `IAMUserChangePassword` 두 개뿐이고 AdministratorAccess가 없는 화면.

## 2. 네트워크 만들기 [§4.1]

복사해 둔 Sign-in URL로 `b3-1-operator` 로그인 → 비밀번호 변경 → 우측 상단 리전이 **Asia Pacific (Seoul) ap-northeast-2** 인지 확인한다.

> VPC 콘솔의 "VPC and more" 마법사로 한 번에 만들 수도 있다. 하지만 기본값에 Private Subnet, NAT Gateway, S3 엔드포인트가 딸려 오고, 무엇이 무엇과 연결되는지 안 보인다. 그래서 여기서는 하나씩 만든다.

**2-1. VPC**

VPC 콘솔 → **Your VPCs** → **Create VPC**

- Resources to create: **VPC only**
- Name tag: `b3-1-vpc`
- IPv4 CIDR: `10.0.0.0/16`
- IPv6: **No IPv6 CIDR block**
- Tags에 `Project` = `B3-1` 추가 → **Create VPC**

**2-2. Public Subnet**

**Subnets** → **Create subnet**

- VPC ID: `b3-1-vpc`
- Subnet name: `b3-1-public-subnet`
- Availability Zone: `ap-northeast-2a`
- IPv4 subnet CIDR block: `10.0.1.0/24`
- Tags에 `Project` = `B3-1` → **Create subnet**

만든 뒤 서브넷 선택 → **Actions** → **Edit subnet settings** → **Enable auto-assign public IPv4 address** 체크 → Save.
이걸 켜야 이 서브넷에 만든 인스턴스가 퍼블릭 IP를 받는다.

**2-3. Internet Gateway**

**Internet gateways** → **Create internet gateway**

- Name tag: `b3-1-igw`, Tags에 `Project` = `B3-1` → Create
- 만든 뒤 **Actions** → **Attach to VPC** → `b3-1-vpc` → Attach

**2-4. Route Table**

**Route tables** → **Create route table**

- Name: `b3-1-public-rt`, VPC: `b3-1-vpc`, Tags에 `Project` = `B3-1` → Create
- **Routes** 탭 → **Edit routes** → **Add route**
  - Destination: `0.0.0.0/0`
  - Target: **Internet Gateway** → `b3-1-igw` → Save
- **Subnet associations** 탭 → **Edit subnet associations** → `b3-1-public-subnet` 체크 → Save

**확인**: Your VPCs → `b3-1-vpc` → **Resource map** 탭에서 Subnet → `b3-1-public-rt` → `b3-1-igw`로 선이 이어져 있다.

**캡처**
- `02-vpc-resource-map.png`: Resource map 화면 (다이어그램 그릴 때도 참고)
- `03-route-table.png`: `b3-1-public-rt`의 Routes 탭. `0.0.0.0/0 → igw-...` 한 줄이 보이게

## 3. Security Group [§4.3] [§7 보안]

EC2 콘솔 → **Security Groups** → **Create security group**

- Name: `b3-1-web-sg`
- Description: `B3-1 web: HTTP from anywhere, SSH from my IP`
- VPC: **`b3-1-vpc`** ← 기본 VPC가 선택돼 있으니 반드시 바꾼다
- Inbound rules
  - Type **HTTP**, Source **Anywhere-IPv4** (`0.0.0.0/0`)
  - Type **SSH**, Source **My IP** (`내 IP/32`가 자동으로 들어간다)
    - 먼저 터미널에서 `for i in $(seq 1 20); do curl -s https://checkip.amazonaws.com; done | sort -u`로 내 공인 IP를 여러 번 잰다. 통신사·건물 NAT가 접속마다 다른 주소를 쓰면, 콘솔의 "My IP"(브라우저가 본 주소 하나)로는 터미널 SSH가 막힌다. 그때는 관측한 주소를 모두 덮는 가장 작은 대역(예: `/26`)을 Custom으로 넣는다(2026-11-12, 트러블슈팅 사례 2)
- Outbound rules: 기본 규칙(All traffic → `0.0.0.0/0`)을 지우고 아래 두 개만 둔다
  - Type **HTTP**, Destination `0.0.0.0/0`
  - Type **HTTPS**, Destination `0.0.0.0/0`
  - `apt`(80)와 `curl https://example.com`(443)은 이 둘로 된다. DNS(VPC 내부 리졸버)는 보안 그룹이 걸러내지 않는다.
- Tags에 `Project` = `B3-1` → Create

`0.0.0.0/0`에 모든 포트를 여는 인바운드 규칙은 만들지 않는다. [§4.3]

**캡처** `04-sg-inbound.png`(Inbound rules 탭), `05-sg-outbound.png`(Outbound rules 탭)

## 4. 키페어와 EC2 [§4.2] [§7 실행 환경]

**4-1. 키페어**

키는 Mac에서 만들고 **공개 키만** AWS에 올린다. 개인 키가 브라우저 다운로드를 거치지 않고 처음부터 `~/.ssh`에만 있다.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/b3-1-key -N "" -C "b3-1-aws"
```

- 개인 키 `~/.ssh/b3-1-key`(권한 600): 이 Mac 밖으로 내보내지 않고, 저장소 폴더에도 넣지 않는다. 잃어버리면 다시 받을 수 없다. [§7 키페어]
- 공개 키 `~/.ssh/b3-1-key.pub`: AWS에 올리는 쪽

EC2 콘솔 → **Key Pairs** → **Actions** → **Import key pair**

- Name: `b3-1-key`
- `~/.ssh/b3-1-key.pub` 내용을 붙여 넣는다
- Tags에 `Project` = `B3-1` → **Import key pair**

**4-2. 인스턴스 만들기**

EC2 콘솔 → **Instances** → **Launch instances**

- Name: `b3-1-web` → **Add additional tags** → `Project` = `B3-1`, Resource types에 **Instances, Volumes, Network interfaces** 체크
- AMI: **Ubuntu** → **Ubuntu Server 24.04 LTS (HVM), SSD Volume Type**, Architecture **64-bit (x86)**
- Instance type: **t3.micro** ("Free tier eligible" 표시 확인)
- Key pair: `b3-1-key`
- Network settings → **Edit**
  - VPC: **`b3-1-vpc`** ← 여기도 기본 VPC가 선택돼 있다
  - Subnet: `b3-1-public-subnet`
  - Auto-assign public IP: **Enable**
  - Firewall: **Select existing security group** → `b3-1-web-sg`
- Storage: 8 GiB gp3 (기본값 그대로, 늘리지 않는다)
- Advanced details → **Credit specification: Standard**
  - t3의 기본값은 Unlimited다. CPU를 오래 많이 쓰면 추가 요금이 붙을 수 있어서 Standard로 둔다.
- **Launch instance**

**확인**: Instance state가 **Running**, Status check가 **3/3 checks passed**(또는 2/2), **Public IPv4 address**가 있다.

**캡처** `06-ec2-details.png`: 인스턴스 Details 탭. 인스턴스 타입, VPC, Subnet, 퍼블릭 IP가 보이게

> 인스턴스를 Stop했다가 Start하면 퍼블릭 IP가 바뀐다. 그러면 README의 접속 정보도 고쳐야 한다. 평가 전까지는 Stop하지 않는 게 편하다.

## 5. SSH 접속, Nginx 설치, /health 만들기 [§4.1] [§4.2] [§4.5]

Mac 터미널에서 접속한다. 처음 접속할 때 나오는 fingerprint 질문에는 `yes`.

```bash
ssh -i ~/.ssh/b3-1-key ubuntu@<퍼블릭IP>
```

여기부터는 **인스턴스 안**에서 실행한다.

```bash
sudo apt update
```

```bash
sudo apt install -y nginx
```

```bash
systemctl status nginx --no-pager
```

`active (running)`이 보이면 된다. [§4.2 웹 서버 실행 상태]

```bash
curl -I http://localhost
```

첫 줄이 `HTTP/1.1 200 OK`. [§4.2 curl localhost 200]

```bash
curl -sS -o /dev/null -w "%{http_code}\n" https://example.com
```

`200`이 나오면 아웃바운드 통신 성공. [§4.1]

**/health 추가** (방식 B)

```bash
sudo nano /etc/nginx/sites-available/default
```

`server {` 블록 안, `location / {` 줄 **바로 위**에 아래를 넣고 저장한다 (`Ctrl+O`, Enter, `Ctrl+X`).

```nginx
    location = /health {
        default_type text/plain;
        return 200 "OK\n";
    }
```

설정 문법을 검사하고 다시 읽힌다.

```bash
sudo nginx -t
```

```bash
sudo systemctl reload nginx
```

```bash
curl -i http://localhost/health
```

`HTTP/1.1 200 OK`와 본문 `OK`가 나오면 된다.

**캡처** `07-instance-checks.png`: 위 명령들의 출력이 한 화면에 보이게 (status, curl localhost, example.com, /health)

### 5-1. 웹 화면: LH 매물 지도 서비스판 올리기 (Docker = 보너스 2, 2026-11-07)

Nginx 기본 페이지 대신 LH 전세임대 매물 지도 서비스판(`~/Documents/project/lh_finder`)을 보여 준다. 앱은 Docker 컨테이너 안에서 돌고, Nginx가 앞에서 받는다.

```
브라우저 ──80/443──▶ Nginx (EC2) ──┬─ /health → "OK" (Nginx 가 직접, 방식 B)
                                   └─ 나머지 → 127.0.0.1:4801 → 컨테이너 lh-finder (server.py --public)
                                                                  └─ /srv/lh-finder/data (SQLite, 공개판만)
cron 매일 04:10 → docker exec lh-finder python collect.py ──443──▶ jeonse.lh.or.kr (LH 포털만, 다방 없음)
```

- 서버에는 **공개판 데이터만** 올린다. 다방에서 받은 데이터, 중개사 이름·휴대폰, 매물 글 속 전화번호는 내보낼 때 지우고, 지운 결과를 스스로 다시 검사한다.
- 앱은 파이썬 표준 라이브러리만 써서 컨테이너에 pip 설치가 없다. 아웃바운드는 3번에서 연 80(apt)·443(Docker Hub·LH 포털·Let's Encrypt)으로 충분하다.
- 위 5번에서 손으로 넣은 기본 사이트의 `/health`는 설치 스크립트가 `lh-finder` 사이트로 바꾸면서 같은 응답(`200 OK`)으로 이어받는다.

**Mac 터미널**에서 서버에 올릴 데이터를 만든다.

```bash
cd ~/Documents/project/lh_finder && python3 export_public.py
```

마지막 줄이 `검사 통과: 다방 카드 0, 중개사 이름·휴대폰 0, 글 속 전화번호 0`이면 된다. `dist/`에 `lh_finder.db`(약 26MB)와 `config.json`이 생긴다.

코드와 데이터를 올리고 설치까지 한 번에 한다. 도메인은 6-1에서 정하므로 처음에는 IP만 준다.

```bash
cd ~/Documents/project/lh_finder && deploy/push.sh <퍼블릭IP>
```

`deploy/install.sh`가 인스턴스에서 하는 일:

| 단계 | 하는 일 | 왜 |
|---|---|---|
| 1 | 시간대 Asia/Seoul, 스왑 1GB | t3.micro 메모리 1GiB. 매일 수집과 화면 요청이 겹칠 때 대비 |
| 2 | `nginx`, `docker.io`, `certbot` 설치 | 웹 서버, 컨테이너, HTTPS(6-1) |
| 3 | DB·설정을 `/srv/lh-finder`에 | 데이터는 컨테이너 밖에 둔다. 컨테이너를 다시 만들어도 남는다 |
| 4 | 이미지 `lh-finder:latest` 빌드, 컨테이너 실행 | 보너스 2 (6-2) |
| 5 | Nginx 사이트 `lh-finder` (기본 사이트 대신) | `/health` 직접 응답, 나머지는 컨테이너로 |
| 6 | cron 매일 04:10 수집, 로그 주간 정리 | 새 매물 반영. LH 점검일엔 `수집 건너뜀` 한 줄 남기고 어제 데이터 유지 |
| 7 | 확인 6줄 출력 | 아래 기대 결과 |

기대 결과(맨 끝):

```
  OK   컨테이너 /health (200)
  OK   curl http://localhost (200)
  OK   Nginx /health (200)
  OK   지역 페이지 (200)
  OK   외부로 나가기(https) (200)
  OK   LH 포털 접속 (200)
  컨테이너 lh-finder  Up … (healthy)  127.0.0.1:4801->4801/tcp
```

`LH 포털 접속`이 실패하면 AWS 서울 IP에서 LH가 막혔는지 먼저 본다(10/26 오라클 오사카 IP에서는 됐다). 이것도 트러블슈팅 사례가 된다.

**캡처** `09-lh-http.png`: 브라우저로 `http://<퍼블릭IP>`를 연 LH 매물 지도 화면.

- 다시 올리기: 코드를 고쳤으면 같은 `deploy/push.sh <퍼블릭IP> [도메인]`. 서버가 매일 모은 DB는 그대로 둔다. 로컬 DB로 덮어쓰려면 앞에 `REPLACE_DATA=1`.
- 수집 기록: 인스턴스에서 `tail /var/log/lh-finder-collect.log`.

## 6. 외부 접속 검증 — 방식 B [§4.5] [§2 결과물 2]

인스턴스에서 나와(`exit`) **Mac 터미널**에서 실행한다.

```bash
curl -i http://<퍼블릭IP>/health
```

기대 결과:

```
HTTP/1.1 200 OK
Server: nginx/...
Content-Type: text/plain
...

OK
```

**캡처** `08-external-health.png`: 이 터미널 화면. 브라우저에서 `http://<퍼블릭IP>/health`를 연 화면도 있으면 같이 저장한다.

퍼블릭 IP를 알려주면 README의 "외부 접속 검증"에 방식 B와 URL을 적는다.

## 6-1. 보너스 1: HTTPS [§5 보너스 1]

무료 서브도메인을 EC2 퍼블릭 IP에 잇고 Let's Encrypt 인증서를 붙인다.

1. **서브도메인 (사용자가 직접)**: DuckDNS에 B3-1용 새 이름을 만들고 IP 칸에 EC2 퍼블릭 IP를 넣는다. Oracle 서버가 쓰는 기존 이름(`momin-myu.duckdns.org`)은 건드리지 않는다. Mac에서 `dig +short <도메인>`이 EC2 퍼블릭 IP를 돌려주면 된다.
2. **보안 그룹** `b3-1-web-sg` → Inbound rules → Add rule: Type **HTTPS**, Source **Anywhere-IPv4**(`0.0.0.0/0`). 서비스 포트라 §4.3 "필요한 포트만"에 맞다. 80은 인증서 발급 확인(HTTP-01)에도 쓰이므로 그대로 둔다.
3. **도메인을 넣어 다시 설치 (Mac)**: Nginx `server_name`과 사이트 주소(검색용 canonical·sitemap)가 도메인으로 바뀐다.

```bash
cd ~/Documents/project/lh_finder && deploy/push.sh <퍼블릭IP> <도메인>
```

4. **인증서 받기 (인스턴스, 사용자가 직접)**: 이메일 입력과 약관 동의가 있다.

```bash
sudo certbot --nginx -d <도메인> --no-redirect
```

   - `--no-redirect`: http → https 리디렉션을 켜지 않는다. 켜면 `http://<퍼블릭IP>/health`가 200 대신 301을 돌려줘서 방식 B 증빙이 깨진다.
   - certbot은 `lh-finder` 사이트 블록에 443을 더한다. 설치 스크립트를 다시 돌려도 이 설정은 덮어쓰지 않는다.
   - 갱신은 certbot 패키지의 타이머가 알아서 한다(`systemctl list-timers | grep certbot`).
5. **사이트 주소를 https로 (인스턴스)**:

```bash
sudo bash ~/lh-finder/app/deploy/install.sh <도메인>
```

   `site_url = https://<도메인>`이 출력되면 된다.
6. 확인(Mac): `curl -I https://<도메인>`(200), `curl -i https://<도메인>/health`(200, `OK`), `curl -i http://<퍼블릭IP>/health`(여전히 200).

**캡처** `10-lh-https.png`: `https://<도메인>`의 LH 매물 지도 화면과 주소창 자물쇠.

- 인스턴스를 Stop했다가 Start하면 퍼블릭 IP가 바뀐다(Elastic IP를 쓰지 않는다). 그러면 DuckDNS의 IP도 바꾼다.
- 인증서는 AWS 리소스가 아니어서 과금도 정리도 필요 없다. 평가가 끝나면 서브도메인 이름은 지워도 된다(`docs/cleanup-checklist.md`).

## 6-2. 보너스 2: Docker 컨테이너 확인 [§5 보너스 2]

5-1에서 이미 컨테이너로 띄웠다. 명세가 README에 적으라는 세 가지와 캡처 두 장을 챙긴다.

| 항목 | 값 |
|---|---|
| 이미지 | `lh-finder:latest` — `lh_finder/Dockerfile`로 EC2에서 빌드. 기반 `python:3.12-slim`, 코드만 넣고(약 210MB) 데이터·설정은 밖에서 붙인다 |
| 실행 | `docker run -d --name lh-finder --restart unless-stopped -p 127.0.0.1:4801:4801 -v /srv/lh-finder/data:/app/data -v /srv/lh-finder/config.json:/app/config.json:ro --memory 600m lh-finder:latest` |
| 포트 | 호스트 `127.0.0.1:4801` → 컨테이너 `4801`. 밖에서는 4801이 안 보이고(보안 그룹에도 없음), Nginx 80·443이 넘겨 준다 |

인스턴스에서:

```bash
sudo docker ps
```

`lh-finder`가 `Up … (healthy)`이고 PORTS가 `127.0.0.1:4801->4801/tcp`면 된다.

```bash
curl -I http://localhost
```

`HTTP/1.1 200 OK`. [보너스 2 필수: 인스턴스 안 `curl http://localhost`]

Mac에서 `curl -i http://<퍼블릭IP>/health`(200, `OK`) 또는 브라우저로 `http://<퍼블릭IP>`. [보너스 2 필수: 외부 접속]

**캡처** `11-docker-ps.png`(`docker ps` 화면), `12-docker-external.png`(외부 접속 결과)

## 7. 문제가 생기면 [§2 결과물 3]

막힌 순간이 트러블슈팅 보고서 소재다. 바로 고치지 말고 먼저 기록한다.

1. 증상, 에러 문구, 직전에 한 일을 캡처한다.
2. `docs/troubleshooting.md`에 증상부터 적는다.
3. 권한 오류("not authorized to perform `ec2:...`")라면 정책을 넓히지 않는다. 메시지에 나온 action 이름을 알려주면 그 action 하나만 추가할지 같이 판단한다.

자주 나오는 경우:
- SSH가 멈춘 채 timeout: 내 IP가 바뀌어 보안 그룹 22번 규칙과 안 맞음
- 인스턴스에 퍼블릭 IP가 없음: 서브넷 자동 할당이나 Auto-assign public IP를 안 켬
- 리소스가 기본 VPC에 만들어짐: 보안 그룹이나 인스턴스를 만들 때 VPC를 안 바꿈
- 콘솔에 권한 부족 배너가 뜸: 정책에 없는 조회·변경 action

## 8. 평가 후 정리 [§4.6] [§7 운영/정리]

`docs/cleanup-checklist.md`의 순서대로 지우고, 지운 화면을 캡처한다.
