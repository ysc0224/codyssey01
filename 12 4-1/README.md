# VID.AI — AI 기반 UI/UX 디자인 시안 제작

AI 영상 광고 제작 웹 서비스 **VID.AI**의 기획 의도를 시각화한 UI/UX 디자인 시안 및 프로토타입 저장소입니다.

## 1. 링크 및 산출물 안내
- **Figma 프로토타입 보기 링크:** https://www.figma.com/design/abfYOXmutaFsa98mLnxQlD/VID.AI-Prototype?node-id=0-1&p=f&t=vhMgx2DWohRBUwWX-0
- **UI 디자인 이미지 (`ui/`):**
  - `ui/화면1_메인.png`: 아이디어 입력(Text / Image / Video / Audio 탭, `Generate Video Ad`) 및 스토리보드 템플릿 선택 메인 화면
  - `ui/화면2_목록.png`: 생성된 씬 목록(`My Generated Scenes`), 필터 탭(`All`, `Scene Images`, `Motion Video`, `Narration`), `+ New Project` 화면
  - `ui/화면3_상세.png`: 영상 프리뷰, `AI Prompt & Tone Settings` 패널, `0s~15s` 타임라인 편집 상세 화면
- **화면 전환 흐름 캡처 (`figma/`):** `figma/화면흐름_Hotspot.png`
- **작업 로그:** `작업로그.md`
- **코랩 세션 리포트:** `코랩세션리포트.md`

## 2. 사용한 도구
- **이미지 생성 및 후가공:** Gemini (이미지 생성 및 디테일 보완) *(※ 실제 사용하신 다른 AI 툴이나 후가공 툴이 있다면 함께 기재해 주세요)*
- **프로토타이핑 및 화면 흐름 구성:** Figma (ChatGPT 연동을 활용한 프로젝트 구성 및 프로토타입 화면 전환 설정)
- **문서화 및 버전 관리:** Markdown, GitHub

## 3. 폴더 구조
```text
.
|-- README.md
|-- 작업로그.md
|-- 세미나리포트.md
|-- 코랩세션리포트.md
|-- ui/
|   |-- 화면1_메인.png
|   |-- 화면2_목록.png
|   `-- 화면3_상세.png
`-- figma/
    `-- 화면흐름_Hotspot.png
