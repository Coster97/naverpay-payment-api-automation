# 네이버페이 결제형·인증형 API 테스트 자동화

네이버페이 개발자센터에서 제공하는 결제형·인증형 API를 대상으로, Postman과 Newman을 활용해 단건결제 및 자동결제의 예약·승인·적립·조회·취소 등 총 36개 API에 대한 테스트를 자동화한 프로젝트입니다.

결제 API는 예약, 승인, 적립, 조회, 취소 등으로 구성되어 있으며, 결제번호 등 공통 데이터를 기준으로 각 API가 서로 연계되어 동작합니다.

본 프로젝트는 실제 결제 시나리오를 기반으로 각 API를 구성하고, 이전 API에서 생성된 응답 데이터를 후속 API에서 자동으로 재사용하도록 구현하여 반복적인 API 테스트를 효율적으로 수행할 수 있는 환경을 구축했습니다.

> ⚠️ 본 프로젝트는 개인 학습 및 포트폴리오 목적으로 작성되었습니다.
> 실제 실행을 위해서는 별도의 테스트 환경 접근 권한과 환경변수 설정이 필요하며,
> 저장소에는 내부 URL, 계정 정보 및 테스트 데이터가 포함되어 있지 않습니다.
---
### 주요 구현 내용

- Postman Collection 기반 API 테스트 구성
- Postman Test Script(JavaScript) 기반 응답 검증
- Environment 및 Collection Variable 관리
- API 간 응답 데이터 자동 연계
- Newman 기반 CLI 테스트 실행
- HTML 테스트 리포트 자동 생성

---
## 테스트 자동화 성과

- 수동 테스트: API 36개 × 최소 3분 = 약 108분 소요
- 자동화 테스트: 총 36개 API 테스트 약 27초 만에 수행
- 테스트 수행 시간 약 99.6% 단축
- API 간 응답 데이터 자동 연계 및 검증으로 반복적인 수동 작업 최소화
- Newman 기반 일괄 실행으로 테스트 수행 효율 향상
---

## 기술 스택

- Postman
- JavaScript
- Newman
- Node.js
- Git
- GitHub
---


각 API의 응답 데이터를 Environment Variable 및 Collection Variable에 저장하여 후속 API에서 재사용하도록 구성했습니다.

예시)

```javascript
const response = pm.response.json();

pm.environment.set("paymentId", response.body.paymentId);
pm.collectionVariables.set("paymentId", response.body.paymentId);
```

---

## 프로젝트 특징

- API 간 응답 데이터를 자동으로 연계하여 테스트 수행
- Environment Variable 및 Collection Variable을 활용한 데이터 관리
- Newman 기반 CLI 테스트 실행
- HTML 테스트 리포트 자동 생성
- 반복 실행이 가능한 API 테스트 환경 구축
---

## 주요 검증 항목

- HTTP Status Code 검증
- 응답 성공 여부 검증
- 필수 응답 필드 존재 여부 및 정합성 검증
- paymentId 추출 및 후속 API 재사용
- 조건부 응답 필드 검증
- API 간 데이터 연계 검증

---

## 프로젝트 구조

```
.
├── README.md
├── package.json
├── .gitignore
├── postman
│   ├── Collection.json
│   ├── Environment.sample.json
│   └── Environment.json (Git 제외)
└── reports
```

---

## 향후 개선 계획

현재 프로젝트는 정상 결제 흐름을 기반으로 API 간 데이터 연계 및 반복적인 테스트 수행을 자동화하는 데 중점을 두고 있습니다.

향후에는 테스트 코드의 유지보수성, 테스트 데이터 관리 효율성, 실행 안정성 및 테스트 커버리지를 개선하기 위해 다음 작업을 진행할 예정입니다.

### 1. 결제 유형별 코드 분리 (12/6~12/10)
https://coster97.notion.site/API-42e875fc328e808ba2b7d1064e83cc5e

현재 결제형 단건결제·자동결제, 인증형 단건결제·자동결제에 대한 API 요청, Pre-request Script, Test Script 및 변수 설정이 하나의 Collection JSON 파일에 구성되어 있어 코드의 가독성이 떨어지고 유지보수가 어려운 구조입니다.

- 4가지 결제 유형별 Collection 파일 분리
- 공통 검증 로직 및 환경변수 관리 구조 개선
- 결제 유형별 개별 테스트 실행 지원
- 전체 테스트 일괄 실행 지원

이를 통해 코드의 가독성과 유지보수성을 높이고, 검증이 필요한 결제 유형을 선택적으로 실행할 수 있도록 개선할 예정입니다.

### 2. 테스트 데이터 관리 및 입력 방식 개선 (12/6~12/10)
https://coster97.notion.site/API-42e875fc328e808ba2b7d1064e83cc5e

현재 일부 API 호출에 필요한 paymentId, reserveId 등의 파라미터는 별도의 테스트 페이지 접근 및 인증 절차를 통해 수동으로 확보해야 합니다.

확보한 데이터를 Collection JSON 내부에 직접 입력하는 방식으로 인해 테스트 수행 시마다 해당 파라미터의 위치를 찾아 값을 수정해야 하는 불편함이 있습니다.

- Collection JSON 내부에 직접 입력된 파라미터의 변수화
- 수동 입력이 필요한 테스트 데이터의 별도 관리
- 테스트 데이터 입력 및 교체 방식 간소화
- 테스트 실행 전 필수 파라미터 누락 검증

