# 최은지 · Eunji Choi

**인프라 운영 · 클라우드 · 장애 분석**  
Infrastructure / Cloud / DevOps / SRE / Platform Engineering

기술지원 업무에서 로그와 정상 사례를 비교하며 장애 원인을 좁히는 일을 해왔습니다. 지금은 직접 서비스를 운영하며 반복 작업을 줄이고 장애 대응에 필요한 환경을 구성하고 있습니다.

- **실무** B2B 리포팅 솔루션 기술지원·운영 2년 8개월(2023.06–2026.01). 원격지원 월 약 30~100건 대응, 이후 약 12개 사이트 정기점검·현장 지원
- **운영 중** 외주로 구축한 실사용 웹서비스를 OCI에서 혼자 운영(2025.11–)
- **실습** AWS EKS · Terraform · GitOps · Prometheus 환경 구축과 장애 분석 기록


## 대표 프로젝트

- **[hm-infrastructure](https://github.com/euneun023/hm-infrastructure)** — 외주 · 실사용 서비스 · OCI, Nginx, PM2, MariaDB, 백업, 로그 자동화
- **[commerce](https://github.com/euneun023/commerce)** — 개인 실습 · EKS, Terraform, GitOps, 모니터링 · 공개 저장소
- **[tripprice-engineering](https://github.com/euneun023/tripprice-engineering)** — 개인 · AI 지원 개발 · 데이터 수집·검증, 실패 격리
- **[ai-document-intelligence](https://github.com/euneun023/ai-document-intelligence)** — 개인 · AI 지원 개발 · 단계별 검색·검수, 비용 통제

## 커리어 노선도

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/career-map-dark.svg">
  <img src="assets/career-map-light.svg" width="500" alt="커리어 노선도. 실무 노선: 원격 기술지원(월 30~100건), 사이트 담당(약 12곳 정기점검), 배포·문서화(Docker, 폐쇄망 설치), 업무 자동화(Python, AI 지원). 확장 노선: 실서비스 운영(외주, OCI), 클라우드 실습(EKS, GitOps), 데이터·AI 작업(검증, 비용 통제).">
</picture>

검은 노선은 회사에서 한 일, 파란 노선은 재직 후반부터 넓혀 온 운영·클라우드 작업입니다. 외주 서비스 운영은 재직 중에 시작했습니다. Linux·Windows와 Tomcat·JEUS·WebLogic 환경을 다뤘고, Docker 고객사 배포와 금융권 폐쇄망 설치·패치, WebLogic 영문 설치 매뉴얼 작성도 했습니다.

## 프로젝트 상세

### hm-infrastructure — 외주로 구축해 운영 중인 서비스

외주 프로젝트 · 단독 수행 · 실사용 서비스 · 2025.11–

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hm-dark.svg">
  <img src="assets/hm-light.svg" width="560" alt="hm-infrastructure 구성 요약. 사용자 → Nginx → Node.js → MariaDB. PM2는 Node.js 프로세스 관리. Nginx 로그 → Python 및 Cron 보고서. MariaDB → SQL Dump → 외부 저장소. GitHub Actions로 배포.">
</picture>

- OCI Linux 인스턴스를 직접 구성하고, Nginx(TLS·리버스 프록시)와 PM2로 Node.js 서비스를 운영합니다.
- GitHub Actions로 배포하고, DB 비밀번호 같은 값은 GitHub Secrets로 분리했습니다.
- DB 백업 파일(SQL Dump)은 인스턴스 외부 클라우드 저장소에 보관합니다.
- Python과 Cron을 활용한 Nginx 로그 집계·보고서 자동화 작업을 진행했습니다.
- 기능 개발에는 AI 코딩 도구를 활용했습니다. 서비스명·도메인·세부 설정은 공개하지 않습니다.

### commerce — AWS EKS · GitOps 실습

개인 실습 · 2026.01–2026.04 · AWS 리소스 삭제 완료

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/commerce-dark.svg">
  <img src="assets/commerce-light.svg" width="560" alt="commerce 구축 당시 구성. GitHub Actions는 ECR 이미지 푸시와 Git Helm values 태그 커밋을 수행. ArgoCD가 Git을 감시하고 EKS에 동기화, Pod는 ECR에서 이미지 pull. 요청은 NLB → Traefik → API → MariaDB·Redis. Prometheus가 API를 scrape.">
</picture>

- Terraform으로 2개 AZ VPC와 EKS를 만들고, GitHub Actions로 ECR에 이미지를 푸시하고 Git의 Helm values 태그를 갱신했습니다. ArgoCD가 Git 변경을 감지해 EKS에 동기화하는 구조입니다.
- Prometheus·Grafana·Loki와 Alertmanager → Slack 알림을 구성했습니다.
- 인프라 설계·기술 선정·클러스터 구축·장애 분석은 직접 했고, 구현에는 AI 코딩 도구를 활용했습니다.

[아키텍처](https://github.com/euneun023/commerce/blob/main/docs/architecture.md) · [기술 선택](https://github.com/euneun023/commerce/blob/main/docs/engineering-decisions.md) · [장애 기록 11건](https://github.com/euneun023/commerce/blob/main/docs/troubleshooting.md) · [구축 증빙](https://github.com/euneun023/commerce/blob/main/docs/evidence.md)

### [tripprice-engineering](https://github.com/euneun023/tripprice-engineering) — 데이터 처리 안정성

개인 프로젝트 · AI 지원 개발 · 공개용 독립 예제 포함

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/data-dark.svg">
  <img src="assets/data-light.svg" width="560" alt="tripprice-engineering 공개 설계 요약. 외부 API → 후보 수집 및 정규화 → 사람 승인 → 승인 매핑. lease 획득 후 주기 갱신 → 정상 데이터 저장 또는 검수 대기.">
</picture>

- 외부 가격 데이터를 수집·정규화하고 사람이 승인한 매핑을 주기적으로 갱신합니다. 데이터 품질 검증, 배치 실패 격리, lease 기반 중복 실행 방지를 다룹니다.
- 구현은 AI 코딩 도구가 주로 맡았고, 저는 요구사항·검수 기준·운영 반영 판단을 맡았습니다.

[공개 설계·검증 예제](https://github.com/euneun023/tripprice-engineering#readme)

### [ai-document-intelligence](https://github.com/euneun023/ai-document-intelligence) — AI 작업 흐름과 검수

개인 프로젝트 · AI 지원 개발 · 공개용 독립 예제 포함

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ai-dark.svg">
  <img src="assets/ai-light.svg" width="560" alt="ai-document-intelligence 공개 설계 요약. 독립 검색 A와 B → Merge C 병합·근거 대조 → 사람 검수. 승인 결과는 관리자 수동 등록. 웹 자동 연동 미구현. 체크포인트·HOLD·비용 상한.">
</picture>

- 독립 검색 A·B 결과를 C에서 병합·근거 대조하는 파일럿을 운영하고 기준 데이터(Gold)로 품질을 평가합니다. 웹서비스에 자동 적재하는 연결은 미구현이며 승인 결과는 관리자 화면에서 수동 등록합니다.
- 체크포인트 재개, 중복 모델 호출 방지, 비용 상한, 사람이 승인한 결과만 공개하는 기준을 설계·검토했습니다.

[공개 설계·검증 데모](https://github.com/euneun023/ai-document-intelligence#readme)

## 장애 분석 노트

**01 · 리포트 조회 지연** — 실무

- **확인** DB를 거치지 않는 샘플 리포트, 다른 고객사의 같은 리포트, DB 툴에서 직접 실행한 쿼리를 차례로 비교
- **판단** 제품·쿼리 문제일 가능성을 낮추고 WAS–DB 네트워크 구간으로 범위를 좁힘
- **조치** 두 서버를 같은 네트워크 구간에 두도록 제안 (실제 이관 및 개선 결과 미확인)

**02 · Prometheus 수집 대상 DOWN·404** — 개인 실습

- **확인** 배포된 이미지 태그 → 기존 Helm 릴리스에 저장된 빈 태그 값 → Service·Pod·ServiceMonitor 라벨 불일치
- **조치** 세 원인을 하나씩 고친 뒤 Target UP 확인, 이후 수동 Helm 배포를 ArgoCD로 일원화 · [기록](https://github.com/euneun023/commerce/blob/main/docs/troubleshooting.md)

## 구축 증빙

<p>
  <a href="https://github.com/euneun023/commerce/blob/main/docs/evidence.md#1-github-actions-cd-성공"><img src="https://raw.githubusercontent.com/euneun023/commerce/main/docs/evidence/images/01-github-actions-cd-success.png" width="38%" alt="GitHub Actions CD 성공 화면"></a>
  <a href="https://github.com/euneun023/commerce/blob/main/docs/evidence.md#4-argocd-애플리케이션-healthysynced"><img src="https://raw.githubusercontent.com/euneun023/commerce/main/docs/evidence/images/04-argocd-apps-healthy-synced.png" width="60%" alt="ArgoCD Healthy·Synced 화면"></a>
</p>

<sub>구축 당시 화면 · 왼쪽 GitHub Actions CD 성공(2026-03-03, 빌드·ECR 푸시·태그 커밋) · 오른쪽 ArgoCD Healthy·Synced(2026-03-19) · <a href="https://github.com/euneun023/commerce/blob/main/docs/evidence.md">전체 증빙</a></sub>

## 다룬 기술

- **실무** Linux(RHEL·CentOS·Ubuntu) · Windows Server · Tomcat · JEUS · WebLogic · Docker · Python(AI 지원 자동화)
- **서비스 운영** OCI · Nginx · PM2 · MariaDB · GitHub Actions · Cron
- **개인 실습** AWS EKS · Terraform · Helm · ArgoCD · Karpenter · Prometheus · Grafana · Loki

<sub>2026.11 기준 · 실무, 외주, 개인 실습, AI 지원 개발을 구분해 적었습니다.</sub>
