<div align="center">

# Hi, I'm cozy 👋

**A solo developer running everything on one laptop** · From planning to deployment and operations, built with AI

<sub>I automate everyday chores with small apps and self-host them at home.</sub>

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI Codex](https://img.shields.io/badge/OpenAI_Codex-000000?style=flat-square&logo=openai&logoColor=white)
![뮤즈](https://img.shields.io/badge/AI_%EB%B9%84%EC%84%9C-%EB%AE%A4%EC%A6%88-7B3FE4?style=flat-square)
![닷츠](https://img.shields.io/badge/AI_%EB%B9%84%EC%84%9C-%EB%8B%B7%EC%B8%A0-111111?style=flat-square)

</div>

---

## 🛠 Projects

| | 프로젝트 | 한 줄 소개 | 스택 |
|---|---|---|---|
| 🛍️ | **[Ruda](https://github.com/oldcozy/import-auto)** | 해외 직구 주문·배송을 한곳에서 관리하는 개인용 구매 도우미 (폰 홈 화면 앱) | Python · TypeScript · Docker |
| ✍️ | **[Sseobom](https://github.com/oldcozy/blog-auto)** | 체험단 신청 → 숏폼 생성 → 카드뉴스까지, AI가 돕는 체험단 작업 자동화 | Python · TypeScript · Codex |
| 💬 | **[My GPT](https://github.com/oldcozy/my-gpt)** | 사람마다 기억을 따로 쌓는, 휴대폰에서 쓰는 우리만의 대화 앱 | Python · FastAPI · Codex |
| 🖥️ | **Infra** <sub>🔒 private</sub> | 위 앱들이 함께 도는 집 서버 노트북의 배포(CI/CD)·감시·자동 복구 관제탑 | Shell · GitHub Actions · Grafana |

## 🏗 How it runs — 노트북 한 대, 서버 비용 0원

```mermaid
flowchart LR
  Dev["개발 PC<br/>(Claude Code)"] -->|push / PR| GH["GitHub<br/>Actions CI"]
  GH -->|main 합치기| Runner["노트북 WSL<br/>자체 러너"]
  Runner -->|배포| Apps["Docker 앱 3개"]
  Apps <-->|Cloudflare Tunnel<br/>+ Access 로그인| Users["휴대폰"]
  Apps -.지표.-> Mon["OCI 무료 서버<br/>Prometheus · Grafana"]
  Mon -.알림.-> Mail["메일"]
```

- **배포**: 앱 저장소 `main`에 합치면 GitHub Actions CI → 노트북 WSL 안의 **자체 러너**가 공통 배포 스크립트로 반영. 원격 접속해서 명령 복붙하던 배포를 없앴습니다.
- **공개**: Cloudflare Tunnel로 노트북에 들어오는 포트 없이 HTTPS 주소를 붙이고, Cloudflare Access로 허락된 사람만 로그인.
- **감시**: OCI Always Free 서버에 Prometheus · Grafana · Blackbox · Alertmanager. 노트북 ↔ 감시 서버는 Tailscale로만.
- **자동 복구**: watchdog이 앱·WSL 상태를 보고 컨테이너 재시작 → 필요하면 WSL 재시작. 진행 중인 작업이 있으면 기다립니다.

## 🤖 How I build — AI와 일하는 방식

```
요청 → 메인 세션이 배정서 작성 → GitHub 이슈 + 등급 라벨 → 클라우드 작업자(Claude Code)가 PR
     → CI 통과 → 검토 → 합치기 → 운영 반영 확인 → 결과만 보고
```

- **관제탑 세션 하나 + 클라우드 작업자 여럿**: 메인 세션이 표준·순서를 정하고, 코드 작업은 이슈 단위로 클라우드 세션에 맡깁니다.
- **배정서가 곧 품질**: 할 일 · 하지 말 것 · 시험 기준 · 등급(핵심 → 강한 모델 / 일반 → 빠른 모델)을 먼저 적습니다.
- **시험이 문지기**: PR마다 CI가 단위 시험(pytest) · 셸 시험 · 정적 검사(shellcheck · actionlint) · Playwright 가상 폰 화면 시험을 자동으로 돌리고, 모두 통과해야만 합칩니다.
- **사람은 결정만**: 제품 취향과 규칙은 사람이, 시험·합치기·배포 확인은 자동으로.

## 📜 Certification

- **정보처리기사**
- **ISTQB CTFL** (Certified Tester Foundation Level)

---

<div align="center">
<sub>☕ cozy · Made with Claude Code</sub>
</div>
