<img src="docs/footer_logo.png" alt="돌하루팡 로고" width="150" />

# 🚗 돌하루팡 리뉴얼 (Caring)

> **여행의 첫 단계, 렌트카 예약을 쉽고 직관적으로**<br>
> 제주 렌트카 가격비교 서비스 돌하루팡의 화면 구조와 정보 위계를 재설계한 UX/UI 리뉴얼 프로젝트입니다.

## 📋 프로젝트 정보

| 항목       | 내용                                       |
| -------- | ---------------------------------------- |
| 기간      | 2026.10.01 ~ 2026.10.06 (약 1주)          |
| 팀 구성   | 4명 (UI/UX 디자인 및 담당 화면 퍼블리싱) |
| 담당      | UI/UX 디자인 및 웹 퍼블리싱 (공통 헤더·푸터, 이벤트, FAQ, 리뷰 페이지) |
| 배포링크     | [https://114soyeon.github.io/caring](https://114soyeon.github.io/caring) |

### 1. 기획의도

렌트카·숙소·혜택 정보가 화면마다 흩어져 있어 사용자가 필요한 정보를 한눈에 비교하고 예약하기 어려운 문제에서 출발했습니다.

헤더·푸터와 화면별 레이아웃의 정보 위계를 재설계해, 필요한 정보를 직관적으로 탐색하고 예약까지 이어질 수 있도록 개선했습니다.

### 2. 프로젝트 목표

- 헤더·푸터 공통화로 페이지 간 UI 일관성 확보
- 렌트카·숙소·혜택 콘텐츠의 정보 위계 재설계
- 카테고리 탭·아코디언·페이지네이션을 통한 콘텐츠 탐색 개선
- 사용자 입력값 이스케이프 처리를 통한 안전한 화면 렌더링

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
#### 기존 7개 메뉴를 4개로 재구성해 탐색 구조를 단순화했습니다.

- 렌트카·최저가 숙소·혜택 및 이벤트·이용가이드 중심으로 메뉴 재구성
- CSS `:hover`를 활용한 이용가이드 하위 메뉴 구현
- 고객지원·약관·사업자 정보 중심으로 푸터 정보 재정리
- 공통 스타일을 적용해 페이지 간 UI 일관성 유지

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
#### 카드형 그리드로 이벤트 정보를 한눈에 비교할 수 있도록 개선했습니다.

- 세로 배너 나열 방식에서 썸네일과 제목을 활용한 3열 카드 그리드로 변경
- `event.css`를 활용해 이벤트 페이지의 스타일 일관성 확보
- 히어로 영역과 페이지 타이틀을 추가하고 목록 영역 분리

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
#### 카테고리와 아코디언을 활용해 필요한 질문을 빠르게 찾도록 개선했습니다.

- 상단 가로형 9개 카테고리를 좌측 사이드바 4개 카테고리로 재구성
- 이벤트 위임을 활용한 카테고리별 질문 필터링 구현
- 한 번에 하나의 질문만 펼쳐지도록 아코디언 동작 구현
- `faq-data.js`를 활용한 질문 데이터 관리
- 페이지당 10개씩 표시하는 페이지네이션 구현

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
#### 다양한 조건으로 리뷰를 탐색하고 비교할 수 있도록 구성했습니다.

- 업체·차종·별점·사진 포함 여부를 조합한 필터 구현
- 최신순·별점순 정렬 기능 구현
- `review-data.js`를 활용한 리뷰 데이터 관리 및 렌더링
- `escapeHtml()`을 적용해 리뷰 본문의 HTML 특수문자 이스케이프 처리
- 페이지당 10개씩 페이지네이션 구현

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

### 공통 헤더·푸터 병합 과정에서 발생한 작업물 충돌

<table>
  <tr>
    <td width="150"><b>S (Situation)</b><br>문제 상황</td>
    <td>
      <ul>
        <li>공통 헤더와 푸터를 다른 페이지에 적용하는 과정에서 일부 화면이 기존 의도와 다르게 표시됨</li>
        <li>공통 작업물을 커밋하는 과정에서 다른 팀원의 페이지 작업까지 함께 포함되는 문제 발생</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="150"><b>T (Task)</b><br>해결 과제</td>
    <td>
      <ul>
        <li>모든 페이지에 공통 헤더와 푸터가 동일하게 적용되도록 수정</li>
        <li>공통 작업물과 개별 페이지 작업물의 변경 사항을 구분해 관리</li>
      </ul>
  </td>
  </tr>
  <tr>
    <td width="150"><b>A (Action)</b><br>해결 과정</td>
    <td>
      <ul>
        <li>각 담당 페이지에 적용된 헤더·푸터 상태 확인</li>
        <li>브랜치별 변경 파일과 작업 범위를 확인한 후 필요한 수정 사항 병합</li>
        <li>페이지별 적용 상태를 점검하며 공통 UI 수정 사항 반영</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="150"><b>R (Result)</b><br>해결 결과</td>
    <td>
      <ul>
        <li>모든 페이지에 공통 헤더·푸터를 일관되게 적용</li>
        <li>공통 파일의 변경 사항이 전체 페이지에 영향을 줄 수 있음을 이해</li>
        <li>커밋 전 변경 파일과 작업 범위를 확인하는 습관 형성</li>
      </ul>
    </td>
  </tr>
</table>
