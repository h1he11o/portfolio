# 오승재 포트폴리오

GitHub: https://github.com/h1he11o

## 코디 피팅 — 옷 코디를 만들어 공유하는 웹서비스

웹서비스설계 Term Project (2인 팀, 2026년 12월)

### 프로젝트 소개

옷을 살 때 여러 상품이 서로 어울리는지 한 화면에서 보기 위한 서비스이다. 상의·하의·신발 사진을 모아 코디를 만들고, 다른 회원과 공유한다.

### 주요 기능

- 코디 만들기: 임시저장 → 공개 또는 비공개
- 공개 코디 목록, 검색·정렬·태그 필터, 좋아요, 가져오기
- 관리자의 코디 숨김과 다시 공개
- AI 피팅 사진 생성과 AI 배경 제거 (Gemini API, 선택 기능)
### 사용 기술

| 영역 | 기술 |
| --- | --- |
| 백엔드 | Spring Boot, Spring Security(JWT), Spring Data JPA |
| DB | H2 |
| 프론트엔드 | React, TypeScript, Vite |
| 테스트 | JUnit 5, Vitest |
| 배포 | JCloud(Ubuntu), 단일 jar, systemd |

### 내 역할과 기여

2인 팀에서 아래 부분을 맡았다. 개발에는 Claude Code(AI)를 함께 사용했다.

- 내 체형 저장·수정·삭제와 평균 체형
- AI 피팅 개선(사진 저장, 체형 반영), AI 배경 제거
- 프로필, 태그, 검색, 액세서리, 편집 화면과 기본 옷 목록 화면 개편
- 관리자 화면, 내 코디 "더 보기"
- 로그인 제한과 사진 주소의 보안 수정
- 관련 테스트와 화면 확인

[내가 작성한 커밋](https://github.com/ilililil-gif/TermProject/commits/main/?author=h1he11o)

### 실행 화면

코디 편집

![코디 편집 화면](images/editor.png)

공개 코디 목록

![공개 코디 목록](images/feed.png)

AI 피팅 결과

![AI 피팅 결과](images/ai.png)

관리자 화면

![관리자 화면](images/admin.png)

화면 속 상품 사진의 저작권은 각 브랜드와 무신사에 있으며 수업 시연용으로만 사용했다.

### 시연 영상

[시연 영상 보기](https://drive.google.com/file/d/1QFuByToXzUeoQtAw2fOEw6HEzZtK1lLV/view?usp=drive_link)

### 코드 주소

https://github.com/ilililil-gif/TermProject

### 실행 방법

필요한 것: Git, JDK 17 이상, Node.js 22.22.2 이상 또는 24.15 이상

**1. 코드 받기**

```powershell
git clone https://github.com/ilililil-gif/TermProject.git
```

**2. 백엔드 실행 (터미널 1, 8080 포트)**

예시 계정을 만들 비밀번호를 정해서 넣는다. 8자 이상이어야 한다.

```powershell
cd TermProject/backend
$env:SEED_USER_PASSWORD='<사용자 비밀번호>'
$env:SEED_ADMIN_PASSWORD='<관리자 비밀번호>'
.\gradlew.bat bootRun
```

**3. 프론트 실행 (터미널 2, 5173 포트)**

```powershell
cd TermProject/frontend
npm install
npm run dev
```

**4. 접속**

`http://localhost:5173`을 열고 `user1`, `user2`(일반) 또는 `admin`(관리자)으로 로그인한다. 예시 상품과 공개 코디가 자동으로 들어 있다.

**테스트**

```powershell
cd TermProject/backend; .\gradlew.bat test
```

```powershell
cd TermProject/frontend; npm test -- --run
```

macOS·Linux 명령, AI 기능 설정(`GEMINI_API_KEY`), 배포 방법은 [저장소 README](https://github.com/ilililil-gif/TermProject#readme)에 있다.
