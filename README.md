# 🦖 공룡 게임 (Dino Game)

크롬 공룡 게임을 재해석한 브라우저 기반 게임입니다.

## 📁 프로젝트 구조

```
dino-game/
├── index.html              # 메인 HTML 파일
├── css/
│   └── style.css          # 스타일시트
├── js/
│   ├── main.js            # 진입점 및 이벤트 핸들링
│   ├── config.js          # 게임 설정값
│   ├── gameManager.js     # 게임 로직 관리
│   ├── player.js          # 플레이어 클래스
│   ├── obstacle.js        # 장애물 클래스
│   └── renderers/         # 렌더링 모듈
│       ├── backgroundRenderer.js    # 배경 렌더링
│       ├── dinoRenderer.js         # 공룡 캐릭터 렌더링
│       ├── marioRenderer.js        # 마리오 캐릭터 렌더링
│       ├── desertObstacleRenderer.js  # 사막 장애물
│       ├── oceanObstacleRenderer.js   # 바다 장애물
│       └── cityObstacleRenderer.js    # 도시 장애물
└── README.md              # 프로젝트 문서
```

## 🎮 게임 기능

### 캐릭터
- 🦖 공룡(초록색)
- 🦕 공룡(핑크색)
- 👨 마리오

### 난이도
- 😊 쉬움: 속도 느림, 점프력 강함
- 😎 중간: 기본 설정
- 🔥 어려움: 속도 빠름, 점프력 약함

### 스테이지 테마
- 🏜️ **사막**: 기본 스테이지, 선인장 장애물
- 🌊 **바다**: 일정 점수 도달 시 언락, 상어 장애물
- 🏙️ **도시**: 더 높은 점수 달성 시 언락, 총알 장애물

## 🎯 조작법

- **스페이스바** 또는 **↑ 화살표**: 점프
- **화면 터치/클릭**: 점프 (모바일/태블릿 지원)

## 🚀 실행 방법

1. `index.html` 파일을 웹 브라우저로 열기
2. 또는 로컬 서버 실행:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # 브라우저에서 http://localhost:8000 접속
   ```

## 📦 기술 스택

- **HTML5 Canvas**: 게임 렌더링
- **JavaScript ES6 Modules**: 모듈화된 코드 구조
- **CSS3**: 반응형 UI 디자인
- **LocalStorage**: 최고 점수 저장

## 🏗️ 아키텍처

### 모듈 구조
- **config.js**: 게임 상수 및 설정값 중앙 관리
- **gameManager.js**: 게임 상태, 점수, 충돌 감지 등 핵심 로직
- **player.js**: 플레이어 객체 관리 (점프, 중력 등)
- **obstacle.js**: 장애물 생성 및 이동
- **renderers/**: 각 요소별 렌더링 로직 분리
  - 배경, 캐릭터, 장애물별 독립적인 렌더러

### 설계 원칙
- **관심사의 분리**: 렌더링, 로직, 데이터 분리
- **단일 책임 원칙**: 각 클래스가 하나의 역할만 수행
- **확장성**: 새로운 캐릭터/테마 추가 용이

## 🎨 커스터마이징

### 새로운 캐릭터 추가
1. `config.js`의 `CHARACTERS`에 설정 추가
2. 해당 렌더러 파일 생성 또는 기존 렌더러 확장

### 새로운 테마 추가
1. `config.js`의 `THEMES`에 테마 추가
2. `backgroundRenderer.js`에 배경 렌더링 함수 추가
3. 장애물 렌더러 생성

## 📝 라이선스

이 프로젝트는 교육 목적으로 제작되었습니다.

## 🤝 기여

버그 제보 및 기능 제안을 환영합니다!
