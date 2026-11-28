# 리소스 정리 체크리스트

과금이 남지 않도록, 만든 리소스를 **만든 순간부터** 아래 표에 적어 추적한다. [§7 운영/정리]
모든 리소스에는 `Project` = `B3-1` 태그가 붙어 있다. 콘솔 목록에서 이 태그로 필터하면 정리할 대상이 모인다.

## 1. 생성 기록

| 리소스 | 이름 | ID | 만든 날 | 삭제 확인 |
|---|---|---|---|---|
| EC2 인스턴스 | `b3-1-web` | i-05fa5f4c3b4581c90 | 2026-11-12 | 2026-11-28 Terminated |
| EBS 볼륨 (루트) | 인스턴스와 함께 생성 (gp3 8GiB, 종료 시 삭제) | vol-0f357b43bbdf3b712 | 2026-11-12 | 2026-11-28 인스턴스와 함께 삭제됨 |
| Elastic IP | 할당하지 않음 | — | — | 2026-11-28 목록 비어 있음 |
| Security Group | `b3-1-web-sg` | sg-0add41f05667ab9ff | 2026-11-12 | 2026-11-28 삭제 |
| Key pair | `b3-1-key` (공개 키만 Import) | key-0c9f6bd189c1a4bcd | 2026-11-12 | 2026-11-28 삭제 |
| Route Table | `b3-1-public-rt` | rtb-095845fdc8c257d33 | 2026-11-12 | 2026-11-28 VPC 와 함께 삭제 |
| Route Table (기본) | VPC 를 만들 때 자동으로 생김 | rtb-0b9e4705ea26eec2b | 2026-11-12 | 2026-11-28 VPC 와 함께 삭제 |
| Internet Gateway | `b3-1-igw` | igw-01c902ab661adcc45 | 2026-11-12 | 2026-11-28 VPC 와 함께 분리·삭제 |
| Subnet | `b3-1-public-subnet` | subnet-092568a8b6e9c31e2 | 2026-11-12 | 2026-11-28 VPC 와 함께 삭제 |
| VPC | `b3-1-vpc` | vpc-0dbcd7fbd96e52617 | 2026-11-12 | 2026-11-28 삭제 |
| NAT Gateway | 만들지 않음 | — | — | 2026-11-28 목록 비어 있음 |
| ELB/ALB | 만들지 않음 | — | — | 만든 적 없음 |
| RDS | 만들지 않음 | — | — | 만든 적 없음 |
| IAM 사용자 / 정책 | `b3-1-operator` / `B3-1-EC2-VPC-LeastPrivilege` | — | 2026-11-09 (둘 다) | 2026-11-28 루트로 둘 다 삭제 (과금은 원래 없음) |
| (보너스 1) 서브도메인 | `codyssey.duckdns.org` (DuckDNS) | — | 2026-11-12 | AWS 밖, 과금 없음. 평가 뒤 LH 서비스를 다시 올리면 새 IP 로 고쳐 쓸 수 있다 |

## 2. 정리 순서

다른 리소스가 쓰고 있으면 지워지지 않으므로, 쓰는 쪽(인스턴스)부터 지운다.

- [x] EC2 인스턴스 Terminate → 상태가 `Terminated`인지 확인
- [x] EBS 볼륨: Volumes 목록에서 `Project=B3-1`로 필터해 남은 볼륨이 없는지 확인 (미사용 볼륨 포함)
- [x] Elastic IP: Elastic IPs 목록이 비어 있는지 확인 (할당하지 않았음)
- [x] Security Group `b3-1-web-sg` 삭제
- [x] Key pair `b3-1-key` 삭제 (Mac의 `~/.ssh/b3-1-key`, `~/.ssh/b3-1-key.pub`도 삭제)
- [x] Route Table `b3-1-public-rt`: 서브넷 연결 해제 후 삭제
- [x] Internet Gateway `b3-1-igw`: VPC에서 Detach 후 삭제
- [x] Subnet `b3-1-public-subnet` 삭제
- [x] VPC `b3-1-vpc` 삭제
- [x] (해당 시) NAT Gateway 삭제 확인 — 만들지 않음
- [x] (해당 시) ELB/ALB 삭제 확인 — 만들지 않음
- [x] (해당 시) RDS 삭제 확인 — 만들지 않음
- [ ] (보너스 1, 선택) B3-1용 서브도메인 이름 지우기. Let's Encrypt 인증서는 AWS 밖이라 할 일이 없다
- 컨테이너·이미지·스왑 파일·LH 데이터는 모두 인스턴스(EBS) 안에 있어서 EC2 를 Terminate 하면 같이 사라진다. 따로 지울 AWS 리소스가 아니다
- [x] (추가) IAM 사용자 `b3-1-operator` 와 정책 `B3-1-EC2-VPC-LeastPrivilege` 삭제 — 실습 사용자에게 IAM 권한이 없어서 루트로 지움
- [x] (추가) EC2 Global View 로 모든 리전(17개)에 남은 리소스 확인 — 각 리전 기본 VPC 묶음만 있음
- [x] (권장) 모든 리소스 삭제 후 Billing 화면에서 과금 항목이 남지 않는지 확인