기존의 인증 및 데이터 확보 절차는 유지하되, Collection JSON을 직접 수정하지 않고 필요한 파라미터를 한곳에서 관리할 수 있도록 개선할 예정입니다.

### 3. 폴링 기반 비동기 데이터 검증 (12/11~12/15)

현재 일부 조회 API에서는 서버의 데이터 반영 시간을 고려하여 setTimeout을 활용한 고정 대기 방식을 사용하고 있습니다.

고정 대기 방식은 서버에 데이터가 이미 반영되었더라도 설정된 시간만큼 불필요하게 대기해야 하며, 데이터 반영 시간이 설정된 대기 시간을 초과할 경우 테스트가 실패할 수 있다는 한계가 있습니다.

- 고정 대기 방식에서 조건 기반 폴링 방식으로 전환
- 일정한 간격으로 조회 API 재호출
- 기대하는 데이터 및 결제 상태 확인 시 즉시 검증 완료
- 최대 대기 시간 및 재시도 횟수 제한
- 재시도 가능 조건과 즉시 실패 조건 구분
- 최대 허용 시간 초과 시 테스트 실패 처리

이를 통해 불필요한 대기 시간을 줄이고, 서버의 데이터 반영 시간에 유연하게 대응하여 테스트 수행 효율과 실행 안정성을 높일 예정입니다.

### 4. GitHub Actions 기반 CI 연동 (12/16~12/20)

현재 Newman을 활용하여 CLI 환경에서 API 테스트를 일괄 실행하고 있으나, 테스트를 수행하기 위해 사용자가 직접 실행 명령어를 입력해야 합니다.

향후 GitHub Actions를 활용하여 Pull Request 발생 시 API 테스트가 자동으로 실행되는 환경을 구성할 예정입니다.

- CI 연동 검증을 위한 테스트용 GitHub 저장소 구성
- Pull Request 생성 및 업데이트를 트리거로 설정
- GitHub Actions와 Newman 연동
- Pull Request 이벤트에 따른 API 테스트 자동 실행 여부 검증
- 테스트 실행 로그 및 결과 확인

일부 API 호출에 필요한 파라미터는 별도의 테스트 페이지 접근 및 인증 절차를 통해 수동으로 확보해야 하므로, 해당 작업에서는 전체 API 테스트의 성공 여부보다는 Pull Request를 트리거로 하는 테스트 자동 실행 구조의 구축 및 검증에 중점을 둘 예정입니다.
 
### 5. 실패 시나리오 및 예외 응답 검증 확대

현재 프로젝트는 정상적인 결제 흐름을 기반으로 API 간 데이터 연계 및 응답 데이터의 정합성을 검증하고 있습니다.

향후 정상 흐름뿐만 아니라 실패 및 예외 상황에 대한 검증을 추가하여 테스트 커버리지를 확대할 예정입니다.

- 필수 파라미터 누락 및 유효하지 않은 데이터 입력 검증
- 인증 정보 오류에 따른 실패 응답 검증
- 결제 금액 및 한도 관련 경계값 검증
- 중복 승인 및 취소 요청 검증
- 허용되지 않는 결제 상태 전이 검증
- 취소 가능 금액 초과 검증
- 실패 응답 발생 이후 결제 상태 및 금액 정합성 검증

이를 통해 정상적인 결제 흐름뿐만 아니라 다양한 예외 상황에서의 서비스 안정성과 데이터 정합성까지 검증할 수 있도록 개선할 예정입니다.

## 실행 방법

### 1. 의존성 설치

프로젝트 루트 디렉터리에서 실행합니다.

```bash
npm install
```

### 2. 환경변수 설정

`postman/Environment.json` 파일에 API 호출에 필요한 환경변수를 설정합니다.

- API 서버 도메인
- Client ID / Client Secret
- Chain ID 등 인증 정보

### 3. API 테스트 실행

```bash
npx newman run "./postman/Collection.json" -e "./postman/Environment.json"
```

### 4. API 테스트 실행 및 HTML 리포트 생성

```bash
npx newman run "./postman/Collection.json" -e "./postman/Environment.json" -r cli,htmlextra --reporter-htmlextra-export "./reports/newman-report.html"
```

HTML 리포터가 설치되어 있지 않은 경우 다음 명령어로 설치합니다.

```bash
npm install --save-dev newman newman-reporter-htmlextra
```

### 5. HTML 리포트 확인

```bash
start "./reports/newman-report.html"
```

---

## 실행 결과 예시

Newman 실행 시 터미널에서 API별 테스트 결과와 전체 실행 통계를 확인할 수 있습니다.

HTML 리포트에서는 다음 항목을 확인할 수 있습니다.

- 전체 API 요청 및 테스트 수행 결과
- API별 응답 시간 및 HTTP 상태 코드
- 테스트 성공·실패 건수
- 실패한 테스트의 오류 메시지
- 전체 테스트 실행 시간


### Newman CLI

<img width="1117" height="971" alt="image" src="https://github.com/user-attachments/assets/44555c47-1bc8-4c8c-a178-948b12d14b5e" />



### HTML Report

<img width="859" height="904" alt="image" src="https://github.com/user-attachments/assets/f7849822-d3e6-41c8-8ced-efd838140fd9" />




