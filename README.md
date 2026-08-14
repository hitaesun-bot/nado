# Living Trend Proposal Generator (리빙 트렌드 가구 디자인 제안서 생성기)

글로벌 리빙/가구 트렌드 리서치 데이터를 기반으로 전문적인 가구 신제품 기획 및 디자인 제안서를 자동 생성·시각화·PDF/텍스트 출력하는 풀스택 웹 애플리케이션입니다.

---

## 주요 기능 (Features)

- **AI 기반 맞춤형 제안서 생성**: 카테고리(라운지체어, 소파, 다이닝 테이블, 조명 등), 타깃 시장, 연도, 브랜드 지향점에 맞춘 12단계 심층 기획서 생성
- **12단계 체계적 제안서 프레임워크**:
  1. Overview (프로젝트 개요 & 요약)
  2. Trend Analysis (5대 핵심 트렌드 분석 & 5R 평가 매트릭스)
  3. CMF Palette (팬톤/HEX 컬러, 소재, 조형 폼 가이드)
  4. Brand Signals (글로벌 밀라노 가구박람회 & 브랜드 시그널)
  5. Opportunity Areas (관찰-인사이트-가치-기회 맵)
  6. Design Concepts (3가지 차별화 디자인 콘셉트 & 고화질 렌더 비주얼)
  7. Concept Comparison (6대 평가 기준 심층 비교표)
  8. Concept Recommendation (최종 추천안 및 타당성 근거)
  9. Space & Styling Concept (공간 연출 및 스타일링 가이드)
  10. Final Proposal Summary (최종 디자인 언어 & CMF 총괄)
  11. Project Response Logic (사용자 니즈 - 트렌드 - 디자인 응답 로직)
  12. Executive Summary (경영진 보고용 한눈에 보는 요약)
- **제품군별 맞춤 고화질 비주얼 매핑**: 제품 카테고리별로 정밀하게 큐레이션된 콘셉트 렌더링 및 공간 이미지 제공
- **수정 및 커스터마이징 모드**: 생성된 모든 텍스트, CMF, 트렌드, 이미지 프롬프트를 실시간 인라인 편집 가능
- **인터랙티브 프레젠테이션 모드**: 풀스크린 슬라이드 뷰어 및 자동 슬라이드쇼 재생 지원
- **원클릭 PDF / 텍스트 내보내기 & 공유**: 인쇄용 PDF 다운로드, Markdown/텍스트 복사, URL 클립보드 공유 지원

---

## 기술 스택 (Tech Stack)

- **Frontend**: React 19, TypeScript, Tailwind CSS, Motion (Framer Motion), Lucide React
- **Backend / Server**: Node.js, Express, Vite, tsx, esbuild
- **AI Engine**: Google Gen AI SDK (`@google/genai` - Gemini 2.5 Flash)
- **Export & Tools**: jsPDF, html2canvas

---

## 로컬 실행 및 설치 방법 (Getting Started)

### 1. 저장소 복제 (Clone Repository)

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
```

### 2. 의존성 패키지 설치 (Install Dependencies)

```bash
npm install
```

### 3. 환경 변수 설정 (Environment Setup)

프로젝트 루트 디렉토리에 `.env` 파일을 생성하고 Gemini API 키를 입력합니다:

```bash
cp .env.example .env
```

`.env` 파일 내용:
```env
GEMINI_API_KEY="YOUR_GEMINI_API_KEY_HERE"
```
> *API 키가 없어도 내장된 고품질 휴리스틱 엔진을 통해 완벽한 12단계 제안서 생성 기능을 체험할 수 있습니다.*

### 4. 개발 서버 실행 (Run Development Server)

```bash
npm run dev
```

브라우저에서 `http://localhost:3000`으로 접속합니다.

### 5. 프로덕션 빌드 & 실행 (Build & Production Start)

```bash
# 빌드
npm run build

# 서버 시작
npm run start
```

---

## GitHub 푸시 방법 (Git Push Commands)

```bash
# 1. 변경사항 추가 및 커밋 (src 폴더 포함 전체 파일)
git add .
git commit -m "feat: Living Trend Furniture Design Proposal web app"

# 2. 메인 브랜치 설정 및 원격 저장소 연결 (GitHub에서 생성한 새 리포지토리 URL)
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 3. GitHub에 푸시
git push -u origin main
```

---

## Vercel 배포 가이드 (Vercel Deployment)

본 프로젝트는 Vercel 배포를 위한 `vercel.json` 설정이 완비되어 있습니다.

1. [Vercel](https://vercel.com)에 로그인 후 **"Add New Project"**를 클릭하고 GitHub 리포지토리를 임포트합니다.
2. **Framework Preset**: `Vite` 선택
3. **Root Directory**: `./` (기본값)
4. **Build Command**: `vite build` (기본값)
5. **Output Directory**: `dist` (기본값)
6. **Environment Variables**:
   - `GEMINI_API_KEY`: 발급받은 Google Gemini API 키 (선택 사항)
7. **Deploy** 버튼을 누르면 배포가 완료됩니다.

> 💡 **참고 (`Failed to resolve /src/main.tsx` 에러 발생 시 해결법)**:
> GitHub 저장소에 `src/` 디렉토리와 `src/main.tsx` 파일이 정상적으로 포함되어 있는지 확인하세요. 만약 누락되었다면 `git add src/` 후 다시 커밋·푸시하거나 AI Studio 메뉴의 **"Export to GitHub"**를 통해 전체 소스코드를 내보내시면 됩니다.

---

## 라이선스 (License)

MIT License
