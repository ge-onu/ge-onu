<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.webp">
  <img alt="이건우 / Geonwoo Lee · AI 서비스를 만들고 쿠버네티스로 운영하는 엔지니어 · 더존비즈온 · 한국표준협회 최우수상" src="./assets/banner-light.webp" width="100%">
</picture>

최우수상을 받은 5인 팀 프로젝트 Mealplanning에서 AI 기능 개발을 맡아, 레시피 재료를 골라내는 모델의 실제 성능을 직접 검증하고 끌어올렸습니다.<br>
교육 과정에서는 쿠버네티스 클러스터와 이미지 저장소(Harbor)를 직접 구성했습니다.

<p>
  <a href="https://geonu.site"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-portfolio-dark.png"><img src="./assets/btn-portfolio-light.png" alt="Portfolio" height="28"></picture></a>
  <a href="https://geonu.site/resume.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-resume-dark.png"><img src="./assets/btn-resume-light.png" alt="이력서 PDF" height="28"></picture></a>
  <a href="https://www.linkedin.com/in/geonwooleekr"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-linkedin-dark.png"><img src="./assets/btn-linkedin-light.png" alt="LinkedIn" height="28"></picture></a>
  <a href="mailto:goonbam009@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-contact-dark.png"><img src="./assets/btn-contact-light.png" alt="Contact (Email)" height="28"></picture></a>
</p>

### 대표 사례

