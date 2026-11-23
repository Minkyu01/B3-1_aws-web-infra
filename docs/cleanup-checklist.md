# 리소스 정리 체크리스트

과금이 남지 않도록, 만든 리소스를 **만든 순간부터** 아래 표에 적어 추적한다. [§7 운영/정리]
모든 리소스에는 `Project` = `B3-1` 태그가 붙어 있다. 콘솔 목록에서 이 태그로 필터하면 정리할 대상이 모인다.

## 1. 생성 기록

| 리소스 | 이름 | ID | 만든 날 | 삭제 확인 |
|---|---|---|---|---|
| EC2 인스턴스 | `b3-1-web` | i-05fa5f4c3b4581c90 | 2026-11-12 | |
| EBS 볼륨 (루트) | 인스턴스와 함께 생성 (gp3 8GiB, 종료 시 삭제) | vol-0f357b43bbdf3b712 | 2026-11-12 | |
| Elastic IP | 할당하지 않음 | — | — | |
| Security Group | `b3-1-web-sg` | sg-0add41f05667ab9ff | 2026-11-12 | |
| Key pair | `b3-1-key` (공개 키만 Import) | key-0c9f6bd189c1a4bcd | 2026-11-12 | |
| Route Table | `b3-1-public-rt` | rtb-095845fdc8c257d33 | 2026-11-12 | |
| Route Table (기본) | VPC 를 만들 때 자동으로 생김 | rtb-0b9e4705ea26eec2b | 2026-11-12 | VPC 와 함께 삭제됨 |
| Internet Gateway | `b3-1-igw` | igw-01c902ab661adcc45 | 2026-11-12 | |
| Subnet | `b3-1-public-subnet` | subnet-092568a8b6e9c31e2 | 2026-11-12 | |
| VPC | `b3-1-vpc` | vpc-0dbcd7fbd96e52617 | 2026-11-12 | |
| NAT Gateway | 만들지 않음 | — | — | |
| ELB/ALB | 만들지 않음 | — | — | |
| RDS | 만들지 않음 | — | — | |
| IAM 사용자 / 정책 | `b3-1-operator` / `B3-1-EC2-VPC-LeastPrivilege` | — | 2026-11-09 (둘 다) | 과금 없음 |
| (보너스 1) 서브도메인 | `codyssey.duckdns.org` (DuckDNS) | — | 2026-11-12 | AWS 밖, 과금 없음. 평가 뒤 LH 서비스를 다시 올리면 새 IP 로 고쳐 쓸 수 있다 |

## 2. 정리 순서

다른 리소스가 쓰고 있으면 지워지지 않으므로, 쓰는 쪽(인스턴스)부터 지운다.

- [ ] EC2 인스턴스 Terminate → 상태가 `Terminated`인지 확인
- [ ] EBS 볼륨: Volumes 목록에서 `Project=B3-1`로 필터해 남은 볼륨이 없는지 확인 (미사용 볼륨 포함)
- [ ] Elastic IP: Elastic IPs 목록이 비어 있는지 확인 (할당하지 않았음)
- [ ] Security Group `b3-1-web-sg` 삭제
- [ ] Key pair `b3-1-key` 삭제 (Mac의 `~/.ssh/b3-1-key`, `~/.ssh/b3-1-key.pub`도 삭제)
- [ ] Route Table `b3-1-public-rt`: 서브넷 연결 해제 후 삭제
- [ ] Internet Gateway `b3-1-igw`: VPC에서 Detach 후 삭제
- [ ] Subnet `b3-1-public-subnet` 삭제
- [ ] VPC `b3-1-vpc` 삭제
- [ ] (해당 시) NAT Gateway 삭제 확인 — 만들지 않음
- [ ] (해당 시) ELB/ALB 삭제 확인 — 만들지 않음
- [ ] (해당 시) RDS 삭제 확인 — 만들지 않음
- [ ] (보너스 1, 선택) B3-1용 서브도메인 이름 지우기. Let's Encrypt 인증서는 AWS 밖이라 할 일이 없다
- 컨테이너·이미지·스왑 파일·LH 데이터는 모두 인스턴스(EBS) 안에 있어서 EC2 를 Terminate 하면 같이 사라진다. 따로 지울 AWS 리소스가 아니다
- [ ] (권장) 모든 리소스 삭제 후 Billing 화면에서 과금 항목이 남지 않는지 확인

서울 리전에는 AWS가 처음부터 만들어 둔 **기본 VPC**(와 기본 IGW, 기본 서브넷)가 있다. 이것은 이번 실습에서 만든 리소스가 아니므로 지우지 않는다.

## 3. 정리 증빙

| 항목 | 캡처 | 확인한 날 |
|---|---|---|
| EC2 Terminated | | |
| EBS 남은 볼륨 없음 | | |
| Elastic IP 없음 | | |
| Internet Gateway 삭제 | | |
| VPC 삭제 | | |
| (선택) Billing 화면 | | |
