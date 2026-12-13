<img src="docs/footer_logo.png" alt="돌하루팡 로고" width="150" />

# 🚗 돌하루팡 리뉴얼 (Caring)

> **여행의 첫 단계, 렌트카 예약을 더 넓고 단순하게**<br>
> 제주 렌트카 가격비교 서비스 돌하루팡의 화면 구조와 정보 위계를 다시 설계한 TEAM 카링 UX/UI 리뉴얼 프로젝트

## 📋 프로젝트 정보

| 항목       | 내용                                       |
| -------- | ---------------------------------------- |
| 기간      | 2026.10.01 ~ 2026.10.06 (약 1주)          |
| 팀 구성   | 4명 (UI/UX 디자인, 맡은 화면 직접 퍼블리싱) |
| 담당      | UX/UI 리뉴얼 · 담당 화면 퍼블리싱 (헤더·푸터, 이벤트, FAQ, 리뷰) |
| 배포링크     | [https://114soyeon.github.io/caring](https://114soyeon.github.io/caring) |

### 1. 기획의도

렌트카 · 숙소 · 혜택 정보가 화면마다 흩어져 있어 한눈에 비교하고 예약하기 어려운 문제에서 출발했습니다.

헤더 · 푸터와 화면별 레이아웃의 정보 위계를 다시 설계해, 한 화면에서 비교하고 바로 예약할 수 있도록 기획했습니다.

### 2. 프로젝트 목표

- 헤더 · 푸터 공통화로 모든 화면 형태 통일
- 렌트카 · 숙소 · 혜택 정보의 정보 위계 재설계
- 카테고리 탭 · 아코디언 · 페이지네이션으로 콘텐츠 탐색 개선
- 사용자 입력 이스케이프로 안전한 화면 렌더링

### 3. 개발환경

<table>
  <tr>
    <th>구분</th>
    <th>기술</th>
  </tr>
  <tr>
    <td>💻 Frontend</td>
    <td nowrap><img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5" height="20" /> <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3" height="20" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" height="20" /></td>
  </tr>
  <tr>
    <td>🎨 Design</td>
    <td nowrap><img src="https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white" alt="Figma" height="20" /></td>
  </tr>
  <tr>
    <td>🚀 Deployment</td>
    <td nowrap><img src="https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white" alt="GitHub Pages" height="20" /></td>
  </tr>
  <tr>
    <td>🤝 Collaboration</td>
    <td nowrap><img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git" height="20" /> <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" alt="GitHub" height="20" /> <img src="https://img.shields.io/badge/Slack-4A154B?logo=slack&logoColor=white" alt="Slack" height="20" /></td>
  </tr>
</table>

<details>
<summary>📁 폴더 구조</summary>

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

</details>

## 🛠️ 담당 페이지

### 1. 공통 헤더 · 푸터

- **Header** 메뉴 9개 → 렌트카 · 최저가 숙소 · 혜택 및 이벤트 · 이용가이드 4개로 축약
- **구현** 한 줄 헤더, 이용가이드 하위 메뉴는 CSS `:hover`로 전개
- **Footer** 서비스 · 지역 메뉴 → 고객지원 · 약관 · 사업자 정보 중심으로 간결하게

<table>
  <tr>
    <th></th>
    <th>Before</th>
    <th>After</th>
  </tr>
  <tr>
    <th>Header</th>
    <td><img src="docs/before_header.png" alt="공통 헤더 Before" width="100%" /></td>
    <td><img src="docs/after_header.png" alt="공통 헤더 After" width="100%" /></td>
  </tr>
  <tr>
    <th>Footer</th>
    <td><img src="docs/before_footer.png" alt="공통 푸터 Before" width="100%" /></td>
    <td><img src="docs/after_footer.png" alt="공통 푸터 After" width="100%" /></td>
  </tr>
</table>

### 2. 혜택 및 이벤트

- **카드 그리드** 세로 배너 나열 → 썸네일 + 제목 3열로 한 화면 비교
- **구현** 카드형 그리드 마크업, 공통 스타일(`event.css`)로 페이지 간 형태 통일
- **페이지네이션** 히어로 · 페이지 타이틀 추가, 목록 분리

<table>
  <tr>
    <th>Before</th>
    <th>After</th>
  </tr>
  <tr>
    <td><img src="docs/before_event.png" alt="혜택 및 이벤트 Before" width="100%" /></td>
    <td><img src="docs/event.png" alt="혜택 및 이벤트 After" width="100%" /></td>
  </tr>
</table>

### 3. 이용가이드 — 자주 묻는 질문

- **카테고리 탭** 상단 가로 9개 → 좌측 사이드바 4개(전체 · 렌터카 · 숙소 · 공통)
- **아코디언** 누른 질문만 펼쳐짐 (한 번에 하나)
- **구현** 이벤트 위임 + 클래스 변경 필터, `faq-data.js` 41건 · 10개씩 페이지네이션

<table>
  <tr>
    <th>Before</th>
    <th>After</th>
  </tr>
  <tr>
    <td><img src="docs/before_faq.png" alt="자주 묻는 질문 Before" width="100%" /></td>
    <td><img src="docs/faq.png" alt="자주 묻는 질문 After" width="100%" /></td>
  </tr>
</table>

### 4. 이용가이드 — 고객 만족 리뷰

- **필터 · 정렬** 업체 · 차종 · 별점 · 사진을 사이드바에서 조합, 최신순/별점순
- **구현** `review-data.js` 119건 관리, 카드 그리드 + 9개씩 페이지네이션
- **보안** 본문은 `escapeHtml()`로 이스케이프

<table>
  <tr>
    <th>Before</th>
    <th>After</th>
  </tr>
  <tr>
    <td><img src="docs/before_review.png" alt="고객 만족 리뷰 Before" width="100%" /></td>
    <td><img src="docs/review.png" alt="고객 만족 리뷰 After" width="100%" /></td>
  </tr>
</table>

## 🔍 트러블 슈팅

### 1. 공통 헤더 · 푸터가 다른 페이지에서 깨짐

<table>
  <tr>
    <td width="170"><b>S (Situation)</b> 문제 상황</td>
    <td>
      <ul>
        <li>헤더와 푸터를 공통으로 작업했는데, 다른 팀원의 페이지에서 깨져 보임</li>
        <li>공통 작업을 올리면서 다른 페이지 작업물까지 함께 커밋되어 파일이 꼬임</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="170"><b>T (Task)</b> 해결 과제</td>
    <td>
      <ul>
        <li>모든 페이지에 같은 헤더 · 푸터가 반영되도록 공통 부분 바로잡기</li>
        <li>담당한 작업물이 섞이지 않게 올리기</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="170"><b>A (Action)</b> 해결 과정</td>
    <td>
      <ul>
        <li>각자 담당 페이지에 작업한 헤더 · 푸터가 살아 있는지 확인</li>
        <li>메인 작업물을 브랜치로 받고 다시 올리는 과정 반복</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="170"><b>R (Result)</b> 해결 결과</td>
    <td>
      <ul>
        <li>모든 페이지의 헤더와 푸터를 바로잡음</li>
        <li>공통 파일은 작은 실수도 전체에 퍼진다는 점을 확인 → 올리기 전 내 작업만 들어갔는지 확인하는 습관</li>
      </ul>
    </td>
  </tr>
</table>
