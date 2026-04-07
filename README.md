# 한국 아가스티아 협회 웹사이트

## 프로젝트 개요

한국 아가스티아 협회의 공식 웹사이트입니다.  
세미나 소개, 신청/결제, 회원가입/로그인, 비밀번호 찾기, 마이페이지, 소식·기사(유튜브 지원), 온라인 문의, 관리자 패널까지 완전한 협회 운영 시스템입니다.

---

## 최근 업데이트 (2026-04-07 v3)

| 항목 | 내용 |
|------|------|
| **신청 시간 표시** | 관리자 패널 신청 내역(대시보드·목록·CSV)에 신청 날짜 + **HH:MM 시분** 함께 표시 |
| **세미나 신청 폼 제목/부제목** | 관리자 세미나 편집 시 신청 폼 전용 제목·부제목 설정 가능 → 신청 페이지 상단에 황금 박스로 표시 |
| **주최자 필드** | 세미나에 주최자/주최단체 입력란 추가 → 관리자 목록·신청 폼 사이드 요약에 표시 |
| **객관식 추가금** | radio·checkbox·select 설문 옵션별 추가금(원) 설정 가능 → 신청자가 선택 시 결제 금액에 자동 합산, 메모에 상세 기록 |
| **seminars 스키마 확장** | organizer, form_title, form_subtitle, form_notices, survey_fields(추가금 포함 옵션 구조) 필드 추가 |

## 이전 업데이트 (2026-04-07 v2)

| 항목 | 내용 |
|------|------|
| **카드 정보 자동 삭제** | 관리자 패널에서 결제완료 처리 시 저장된 카드 정보(카드번호·CVC·비밀번호) 즉시 자동 삭제, 처리 전 경고 확인 다이얼로그 표시 |
| **카드 정보 AES-256 암호화** | seminar-apply.html 신청 시 CryptoJS 라이브러리로 민감 카드 정보 AES-256 암호화 후 DB 저장, 관리자 화면에서만 복호화 표시 |
| **삭제=취소 경고 문구** | 관리자 패널 신청 내역 삭제 시 "삭제 = 취소 처리"임을 명확히 안내하는 2단계 경고 다이얼로그 추가 |
| **비밀번호 PBKDF2** | 기존 PBKDF2-SHA256 + salt 100,000회 반복 해싱 유지 (auth.js) |

## 이전 업데이트 (2026-04-07 v1)

| 항목 | 내용 |
|------|------|
| 세미나 취소 안내 문구 수정 | contact.html 취소 안내 배너에서 불필요한 "아래 내용을 기재" 항목 제거, 간결한 안내로 변경 |
| 환불 규정 (seminar-apply.html) | 세미나 신청 STEP 2에 공정거래위원회 표준약관 기준 환불 규정 표 표시 (전액~환불불가 5단계, 예외·양도·수단별 처리 기준) |
| 환불 계산기 개선 (admin.html) | 문의 모달 환불 계산기에 **결제 완료일** 입력 필드 추가 — 결제 후 7일 이내 & 세미나 30일 이전 취소 시 전액 환불 자동 판별, 세미나 종료 후 취소 케이스도 처리 |
| 관리자 계정 4명 제한 | 이미 적용 확인 (최대 4명, 경고 메시지, 신규/기존 회원 권한 부여 모두 적용) |
| about.html 레이아웃 수정 | 이념/비전/전략 블록 제목(about-title) 좌측 고착 현상 수정 — text-align:center 명시적 적용, page-header__sub 중앙 정렬 보강 |
| 서비스 편집 서식 강화 | service.html 편집 모달에 서식 도우미 버튼 추가 (리드문단, Box1/2, 섹션, 언더라인, 사이드라인, 굵게, 구분선), 미리보기 토글, 기본 6개 서비스도 본문 편집 가능 |
| service-extra.html 블록 추가 | 추가 서비스 페이지에 박스2(연배경), 사이드라인 블록 타입 추가 |
| YouTube 영상 뉴스 등록 | 3개 YouTube 영상 게시물 DB 등록 (PWKzdSX38LI, 6HRrwTcjVcw, eVpEuphGoTw), news.html 썸네일 자동 생성 및 ▶ 영상 배지 표시 |

---

## ✅ 구현 완료 기능

