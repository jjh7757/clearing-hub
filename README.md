# ClearingHub
> 여러 팀이 따로 만든 은행 서버가 허브 하나만 부르면 서로 이체할 수 있게 하고, 그 거래를 기록·추적·정산하는 은행 간 이체 중계 서버입니다.

🔗 [API 문서](https://clearing-hub.ai-agent-develop.cloud/docs) · [SimBank 시연 화면](https://simbank.ai-agent-develop.cloud/)(조회·보내기는 시연 비밀번호 필요)

---

## 프로젝트 정보
- 실제 금융망에서 **금융결제원(중계)** 과 **한국은행 당좌예금(정산)** 이 하는 일을 부트캠프 규모로 만든 서버
- 운영: AWS EC2 배포, 허브와 가짜 은행(SimBank)이 같은 이미지로 컨테이너 두 개로 동작
- 연동한 은행: [AvengersBank](https://github.com/jjh7757/avengers-bank)(901, 첫 참가 은행), SimBank(902, 이 저장소의 가짜 은행), Node.js 참고 구현([examples/node-bank](examples/node-bank))
- 범위 밖: 실제 돈의 이동. 정산은 허브 DB의 모의 예치금 숫자를 옮기는 데서 끝납니다

## 주요 기능
### 이체 중계와 상태 추적
- `transfer_id` 멱등 + 상태 머신(`ACCEPTED → DELIVERING → COMPLETED / FAILED / PENDING → … → UNKNOWN`)
- 응답 없는 거래는 백그라운드 태스크가 결과를 확인

### 셀프 등록과 연동 규격
- 연동 규격 문서 하나([docs/SPEC.md](docs/SPEC.md))와 초대 코드로 은행이 스스로 등록
- 서명 진단기가 실패한 서명을 흔한 실수 변형으로 다시 검증해 원인 가설을 제시

### 요청·응답 서명과 증거 보관
- 요청과 응답 모두 Ed25519 서명, 키 회전 24시간
- 서명된 원문을 거래 증거로 보관

### 일일 정산과 예치금 원장
- 매일 00:05(KST) 하루치 거래를 은행마다 차액 하나로 상계해 정산 DRAFT 생성
- 은행용 대사 API, ack/dispute 기반 자동 확정, 확정 시 모의 예치금 원장에 분개

### 가짜 은행(SimBank)
- 계좌번호 끝 4자리로 정상·계좌 없음·지연·500 두 번 뒤 성공·응답 없음·입금 없이 완료(속임)를 재현
- 다른 팀 서버 없이도 전체 흐름을 시연·테스트

## 기술 스택
| 분류 | 기술 |
|---|---|
| 언어 · 프레임워크 | Python 3.13, FastAPI |
| 데이터 | PostgreSQL, SQLAlchemy(async), Alembic |
| 통신 · 보안 | httpx, Ed25519 서명 |
| 테스트 | pytest 346개 (SQLite로 돌아 PostgreSQL 없이 실행) |
| 배포 | Docker, GitHub Actions, Amazon ECR, AWS EC2 (OIDC, 장기 액세스 키 없음) |

## 아키텍처
![아키텍처](docs/architecture.png)

### 전체적인 구조/흐름
1. 은행 고객이 참가 은행(AvengersBank 901 등)에서 다른 은행으로 이체하면, 보내는 은행 서버가 허브에 이체 요청을 보냅니다.
2. 허브(FastAPI)는 Ed25519 서명을 확인하고 `transfer_id` 로 중복 요청을 막은 뒤, 받는 은행(SimBank 902 등)에 입금을 요청합니다.
3. 거래 상태와 서명된 요청 · 응답 원문은 PostgreSQL 에 남기고, 응답이 없던 거래는 백그라운드 태스크가 결과를 다시 확인합니다.
4. 매일 00:05(KST) 하루치 거래를 은행마다 차액 하나로 상계해 정산 초안을 만들고, 은행이 대사 · 확정하면 모의 예치금 원장에 반영합니다.
5. 은행 개발자는 API 문서(FastAPI `/docs`)와 연동 규격을 보고 초대 코드로 스스로 등록 · 연동합니다. SimBank 는 다른 팀 서버 없이 전체 흐름을 시연 · 시험하는 가짜 은행입니다.
6. 허브와 SimBank 는 같은 이미지의 Docker 컨테이너 두 개로 AWS EC2 에서 돌고, Caddy 가 HTTPS 를 맡습니다.
7. main 에 push 하면 GitHub Actions(OIDC)가 시험 → arm64 이미지 → Amazon ECR → EC2 배포를 자동으로 하고, DB 스키마는 Alembic 으로 옮깁니다.

## 기술적 고민
### 서로 다른 DB에 걸친 이체를 한 트랜잭션으로 묶을 수 없는 문제
- 문제: 출금과 입금이 다른 DB에서 일어나, 응답이 끊기면 돈이 사라지거나 두 번 들어갑니다.
- 해결: `transfer_id` 멱등 + 상태 머신. 받는 은행이 5초 안에 답하지 않으면 `PENDING` 으로 두고 1분마다 최대 10회 결과를 확인합니다.
- 결과: 이체 성공·실패·멱등·타임아웃·재시도를 pytest로 검증합니다.

### 받는 은행이 먼저 내준 돈(외상)을 믿을 수 있게
- 문제: 받는 은행은 돈을 받기 전에 고객에게 입금하고, 보내는 은행은 갚을 수 없는 만큼 보낼 수 있습니다.
- 해결: 접수 때 `미정산 순채무 + 금액 > 예치금 + 한도` 면 `LIMIT_EXCEEDED` 로 거절하고, 매일 00:05(KST) 차액 하나로 상계해 예치금 원장에서 옮깁니다.
- 결과: 입금하지 않고 "완료"라고 답한 거래도 은행이 허브 기록과 자기 장부를 대사해 확정 전에 찾아냅니다([DEMO 8절](docs/DEMO.md)).

### 누가 보냈는지 증명하고 부인을 막기
- 문제: 받는 은행이 "입금했다"고 답하는 것 말고는 증거가 없습니다.
- 해결: 요청·응답 모두 Ed25519 서명으로 바꾸고(HMAC 삭제), 허브는 은행의 개인키를 갖지 않습니다.
- 결과: 서명된 원문을 증거로 보관하고, 부인방지 시나리오 K1~K10을 테스트로 확인합니다.

## 운영
- `main` push → GitHub Actions(테스트 → arm64 이미지 → ECR) → AWS EC2 자동 배포
- 로그는 한 줄에 JSON 하나, 모든 줄에 추적 ID `request_id` 를 붙여 보내는 은행·허브·받는 은행 세 서버를 이어 찾습니다

## 더 알아보기
| 문서 | 내용 |
|---|---|
| [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) | 계획서: 배경, 구조, 데이터 모델, 일정, 리스크 |
| [docs/SPEC.md](docs/SPEC.md) | 참가 은행 연동 규격(빠른 시작 포함) |
| [docs/SETTLEMENT_PLAN.md](docs/SETTLEMENT_PLAN.md) | 정산 설계: 예치금 원장, 순채무한도, 마감 상계, 대사, 확정, 부인방지 |
| [docs/DEMO.md](docs/DEMO.md) | 시연 대본: 예치 → 한도 → 상계 → 대사 → 확정 → 속이는 은행 |
| [docs/DEPLOY.md](docs/DEPLOY.md) | AWS 배포 절차 |
| [docs/ONBOARDING.md](docs/ONBOARDING.md) | 허브 관리자용: 초대 코드, 등록 확인, 연동 진단 |
| [docs/SIMBANK_PLAN.md](docs/SIMBANK_PLAN.md) | SimBank 시연 화면 계획 |
| [examples/README.md](examples/README.md) | 참고 구현 목록(Python bank_sim, Node.js) |
