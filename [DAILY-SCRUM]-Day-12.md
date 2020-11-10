### 어제 한 일
- Issue 필터링 API 구현(진행중)
- seeder 부분 오류 수정
- Issue 목록 페이지 구현
  - label 목록 받아와 LabelList, LabelItem 으로 나누어 렌더링
  - IssueItem 하단 서브텍스트 생성 함수 구현
  - custom filter 버튼 구현
  - label, milestone, open/closed 아이콘 추가
- 글로벌 css 적용

### 오늘 할 일
- Issue 목록 페이지 구현
  - Label, Milestone filter model 재사용 가능하도록 커스텀 구현
  - Label, Milestone, Open/Closed 갯수 표현
  - (추가)IssueItem 하단 Milestone 표시
- Issue 추가 페이지 구현
  - comment 작성 컴포넌트 구현
  - 오른쪽 필터링 탭 컴포넌트 구현
- Open/Closed, Label, Milestone 갯수 API 구현 (ex /label/count, /issue/count/open)