### 페이지 구성 (메뉴 순서)
| 파일 | 메뉴 | 설명 |
|------|------|------|
| `index.html` | 홈 | 메인 홈페이지 (히어로, 서비스, 빛의 법칙, 리더, 대표 메시지, 소식·기사) |
| `philosophy.html` | 철학 | 협회 철학·세계관 |
| `about.html` | 협회소개 | 협회 소개, 미션, 비전 |
| `service.html` | 서비스 | 서비스 목록 (나뭇잎 탐색, 리딩, 컨설팅, 인도여행, 리트리트, 아유르베다) |
| `news.html` | 소식·기사 | 소식·기사 목록 (카테고리 필터, 피처드, 더보기) |
| `seminar.html` | 신청 | 세미나 목록 (카테고리 필터, 모달) |
| `seminar-apply.html` | 신청 | 세미나 신청 3단계 폼 + 카드/계좌이체 결제 UI |
| `news-detail.html` | - | 소식·기사 상세 (YouTube 임베드, 관련기사, 이전/다음, 공유) |
| `contact.html` | 문의 | 온라인 문의 폼 (답변 수단 선택: 이메일/휴대폰, DB 저장) |
| `login.html` | - | 로그인 |
| `register.html` | - | 회원가입 (비밀번호 강도 체크, 중복 확인) |
| `forgot-password.html` | - | 비밀번호 찾기 (6자리 인증코드, EmailJS 연동) |
| `mypage.html` | - | 마이페이지 (신청 내역, 프로필 수정, 비밀번호 변경) |
| `admin.html` | - | 관리자 패널 (아래 상세 참조) |

### 관리자 패널 기능 (admin.html) — 사이드바 메뉴
| 항목 | 기능 |
|------|------|
| **대시보드** | 통계(세미나·신청·회원·매출), **세미나별 신청자 필터** (결제수단·금액·상태 직접 수정), **CSV 엑셀 다운로드**, 신청일 정렬, 최근 신청 내역 |
| **소식·기사 관리** | 추가/편집/삭제, YouTube URL 입력·미리보기, 이미지 업로드, 카테고리(이벤트·공지·기사·활동보고·**동영상**)·상태, 주요 기사(Featured) |
| **세미나 관리** | 세미나 추가/편집/삭제, 날짜·장소·가격·정원·이미지, **카테고리 텍스트 직접 입력**, **종료 세미나 회색(완료 배지) 표시**, 세미나별 설문 필드 설정 |
| **신청 내역** | 상태 필터·검색, 신청일 정렬, **엑셀(CSV) 전체 다운로드**, 상세 모달(이름·이메일·금액·결제수단 수정), **신청 취소 시 세미나 신청/정원 즉시 갱신**, EmailJS 메일 수동 발송 |
| **온라인 문의** | contact.html 폼 접수 내역 열람, 유형·상태 필터, 처리 상태 변경, 관리자 메모 기록 |
| **회원 목록** | 검색, 이메일·**전화번호**(자동 하이픈 포맷)·**비고** 셀 클릭 인라인 수정, 회원 삭제 |
| **관리자 계정** | 최대 3명, 기존 회원 권한 부여 또는 신규 계정 생성, 권한 해제 |

### ⬡ 슈퍼어드바이저 패널 (비밀번호: 5162)
아코디언 탭 구조로 홈페이지 핵심 콘텐츠를 직접 편집·저장합니다.

| 탭 | 편집 가능 항목 |
|----|---------------|
| 🏛 **협회소개 (ABOUT)** | 타이틀, 이념·비전·전략 본문 |
| 💬 **대표 메시지 (MESSAGE)** | 메시지 타이틀·본문, 대표자 이름·직함 |
| 👤 **지도자 (LEADER)** | 이름(한글/영문), 소개 본문, 인도 공식 칭호, 사회적 활동, 협회 역할, **연혁(연도+내용 동적 추가/삭제)**, **추가 정보 블록(영문라벨+소제목+본문 자유 추가)** |
| 📖 **철학 (PHILOSOPHY)** | 히어로 타이틀·서브텍스트·도입 본문, 4개 심층 요인(제목+본문), **세계관(이미지URL+타이틀+본문①+인용문+본문②)**, **접근법(이미지URL+본문①+본문②)** |
| 🌟 **서비스 (SERVICE)** | 기본 6개 서비스의 이미지URL·제목·설명 + **MORE 페이지 내용 인라인 편집**(리드문단·섹션제목·섹션본문·CTA 등), **추가 서비스 항목(＋버튼으로 무제한 추가·삭제)** |