**Mealplanning** · AI/ML 담당 · 5인 팀 프로젝트 · 최우수상 · 2026.06–08<br>
<sub>[사례 자세히 보기](https://geonu.site/projects/mealplanning/) · [원본 저장소](https://github.com/happyInit/food-budget-app) · [데모](https://app.mealbong.cloud)</sub>

- 재료 인식 모델 실제 F1 **0.849 → 0.924** (직접 교정한 50건 기준)
- 응답 검증 통과 **166 → 247건** (같은 275건)
- LLM 15종 비교(누적 1,750건 기록), 추천 이벤트 session_id 누락 44건 확인 후 수정
- 서버 → Docker Compose → 쿠버네티스 → Amazon EKS까지 네 환경을 거치며, 맡은 AI 기능을 환경마다 맞춤
- 역할 경계: 핵심 AI 기능의 PoC·구현·트러블슈팅은 직접, Amazon EKS·Argo CD·CI/CD는 팀이 함께 설계하고 구현·운영은 담당 팀원

### 트러블슈팅 기록

증상, 원인 확인, 조치, 결과 순서로 [포트폴리오](https://geonu.site/#incidents)에 적었습니다.

| | 문제 | 사례 |
|---|---|---|
| INC-01 | HTTPS 인증서가 발급되지 않아 카카오톡에서 링크가 열리지 않던 문제 | geonu.site |
| INC-02 | 추천 이벤트의 session_id가 비어 학습용 데이터가 만들어지지 않던 문제 | Mealplanning |
| INC-03 | 정상 응답이 검증 단계에서 막혀 템플릿 답변으로 대체되던 문제 | Mealplanning |
| INC-04 | Pod는 Running인데 새 배포만 실패하던 상태 | Mealplanning |

### 그 밖의 기록

- **[Kubernetes Multi-node Lab](https://geonu.site/projects/kubernetes-lab/)** · kubeadm으로 멀티노드 클러스터를 구성하고, 팀이 Docker Hub 접근 제한에 막혔을 때 Harbor 레지스트리를 세워 이미지 제공 <sub>(교육 과정 실습)</sub>
- **[RAG 챗봇 거누](https://geonu.site/projects/rag-retrieval-poc/)** · 포트폴리오 공개 기록을 검색해, 찾은 근거 안에서만 답하는 챗봇. 검색(BM25)과 답변 허용 판단을 나누고 Cloudflare Worker와 Gemini로 배포 <sub>(개인 실험, 구현은 AI 도구 활용)</sub>
- **[디딤돌](https://geonu.site/projects/didim/)** · 공고 수집, 학습 기록, 메일 요약을 한 화면에 모은 취업 준비 웹앱(FastAPI·SQLite). 옛 자료 16종의 수를 맞춰 검증 <sub>(개인 웹앱)</sub>
- **[Infrastructure Lab Series](https://geonu.site/projects/infrastructure-lab-series/)** · Linux 라우팅·NAT부터 DNS·VPN, 이중화, 로그·감시까지 12개 Lab <sub>(AI Agent 활용 실습, 직접 설명·재현하는 개인 검증은 진행 중)</sub>

### 기술과 근거

| 분야 | 기술 | 근거 |
|---|---|---|
| Kubernetes | kubeadm · Harbor · Calico · MetalLB · Ingress · NetworkPolicy · PV/PVC · RBAC · HPA·KEDA | 교육 과정 실습 |
| Linux·네트워크 | Routing·NAT · DNS · TLS · Firewall · HAProxy · WireGuard | AI Agent 활용 실습 · geonu.site 인증서 진단은 직접 |
| 관측 | Kubernetes Event · 로그 · Prometheus · Grafana | 교육 과정 실습 · 트러블슈팅 기록 |
| 데이터·AI | PostgreSQL · Python · CRF 재료 인식 · LLM 평가 | 직접 (Mealplanning) |
| RAG 서비스 | BM25 검색 · 근거 판정 · Cloudflare Workers · Gemini API | 개인 실험 (구현은 AI 도구 활용) |
| 팀 공동 환경 | Amazon EKS · Argo CD · CI/CD | 공동 설계 (구현·운영은 담당 팀원) |

**자격** · 네트워크관리사 2급 (2026.06) · 리눅스마스터 2급 (2026.07)

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="ge-onu — a little curious, a little kind." src="./assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <img
    src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=ge-onu&bg_color=00000000&color=8B9099&line=7C8CF2&point=E9A497&area=true&area_color=7C8CF2&hide_border=true&hide_title=true&grid=false&radius=8"
    width="92%"
    alt="GitHub activity graph"
  />
</p>

<h6 align="right">
<details>
<summary>비공개 저장소 살펴보기</summary>
<div align="left">

개인 정보와 운영 자료가 들어 있어 코드는 비공개로 두었습니다. 만드는 데 AI 코딩 도구를 함께 썼습니다.

| 저장소 | 설명 |
|---|---|
| `didimdol` | 취업 준비에 필요한 공고, 공부 계획, 지원 기록, 메일을 한 화면에서 관리하는 웹 서비스입니다. 혼자 쓰던 디딤을 여러 사람이 각자 쓸 수 있게 옮겼습니다. ([didimdol.site](https://didimdol.site)) |
| `didim` | 취업할 때까지 쓰려고 만든 한 페이지짜리 개인 상황판입니다. 지금 할 일, 로드맵, 지원 현황을 한눈에 봅니다. 디딤돌의 첫 버전입니다. |
| `mail-sift` | Gmail과 네이버 메일을 읽어 중요한 메일만 골라 요약하고, Slack으로 알려 주는 도구입니다. |
| `aside-ops` | 늘 켜 둔 PC에서 제 서비스들이 잘 돌고 있는지 30분마다 확인하고, 아침마다 오늘 할 일을 정리해 보내 주는 감시 도구입니다. |
| `jev-lab` | 메일과 채용 공고를 자동으로 나누는 AI 판단 모델이 실제로 쓸 만한지, 기존 분류 결과와 비교해 숫자로 시험한 저장소입니다. |
| `k8s-incident-response-lab` | 쿠버네티스에 장애를 일부러 일으키고, 원인을 찾아 복구하는 과정을 반복 연습하는 실습 저장소입니다. 직접 진단 연습은 진행 중입니다. |
| `swarm-ecommerce-lab` | 쇼핑몰 예제 서비스를 여러 서버에 나눠 띄우고, 서버 늘리기, 업데이트와 되돌리기, 장애 복구를 연습한 실습 저장소입니다. |
| `heretic-lab` | 작은 오픈소스 언어 모델의 답변 거절을 줄이는 도구를 맥북에서 돌려 보고, 거절 횟수와 원래 답변에서 달라진 정도를 비교해 설정을 골라 본 실험 기록입니다. |
| `infra-aiops-career-hub` | 목표, 공부 계획, 지원 기록, 결정 사항을 한곳에 모아 둔 커리어 관리 저장소입니다. 여러 AI 도구가 같은 기준으로 돕도록 공통 자료로도 씁니다. |
| `aside-config` | 제가 쓰는 AI 비서(Aside)의 작업 규칙과 기능을 정리하고, 바뀐 내역을 매일 기록하는 저장소입니다. |

</div>
</details>
</h6>
