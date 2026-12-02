# ⚡ K-Token Saver

> **100% 로컬 브라우저 구동(`<1ms`) 한국어 AI 프롬프트 최적화 · 토큰 절감 크롬 확장 프로그램**  
> Supports **ChatGPT (`chatgpt.com`)**, **Claude (`claude.ai`)**, and **Gemini (`gemini.google.com`)**

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Free%20Install-2563eb?style=flat-square&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/mdckdfnpajfofkfpaindnfpjjeepganh)
[![Version](https://img.shields.io/badge/Latest%20Build-v3.7.2-2f5af6?style=flat-square)](https://wonit0515.github.io/k-token-saver/guide.html)
[![Platform](https://img.shields.io/badge/Platform-Chrome%20MV3-4f46e5?style=flat-square)](https://chromewebstore.google.com/detail/mdckdfnpajfofkfpaindnfpjjeepganh)
[![Privacy](https://img.shields.io/badge/Server%20Transmission-0%20Bytes%20(100%25%20Local)-10b981?style=flat-square)](./PRIVACY.md)
[![Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat-square&logo=githubsponsors)](https://github.com/sponsors/Wonit0515)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-ff5e5b?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/wonit0515)

👉 **[Chrome 웹 스토어에서 무료 설치하기 (Install on Chrome Web Store) ↗](https://chromewebstore.google.com/detail/mdckdfnpajfofkfpaindnfpjjeepganh)**  
🌐 **[공식 웹 소개 · Before/After 체험 & 사용 설명서 (GitHub Pages) ↗](https://wonit0515.github.io/k-token-saver/)**  
<sub>✅ **Chrome · Microsoft Edge · 네이버 웨일(Whale) · Brave · Arc** 등 모든 크로미움 기반 브라우저에서 동일하게 1-Click 설치 가능합니다.</sub>

---

## ✨ 핵심 특징 (Key Highlights)

- **🔒 Zero-Server · Zero-Exfiltration (외부 서버 전송 0건)**  
  모든 한국어 구문 분석·배제 조건 분리·코드블록 보호가 **사용자 브라우저 메모리 내부(`<1ms`)**에서만 동작합니다. 입력한 프롬프트나 사내 문서가 외부 백엔드 서버로 전송되지 않습니다.
- **🗜️ Free (영구 무료 · 무제한 `초압축`)**
  - 불필요한 구어체·보조사·사족을 정리하고 핵심 과업과 배제 조건(`STRICT_EXCLUSION`)을 정돈합니다.
  - **✨ 무료 한국어 문장 다듬기 비교 카드**(`Alt+Shift+P` · 오프라인 띄어쓰기 `v2.5` · 개인 용어 사전) 및 ```` ```코드블록``` ````·에러 로그 원형 `100%` 보존.
  - 단축키 **`Alt+Shift+K`** 즉시 변환 / **`Alt+Shift+Z`** 최대 5단계 원문 복구.
  - **🎨 OS 다크/라이트 자동 테마**(자동·라이트·다크 수동 전환), **Shadow DOM 격리 플로팅 위젯**, **2탭 팝업**(`[⚡ 변환기]` · `[⚙️ 규칙 · 설정]`), **선택형 추가 AI 사이트 6종 클릭 동의 확장** 지원.
- **👑 Pro / Team (합리적 월 구독 예정 · 오프라인 WebCrypto 키 인증)**
  - **팀장지휘 32종 출력 계약(`4-Contract`) 동적 라우팅**(멀티턴 문맥 유지 · 이메일/보고서/공지 산출물 보호 · 1문1답/Plan-First 보호 · 동적 언어/분량) + **코드집중** + **수식계산** + 질문유형별 심층 검증선 자동 결합.
  - 직무 특화 스키마 팩 5종(CISO · FinOps · B2B Deal Desk · ITSM · Legal/DPA) 및 **기기 좌석 관리(`1~5대` 인증/해제)**.
  - 월간 FinOps 절감 CSV/JSON 리포트 및 Team 전용 **전송 전 100% 로컬 DLP 마스킹**(API 키·JWT·PII·사내 도메인).

---

## 🆕 최근 업데이트 (`v3.7.1 ~ v3.7.2`)

- **`v3.7.2` *(CWS 심사 진행 중)***
  - 🎨 **OS 다크/라이트 자동 추종 & 수동 전환**: 시스템 테마(`prefers-color-scheme`) 자동 동기화 + `[자동 / 라이트 / 다크]` 3단 전환기, 라이트/다크 공통 고대비 활성 모드 칩 적용.
  - 🧩 **Light-First 2탭 팝업 & Shadow DOM 완전 격리**: 팝업을 `[⚡ 변환기]`·`[⚙️ 규칙 · 설정]` 2탭으로 정돈하고, 인페이지 위젯·비교 카드를 `#k-token-shadow-host` Shadow DOM에 완전 격리해 호스트 사이트 스타일 간섭을 차단했습니다.
  - 📖 **환영·사용설명서 10종 개편**: `32종 4-Contract` 비교 예시, 데이터 경계·보안 투명성 안내, 추가 AI 사이트 6종·기기 좌석 관리 가이드를 보강했습니다.
- **`v3.7.1` *(CWS 배포 완료)***
  - 👑 **팀장지휘 `4-Contract` 출력 계약 32종 개편**: 멀티턴 후속 대화 문맥 유지, 이메일·보고서·공지 산출물 보호(번역투 배제 · `[확인 필요]` 허구 방지), 1문1답/Plan-First 보호 가드, 목표 언어·분량 동적 `[OUTPUT]` 해석기 반영 및 오프라인 띄어쓰기 `v2.5` 정밀화.

---

## 🚀 빠른 사용법

1. [Chrome 웹 스토어](https://chromewebstore.google.com/detail/mdckdfnpajfofkfpaindnfpjjeepganh)에서 **K-Token Saver**를 무료로 설치합니다.
2. ChatGPT, Claude, Gemini 입력창에 평소처럼 한국어로 질문합니다.
3. **`Alt+Shift+K`** (또는 우측 하단 플로팅 버튼)를 누르면 `<1ms` 내 최적화된 프롬프트로 변환됩니다.
4. 원문으로 되돌리고 싶을 때는 언제든 **`Alt+Shift+Z`** (`↩ 원문 복구`)를 누르세요.

---

## 🛡️ 개인정보 및 보안 원칙

- 본 확장 프로그램은 최소 권한(`permissions: ["storage"]`)만 요청합니다.
- 외부 광고 SDK(Google AdSense 등), 트래킹 픽셀, 원격 스크립트 로딩을 일절 사용하지 않습니다.
- 자세한 내용은 [개인정보처리방침 (PRIVACY.md)](./PRIVACY.md)을 참고해 주세요.

---

## 💬 버그 제보 · 기능 제안 · 커뮤니티 사전 참여

- 🐛 [버그 제보하기 (Bug Report)](https://github.com/Wonit0515/k-token-saver/issues/new?template=bug_report.md)
- 💡 [기능 제안하기 (Feature Request)](https://github.com/Wonit0515/k-token-saver/issues/new?template=feature_request.md)
- 📚 [신조어·오타 교정 사전 제안](https://github.com/Wonit0515/k-token-saver/issues/new?template=vocab_suggestion.yml) · [📄 `dictionary/vocab_pack.json` (CC0-1.0)](./dictionary/vocab_pack.json)
- 🧪 [익명 문장 패턴 제보 (Zero-PII)](https://github.com/Wonit0515/k-token-saver/issues/new?template=sentence_pattern.yml) · [📄 `dictionary/pattern_queue.json` (CC0-1.0)](./dictionary/pattern_queue.json)

> 💡 **무중단 최신 사전 적용**: [`vocab_pack.json` (Raw 다른 이름으로 저장)](https://raw.githubusercontent.com/Wonit0515/k-token-saver/main/dictionary/vocab_pack.json) 후 확장 팝업 `📚 내 용어·사전 학습 → 📥 JSON 불러오기`를 누르면 재설치 없이 최신 커뮤니티 사전을 즉시 병합할 수 있습니다.

---

## 📦 직무별 교정 사전 팩 · 시너지 프롬프트 북 · 기업 보안

- **직무별 특화 교정 사전 팩 (`CC0-1.0` · 팝업 `📥 JSON 불러오기` 즉시 병합)**:
  - 💻 **개발 · 클라우드 · AI 팩**: [`dev_cloud_pack.json`](./dictionary/packs/dev_cloud_pack.json) ([Raw 내려받기](https://raw.githubusercontent.com/Wonit0515/k-token-saver/main/dictionary/packs/dev_cloud_pack.json)) — 최신 기술 외래어 20종 · 약어/오타 20종 · 통신체 패턴 6종 · 복합명사 12종
  - 📊 **기획 · PM · 보고서 팩**: [`pm_report_pack.json`](./dictionary/packs/pm_report_pack.json) ([Raw 내려받기](https://raw.githubusercontent.com/Wonit0515/k-token-saver/main/dictionary/packs/pm_report_pack.json)) — PM 용어 18종 · 결재/보고 교정 24종 · 음슴체 승격 5종 · 복합명사 12종
  - ✍️ **한국어 비즈니스 오타 교정 팩**: [`kr_typo_pack.json`](./dictionary/packs/kr_typo_pack.json) ([Raw 내려받기](https://raw.githubusercontent.com/Wonit0515/k-token-saver/main/dictionary/packs/kr_typo_pack.json)) — 실무 맞춤법·오타 36종 즉시 정정
- 🎯 **[직무별 AI 맞춤형 지침(Custom Instructions) 시너지 프롬프트 북 16선 (`PROMPTS.md`)](./PROMPTS.md)** — ChatGPT · Claude · Gemini에 3줄만 등록해 답변 품질 극대화
- 🛡️ **[기업 · 조직 보안 아키텍처 & Team PoC 안내 (`ENTERPRISE_SECURITY.md`)](./ENTERPRISE_SECURITY.md)** — Zero-Server · 최소 권한 · 전송 전 로컬 DLP · 오프라인 서명 라이선스

---

## 🗺️ 향후 업데이트 방향 (Roadmap Direction)

후원자 여러분의 응원은 무료 코어 기능(`초압축` · `문장 다듬기` · `Zero-Exfiltration`)을 영구 무료로 유지하고 아래 개선을 빠르게 이어가는 원동력이 됩니다.

- **🔤 한국어 품질 & AI 플랫폼 상시 대응**: 커뮤니티 제보 기반 신조어·띄어쓰기·문장 패턴 지속 보강 및 AI 웹 UI 변화·신규 플랫폼 호환성 유지
- **📊 실무 이력 · FinOps 리포트 경험 강화**: 변환 이력 키워드 검색 및 Before/After 비교(Diff) 뷰, 월간 절감 요약 리포트(인쇄/PDF) 지원
- **🛡️ 팀 · 기업용 프라이버시 & 중앙 관리 확장**: 조직 맞춤 로컬 DLP 규칙, 관리자 정책 배포 지원, 부서별 절감 통계 및 간편 구독 연동

---

## ☕ 개발 후원 & 서포터 리워드 (Support This Project)

K-Token Saver의 핵심 `초압축` 기능과 로컬 프라이버시 도구는 영구 무료로 제공됩니다.  
도구가 실무와 토큰 절약에 도움이 되셨다면 아래 채널로 개발을 응원해 주세요!

- 💖 **GitHub Sponsors**: https://github.com/sponsors/Wonit0515
- ☕ **Ko-fi**: https://ko-fi.com/wonit0515
- 🎁 **감사의 PRO 기간 라이선스 자동 증정**: `$5` 이상 후원 시 오프라인 **PRO** 라이선스 키(`$5+` `32일` · `$15+` `95일` · `$50+` `365일`)가 이메일로 즉시 발송됩니다. *(GitHub 프로필 이메일이 비공개인 분은 후원 직후 **[⚡ GitHub 후원자 1-Click 키 수령창](https://ktoken-license-issuer.wonit0515.workers.dev/claim/github)** 에서 바로 발급받으실 수 있습니다.)*

---

> **Notice**: 본 저장소는 **K-Token Saver**의 공식 소개·문서·개인정보처리방침·이슈 트래커·커뮤니티 정적 사전 데이터(`CC0-1.0`) 및 후원 안내용 공개 저장소입니다. 코어 엔진 및 회귀 검증 자산은 비공개로 관리됩니다.

---

<details>
<summary>🌐 <b>English Summary</b> (Click to expand)</summary>

- **Install & Web Guide**: **[Chrome Web Store (Chrome · Edge · Whale · Brave) ↗](https://chromewebstore.google.com/detail/mdckdfnpajfofkfpaindnfpjjeepganh)** · **[Web Landing & User Manual ↗](https://wonit0515.github.io/k-token-saver/)**
- **Overview**: **K-Token Saver** is a Chrome MV3 extension that refines, structures, and compresses Korean prompts **100% locally inside the browser (`<1ms`)** on ChatGPT (`chatgpt.com`), Claude (`claude.ai`), and Gemini (`gemini.google.com`) to prevent wasted LLM output tokens.
- **Free (Forever Free · Unlimited `COMPACT`)**: Cleans colloquial filler, isolates exclusions (`STRICT_EXCLUSION`), preserves code blocks/error logs, and supports offline Korean sentence polishing (spacing `v2.5`), `Alt+Shift+K` (optimize), `Alt+Shift+Z` (up to 5-step undo), OS Dark/Light auto-theme, Shadow DOM widget isolation, 2-tab popup, and click-consent expansion for 6 optional AI web platforms.
- **Domain Vocab Packs & Synergy Prompts**: Import domain JSON packs (`dev_cloud_pack.json`, `pm_report_pack.json`, `kr_typo_pack.json`) directly in the popup with zero reinstall, or copy 16 role-specific Custom Instruction profiles in [PROMPTS.md](./PROMPTS.md).
- **Pro / Team & Enterprise**: Unlocks 32 dynamic directive contracts (`4-Contract` multi-turn/deliverable/interactive/output guards), domain-specific verification checks, 5 domain schema packs, device seat management (`1–5` seats), FinOps CSV/JSON exports, offline ECDSA P-256 licensing, and local pre-send DLP masking. See [ENTERPRISE_SECURITY.md](./ENTERPRISE_SECURITY.md).
- **Privacy & Minimal Permissions**: Requests only `storage` permission and the 3 supported AI host domains; **0 bytes sent to developer servers**, no external analytics, and no remote ad SDKs or remote scripts. See [PRIVACY.md](./PRIVACY.md).
- **Roadmap Direction & Support**: Ongoing Korean dictionary/spacing updates, host AI UI compatibility, searchable Before/After conversion Diff & PDF FinOps reports, and enterprise `storage.managed` policy / custom DLP support. Suggest vocabulary/patterns via GitHub Issues (`CC0-1.0` dictionaries in [`dictionary/`](./dictionary/)) or support development via [GitHub Sponsors](https://github.com/sponsors/Wonit0515) / [Ko-fi](https://ko-fi.com/wonit0515). This public repo hosts documentation, privacy policy, issue templates, and static community data only.

</details>


