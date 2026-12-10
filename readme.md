<img src="docs/footer_logo.png" alt="돌하루팡 로고" width="220" />

# 돌하루팡 리뉴얼

**TEAM 카링** · UX/UI 리뉴얼 프로젝트

**여행의 첫 단계, 렌트카 예약을 더 넓고 단순하게**  
제주 렌트카 가격비교 서비스 돌하루팡의 화면 구조와 정보 위계를 다시 설계

[https://114soyeon.github.io/caring](https://114soyeon.github.io/caring)

## 프로젝트 정보

| 구분      | 내용                                        |
| --------- | ------------------------------------------- |
| 기간      | 2026.10.01 ~ 2026.10.06 (약 1주)            |
| 팀 구성   | 4명 (UI/UX 디자인, 맡은 화면 직접 퍼블리싱) |

### 개발환경

| 구분         | 사용 기술                    |
| ------------ | ---------------------------- |
| Frontend     | HTML, CSS, JavaScript        |
| Design       | Figma                        |
| Collaboration| Git, GitHub, Slack           |
| 배포         | GitHub Pages                 |

### 폴더 구조

```
caring
├─ index.html   # 메인
├─ cars.html    # 렌트카
├─ stays.html   # 최저가 숙소
├─ event.html   # 혜택 및 이벤트
├─ faq.html     # 자주 묻는 질문
├─ review.html  # 고객 만족 리뷰
├─ css          # 공통 스타일, 화면별 스타일
├─ js           # 공통 기능, 화면별 기능, 차량·질문·리뷰 데이터
├─ images       # 로고, 아이콘, 화면별 이미지
└─ docs         # README 화면 캡처
```

## 담당 페이지

### 1. 공통 헤더, 푸터(메인 화면 캡처로 헤더·푸터 변경 전후 비교)

| Before | After |
| ------ | ----- |
| <img src="docs/before_main.png" alt="공통 헤더·푸터 Before" width="100%" /> | <img src="docs/main.png" alt="공통 헤더·푸터 After" width="100%" /> |

- 헤더 : 로고 + 핵심 메뉴 4개, 이용가이드에 마우스를 올리면 하위 메뉴
- 구현 : 하위 메뉴는 CSS `:hover`로 전개

### 2. 혜택 및 이벤트

| Before | After |
| ------ | ----- |
| <img src="docs/before_event.png" alt="혜택 및 이벤트 Before" width="100%" /> | <img src="docs/event.png" alt="혜택 및 이벤트 After" width="100%" /> |

- 이벤트 목록 : 진행 중인 이벤트를 썸네일과 제목으로 표시
- 구현 : 이벤트 항목은 카드형 그리드 마크업으로 직접 작성해 한 화면에서 비교, 카테고리 탭과 공통 스타일(`event.css`)로 다른 페이지와 형태 통일

### 3. 이용가이드

#### 자주 묻는 질문

| Before | After |
| ------ | ----- |
| <img src="docs/before_faq.png" alt="자주 묻는 질문 Before" width="100%" /> | <img src="docs/faq.png" alt="자주 묻는 질문 After" width="100%" /> |

- 카테고리 탭(전체·렌터카·숙소·공통), 누른 질문만 펼쳐지는 목록
- 구현 : 목록 한 곳에 이벤트 위임을 걸어 아코디언 처리(한 번에 하나만 열림), 탭은 클래스 변경으로 필터, 질문 41건은 `faq-data.js`에 분리하고 10개씩 페이지네이션

#### 고객 만족 리뷰

| Before | After |
| ------ | ----- |
| <img src="docs/before_review.png" alt="고객 만족 리뷰 Before" width="100%" /> | <img src="docs/review.png" alt="고객 만족 리뷰 After" width="100%" /> |

- 업체, 정렬, 차종, 별점, 사진 리뷰로 골라 보기
- 구현 : 리뷰 119건을 `review-data.js`에서 관리, 업체 목록은 데이터에서 자동 생성하고 차종·별점·사진 조건과 정렬(최신순/별점순)을 조합해 필터, 9개씩 페이지네이션 · 본문은 `escapeHtml()`로 이스케이프

## 트러블 슈팅

### 공통 헤더 · 푸터가 다른 페이지에서 깨짐

**어려웠던 점**

- 헤더와 푸터를 공통으로 작업했는데, 다른 팀원의 페이지에서 깨져 보였다. 공통 작업을 올리는 과정에서 다른 페이지 작업물까지 함께 커밋되어 파일이 꼬인 상태였다.

**해결 방법**

- 각자 담당한 페이지에는 작업한 헤더와 푸터가 살아 있는 것을 확인했다. 메인에 있는 작업물을 브랜치로 받고 다시 올리는 과정을 반복해 모든 페이지의 헤더와 푸터를 바로잡았다.

**배운 점**

- 여러 사람이 같이 쓰는 부분은 작은 실수도 모든 페이지에 퍼진다. 올리기 전에 내 작업만 들어갔는지 확인해야 한다.