#### 슈퍼어드바이저 DB 연동 키 목록 (site_content 테이블)
- **협회소개**: `about_title`, `about_philosophy`, `about_vision`, `about_strategy`
- **대표메시지**: `message_title`, `message_body`, `message_director_name`, `message_director_title`
- **지도자**: `leader_name`, `leader_name_en`, `leader_desc`, `leader_official_title`, `leader_social_activity`, `leader_role`, `leader_history` (연혁, `연도||내용` 형식), `leader_custom_blocks` (커스텀 블록, `LABEL§§소제목§§본문` 형식)
- **철학**: `law_title`, `law_body`, `phil_intro`, `factor1_title~factor4_body`, `worldview_img`, `worldview_title`, `worldview_body1`, `worldview_quote`, `worldview_body2`, `approach_img`, `approach_body1`, `approach_body2`
- **서비스**: `service_s1_img~s6_img`, `service_s1_title~s6_title`, `service_s1_desc~s6_desc`, `service_s1_detail~s6_detail`, `service_extra_N_*` (추가 서비스)

### 🔐 보안 처리 방식 (상세)

#### 1. 비밀번호 보안 — PBKDF2-SHA256
| 항목 | 내용 |
|------|------|
| **알고리즘** | PBKDF2-SHA256 (Web Crypto API 내장) |
| **반복 횟수** | 100,000회 — 브루트포스 비용을 수천 배 증가 |
| **Salt** | 회원 계정마다 무작위 32자 고유 Salt 생성 → 레인보우 테이블 공격 무효화 |
| **저장 형식** | `pbkdf2:{salt}:{hashHex}` — 원문 비밀번호는 절대 저장하지 않음 |
| **레거시 지원** | 구형 SHA-256 해시는 최초 로그인 시 PBKDF2로 자동 업그레이드 |

> **충분한가?** 순수 클라이언트 사이드 환경에서는 매우 강력한 수준입니다. 다만 실서버 환경이라면 Node.js/Python의 **bcrypt(cost=12)** 또는 **Argon2id**가 이상적입니다. 현재 구조(정적 사이트 + REST API)에서는 PBKDF2-SHA256 10만 회가 현실적으로 적용 가능한 최상위 방법입니다.

#### 2. 카드 정보 보안 — AES-256
| 항목 | 내용 |
|------|------|
| **암호화 알고리즘** | AES-256 (CBC 모드, CryptoJS 4.2.0) |
| **암호화 대상** | 카드번호(전체), CVC, 비밀번호앞2자리, 유효기간, 카드소유자명 |
| **저장 형식** | memo 필드에 `[AES256]{암호화 문자열}` 형태로 저장 |
| **키 구조** | `AGASTYA_CARD_SEC_{카드앞4자리}{카드뒤4자리}` — 관리자만 맥락 파악 가능 |
| **복호화 위치** | 관리자 패널 신청 상세 모달에서만 자동 복호화·표시 |
| **결제완료 시 삭제** | 결제완료 처리 시 카드 정보 블록을 memo에서 즉시 제거 + 관리자 확인 경고 |
| **마스킹 표시** | 신청자 화면에는 `xxxx-****-****-xxxx` 형태로만 노출 |

> **충분한가?** 실제 결제 PG(아임포트·토스페이먼츠)를 사용하지 않는 수동 결제 확인 구조에서의 임시 보안 조치입니다. 카드 정보가 DB에 저장되는 한 완전한 보안은 보장되지 않으며, **결제완료 처리 후 즉시 삭제**하는 것이 가장 중요합니다. 실결제 연동 후에는 카드 정보를 전혀 저장하지 않는 것을 강력히 권장합니다.

#### 3. 세션 보안
| 항목 | 내용 |
|------|------|
| **저장 위치** | sessionStorage(탭 닫으면 삭제) + localStorage(다른 탭 지원) |
| **유효 기간** | 로그인 후 2시간 자동 만료 |
| **저장 내용** | id, username, name, email, phone, role (비밀번호·카드 정보 미포함) |

#### 4. 관리자 접근 제어
- `requireAdmin()` — 비로그인·비관리자 접근 시 login.html 리다이렉트
- 관리자 계정 최대 4명 제한
- 관리자만 카드 복호화 정보 열람 가능

#### ⚠️ 한계 및 권장 사항
| 한계 | 원인 | 권장 해결책 |
|------|------|------------|
| HTTPS 미적용 시 전송 중 노출 | 정적 사이트 | **반드시 HTTPS 배포** (GitHub Pages/Netlify 기본 제공) |
| 카드 정보 DB 저장 | PG 미연동 | 토스페이먼츠/아임포트 실결제 연동 후 카드 정보 저장 제거 |
| XSS 공격 취약 가능성 | 클라이언트 JS | 입력값 escHtml() 처리 적용 중, CSP 헤더 추가 권장 |
| 클라이언트 암호화 키 노출 | JS 특성 | 서버 사이드 암호화가 이상적 — 현재 구조의 최선 |