서울 리전에는 AWS가 처음부터 만들어 둔 **기본 VPC**(와 기본 IGW, 기본 서브넷)가 있다. 이것은 이번 실습에서 만든 리소스가 아니므로 지우지 않는다.

## 3. 정리 증빙

2026-11-28 평가를 통과한 뒤 모두 지웠다. 캡처는 계정 ID 를 가린 것이다.

| 항목 | 캡처 | 확인한 날 |
|---|---|---|
| EC2 Terminated | [13-cleanup-ec2-terminated.png](screenshots/13-cleanup-ec2-terminated.png) | 2026-11-28 |
| EBS 남은 볼륨 없음 | [14-cleanup-ebs-empty.png](screenshots/14-cleanup-ebs-empty.png) | 2026-11-28 |
| Elastic IP 없음 | [15-cleanup-eip-empty.png](screenshots/15-cleanup-eip-empty.png) | 2026-11-28 |
| Key pair 삭제 | [16-cleanup-keypair-deleted.png](screenshots/16-cleanup-keypair-deleted.png) | 2026-11-28 |
| VPC 삭제 (IGW·라우팅 테이블·서브넷을 함께 지움) | [17-cleanup-vpc-delete-dialog.png](screenshots/17-cleanup-vpc-delete-dialog.png), [18-cleanup-vpc-deleted.png](screenshots/18-cleanup-vpc-deleted.png) | 2026-11-28 |
| 서울 리전 EC2 리소스 요약 (실행 중 0, 볼륨·스냅샷·키 페어·탄력적 IP 0) | [19-cleanup-ec2-dashboard-empty.png](screenshots/19-cleanup-ec2-dashboard-empty.png) | 2026-11-28 |
| IAM 사용자 삭제 | [20-cleanup-iam-user-deleted.png](screenshots/20-cleanup-iam-user-deleted.png) | 2026-11-28 |
| IAM 정책 삭제 | [21-cleanup-iam-policy-deleted.png](screenshots/21-cleanup-iam-policy-deleted.png) | 2026-11-28 |
| 모든 리전 리소스 요약 (EC2 Global View) | [22-cleanup-global-view.png](screenshots/22-cleanup-global-view.png) | 2026-11-28 |
| Billing 화면 (11월 예상 청구 USD 0.00) | [23-cleanup-billing.png](screenshots/23-cleanup-billing.png) | 2026-11-28 |

- 보안 그룹 1개, 인터넷 게이트웨이 1개, 서브넷 4개, 라우팅 테이블 1개가 남아 보이는 것은 모두 기본 VPC(`vpc-0bad4067d013ef21e`) 것이다. 요금이 붙지 않고, 이번 과제에서 만든 것이 아니다.
- 대시보드의 "인스턴스 1" 은 종료된 `b3-1-web` 이다. 종료된 인스턴스는 한 시간쯤 목록에 남았다가 저절로 사라지고 요금은 붙지 않는다.
- Security Group 은 인스턴스 종료 뒤 같은 날 지웠다(캡처 없음).
- Global View 에서 VPC·서브넷·보안 그룹·라우팅 테이블·인터넷 게이트웨이가 "17 리전 내 17개" 로 보이는 것은 리전마다 하나씩 있는 기본 VPC 묶음이다. 볼륨·탄력적 IP·NAT 게이트웨이·VPC 엔드포인트·네트워크 인터페이스·S3·RDS 는 모두 0 이다. "인스턴스 1" 은 종료된 `b3-1-web` 이다.
- Billing: 무료 플랜 계정이라 요금은 청구되지 않고 크레딧에서 빠진다. 2026-11-28 기준 11월 예상 청구액 USD 0.00, 크레딧 예상 사용액 US$7.28(서울 리전 EC2·VPC·데이터 전송).
