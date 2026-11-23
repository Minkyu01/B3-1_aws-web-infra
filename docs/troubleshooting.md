# 트러블슈팅 보고서

실습 중 막힌 문제를 증상 → 가설 → 검증 → 조치 → 결과 → 재발 방지 순서로 기록한다. [§2 결과물 3]
가설은 로그·에러 문구·명령 출력 같은 근거로 확인한 뒤에 조치한다.

## 사례 1. VPC 상세 화면의 "규칙 그룹 로드 실패" (2026-11-12)

| 항목 | 내용 |
|------|------|
| 증상(문제 상황) | `b3-1-operator`로 `b3-1-vpc` 상세 화면을 열면 "Route 53 Resolver DNS 방화벽 규칙 그룹" 칸에 빨간 "규칙 그룹 로드 실패"가 뜬다. 나머지 정보와 리소스 맵은 정상이다 |
| 원인 가설 | 이 칸은 EC2 API가 아니라 Route 53 Resolver API를 부른다. 실습 사용자 정책에는 EC2 작업만 있어서 조회가 거부됐을 것이다 |
| 검증 방법 | ① 실패 문구를 눌러 오류 원문을 확인했다. `route53resolver:ListFirewallRuleGroupAssociations`가 "no identity-based policy allows"로 거부됐다. ② `docs/iam-policy.json`에 `route53resolver` 작업이 하나도 없음을 확인했다 |
| 조치 내용 | 정책을 넓히지 않았다. DNS 방화벽은 과제 범위(§4.1~4.3) 밖이고, §4.4는 실습과 무관한 권한을 주지 말라고 한다 |
| 결과 | VPC·서브넷·인터넷 게이트웨이·라우팅 테이블 만들기와 리소스 맵은 영향이 없다. 캡처 `02-vpc-resource-map.png`를 그대로 쓴다 |
| 재발 방지 | 콘솔에 "not authorized"가 보이면 먼저 그 기능이 과제에 필요한지 판단한다. 필요할 때만 그 action 하나를 더하고, 아니면 이 보고서에 "최소 권한의 정상 결과"로 남긴다(setup-guide 7) |

같은 종류: 인스턴스 상세의 "AWS Compute Optimizer 찾기" 칸도 `compute-optimizer:GetEnrollmentStatus` 거부로 빨갛게 나온다. 같은 이유로 그대로 둔다(캡처 `06-ec2-details.png`).

근거(에러 문구, 계정 ID는 가림):

```
User: arn:aws:iam::************:user/b3-1-operator is not authorized to perform:
route53resolver:ListFirewallRuleGroupAssociations on resource:
arn:aws:route53resolver:ap-northeast-2:************:firewall-rule-group-association/
because no identity-based policy allows the route53resolver:ListFirewallRuleGroupAssociations action
```

## 사례 2. 인스턴스는 정상인데 SSH 가 시간 초과 (2026-11-12)

| 항목 | 내용 |
|------|------|
| 증상(문제 상황) | `b3-1-web`이 실행 중이고 상태 검사 3/3 통과, 공인 IP도 있는데 맥에서 `ssh -i ~/.ssh/b3-1-key ubuntu@13.124.254.235`가 3분 동안 `Operation timed out` |
| 원인 가설 | ① 길(인터넷 게이트웨이·라우팅·공인 IP) 문제, ② 보안 그룹이 22번을 버림, ③ 인스턴스 안 sshd 문제. 시간 초과는 패킷이 중간에서 버려질 때 나오므로 ①이나 ②일 가능성이 크다 |
| 검증 방법 | ① 80번으로 같은 주소에 접속: `Connection refused`(웹 서버가 아직 없어 인스턴스가 바로 거절) → 길은 정상. ② 22번은 여전히 시간 초과 → 보안 그룹. ③ 맥이 나가는 공인 IP를 `checkip.amazonaws.com`으로 30번 재 보니 접속마다 `A.B.C.148`~`189` 사이에서 바뀜. 보안 그룹의 "내 IP"는 콘솔(브라우저)이 본 주소 하나(`/32`)라 터미널 접속과 맞지 않음 |
| 조치 내용 | SSH 규칙의 소스를 `/32` 한 개에서, 관측한 주소를 모두 덮는 가장 작은 대역 `A.B.C.128/26`(64개)으로 바꿨다(설명: `SSH from my network NAT pool`, 사용자 승인 뒤). 명세 §4.3 "학습자 개인 IP(또는 지정된 IP 대역)"에 해당하고, 0.0.0.0/0은 여전히 80번만이다. 로그인은 키로만 된다(`PasswordAuthentication no`) |
| 결과 | 연달아 6번 SSH 접속 6/6 성공. 캡처 `04-sg-inbound.png`를 바뀐 규칙으로 다시 찍었다(주소 앞자리는 가림) |
| 재발 방지 | SSH 소스를 정할 때 콘솔의 "내 IP"만 믿지 말고 터미널에서 `curl https://checkip.amazonaws.com`을 여러 번 재 본다. 장소를 옮기면(평가장 등) 그 자리에서 다시 재서 규칙을 고친다 |

근거:

```
$ nc -v -z -G 6 <EC2> 80
nc: connectx to <EC2> port 80 (tcp) failed: Connection refused
$ nc -v -z -G 6 <EC2> 22
nc: connectx to <EC2> port 22 (tcp) failed: Operation timed out
$ for i in $(seq 1 30); do curl -s https://checkip.amazonaws.com; done | sort -u
A.B.C.148 … A.B.C.189 (접속마다 다름, A.B.C = 통신사 NAT 대역이라 공개 문서에서는 가림)
```