### 유튜브 영상 지원
- 기사 상세 페이지에서 `youtube_url` 필드가 있으면 반응형 임베드 플레이어로 자동 표시
- 지원 형식: `youtube.com/watch?v=`, `youtu.be/`, `youtube.com/shorts/`
- 관리자 기사 추가/편집 모달에 YouTube URL 입력 + 실시간 미리보기

### 온라인 문의 저장
- `contact.html` 폼 제출 시 `tables/inquiries` DB에 자동 저장
- 저장 항목: 이름, 이메일, 전화, 문의 유형, 내용, 처리 상태(신규)
- 관리자 패널 → 온라인 문의에서 전체 내역 열람·관리

---

## 📡 API 엔드포인트 (RESTful Table API)

| 테이블 | 용도 |
|--------|------|
| `tables/users` | 회원 정보 (PBKDF2 해시 비밀번호) |
| `tables/seminars` | 세미나 목록 |
| `tables/applications` | 세미나 신청 내역 |
| `tables/news` | 소식·기사 (youtube_url 필드 포함) |
| `tables/site_content` | 사이트 콘텐츠 + 세미나 카테고리(key: seminar_cat_*) + 결제/EmailJS 설정 |
| `tables/inquiries` | 온라인 문의 접수 내역 |

---

## 🔧 미구현 / 향후 개발 권장 사항

1. **EmailJS 실 연동**: emailjs.com 가입 → API Key · Service ID · Template ID 생성 후 `tables/site_content`에 저장하면 신청 확인 메일·관리자 수동 메일 즉시 활성화
2. **결제 PG 연동**: 카드 결제 실결제 처리 (아임포트/토스페이먼츠 등)
3. **비밀번호 재설정 이메일**: forgot-password.html에서 EmailJS로 인증 코드 실발송 연동 필요
4. **도메인·HTTPS**: GitHub Pages 또는 Netlify 배포 후 커스텀 도메인 연결

---

## 🔐 관리자 비밀번호 초기화

관리자 계정 비밀번호를 변경하려면 `admin-pw-reset.html` 페이지를 사용하세요.

1. 브라우저에서 `admin-pw-reset.html` 접속
2. 관리자 아이디 확인 (기본값: `admin`)
3. 새 비밀번호 입력 (기본값: `agastya-agartan2026`)
4. **비밀번호 변경 실행** 버튼 클릭
5. ✅ 완료 후 **보안을 위해 이 파일을 삭제하거나 GitHub에서 제거하세요**

---

## 🚀 GitHub 배포 및 도메인 연결 가이드

> **이 프로젝트는 완전한 정적 사이트(HTML+CSS+JS)입니다. 별도 서버 없이 GitHub Pages로 무료로 배포할 수 있습니다.**

---

### 📁 프로젝트 파일 구조 (어디에 파일을 넣어야 하나)

배포 전 파일들이 아래와 같이 구성되어 있어야 합니다:

```
agastya-website/           ← 이 폴더가 GitHub 저장소 루트
├── index.html             ← 메인 홈페이지 (필수)
├── about.html
├── philosophy.html
├── contact.html
├── seminar.html
├── seminar-apply.html
├── news.html
├── news-detail.html
├── login.html
├── register.html
├── forgot-password.html
├── mypage.html
├── admin.html
├── admin-pw-reset.html    ← 비밀번호 초기화 후 삭제 권장
├── service.html
├── service-leaf.html
├── service-reading.html
├── service-consulting.html
├── service-india.html
├── service-retreat.html
├── service-ayurveda.html
├── css/
│   └── style.css
└── js/
    └── auth.js
```

> ⚠️ **`index.html`은 반드시 루트(최상위)에 있어야** GitHub Pages가 메인 페이지로 인식합니다.

---

### 🛠 방법 1: GitHub 웹사이트에서 직접 업로드 (가장 쉬운 방법)

**준비물**: GitHub 계정 (https://github.com 에서 무료 가입)

#### 1단계 — GitHub 저장소(repository) 생성
1. https://github.com 접속 → 우상단 **+** 버튼 → **New repository**
2. 설정:
   - **Repository name**: `agastya-website` (영문, 하이픈 사용)
   - **Public** 선택 (GitHub Pages는 Public 저장소에서 무료)
   - **Add a README file** 체크 해제
3. **Create repository** 클릭

#### 2단계 — 파일 업로드
1. 생성된 저장소 페이지에서 **Add file → Upload files** 클릭
2. 파일 선택 방법:
   - **HTML 파일들**: 모든 `.html` 파일을 드래그하거나 선택
   - **css 폴더**: 폴더째로 드래그 (크롬/엣지 지원)
   - **js 폴더**: 폴더째로 드래그
3. 하단 **Commit changes** → **Commit directly to the main branch** → **Commit changes** 클릭
4. 폴더가 드래그 안 될 경우:
   - `css/style.css`를 업로드할 때 파일명에 `css/`를 수동 입력하면 자동으로 폴더 생성

> **💡 팁**: 파일이 많으면 여러 번 나눠서 업로드해도 됩니다.

#### 3단계 — GitHub Pages 활성화
1. 저장소 상단 메뉴 → **Settings** 탭 클릭
2. 왼쪽 사이드바 → **Pages** 클릭
3. **Source** 섹션에서:
   - **Deploy from a branch** 선택
   - Branch: **main** 선택
   - 폴더: **/ (root)** 선택
4. **Save** 클릭
5. 잠시 기다리면 상단에 배포된 URL이 표시됩니다:
   ```
   Your site is live at https://[내아이디].github.io/agastya-website/
   ```

---

### 💻 방법 2: Git 명령어 사용 (더 편리한 방법)

**준비물**: Git 설치 (https://git-scm.com/downloads)

```bash
# 1. 프로젝트 폴더로 이동
cd /path/to/agastya-website

# 2. Git 초기화
git init

# 3. 모든 파일 추가
git add .

# 4. 첫 번째 커밋
git commit -m "한국 아가스티아 협회 웹사이트 초기 배포"

# 5. GitHub 원격 저장소 연결 (위 1단계에서 만든 저장소 URL로 교체)
git remote add origin https://github.com/[내아이디]/agastya-website.git

# 6. 업로드 (push)
git branch -M main
git push -u origin main
```

이후 파일 수정 시 업데이트:
```bash
git add .
git commit -m "수정 내용 설명"
git push
```

---

### 🌐 4단계 — 커스텀 도메인 연결 (선택사항)

자체 도메인(예: `agastya-kr.com`)을 사용하려면:

**① 도메인 구매**
- 국내: 가비아(gabia.com), 닷홈(dothome.co.kr), 카페24(cafe24.com)
- 해외: Namecheap(namecheap.com), Google Domains

**② DNS 레코드 설정** (구매한 도메인 관리 패널에서)
```
타입      이름(호스트)    값(목적지)
A         @               185.199.108.153
A         @               185.199.109.153
A         @               185.199.110.153
A         @               185.199.111.153
CNAME     www             [내아이디].github.io
```

**③ GitHub에서 커스텀 도메인 등록**
1. 저장소 → **Settings → Pages**
2. **Custom domain** 입력란에 도메인 입력 (예: `agastya-kr.com`)
3. **Save** 클릭
4. **Enforce HTTPS** 체크박스 활성화 (DNS 전파 후 약 24시간 소요)

> **DNS 전파**: 설정 후 최대 24~48시간 기다려야 접속됩니다. 대부분 1~2시간 내 완료.

---

### ✅ 배포 후 체크리스트

- [ ] `https://[내아이디].github.io/agastya-website/` 접속 확인
- [ ] 각 페이지 링크 정상 작동 확인
- [ ] 관리자 페이지(`admin.html`) 접속 확인
- [ ] `admin-pw-reset.html` 실행하여 관리자 비밀번호 `agastya-agartan2026`으로 설정
- [ ] **설정 완료 후 `admin-pw-reset.html` 파일 삭제** (보안)
- [ ] EmailJS 설정 (관리자 페이지 → 결제·이메일 설정)

---

### ⚠️ 주의사항

| 항목 | 내용 |
|------|------|
| 저장소 공개 여부 | Public이어야 GitHub Pages 무료 사용 가능 (Private은 유료) |
| 파일 위치 | `index.html`은 반드시 저장소 루트(최상위)에 위치 |
| 대소문자 | 파일명은 대소문자 구분됨 (예: `Admin.html` ≠ `admin.html`) |
| 용량 | 저장소 최대 1GB, 월 100GB 트래픽 (무료 플랜) |
| REST API | 이 프로젝트의 데이터 저장은 GenSpark REST API를 사용 — GitHub Pages와 별개 서비스 |

---

## 📦 기술 스택
- HTML5 / CSS3 / Vanilla JavaScript (ES2020+)
- Web Crypto API (PBKDF2 비밀번호 해싱)
- RESTful Table API (데이터 영속화)
- Daum Postcode API (주소 검색)
- EmailJS (이메일 발송)
- Google Maps Embed API
- Noto Serif KR / Noto Sans KR (Google Fonts)
