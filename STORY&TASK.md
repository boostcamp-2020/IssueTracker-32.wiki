

## 사용자

### 로그인
1. UI 구현
- 깃헙 로그인 버튼
- 이미 발행한 OAuth 토큰이 있는 경우 이 화면은 생략하고 바로 이슈 목록 화면을 표시
2. GitHub OAuth
- passport.js 패스포트 initial setting(github stragety , jwt stragety)
- auth middle ware로 인증 제공
- jwt로 cookie 로 저장
3. 로그인 / 회원가입 (보류)

## 이슈

1. DB Schema 만들기 (ERD)
- USER, ISSUE 테이블 + (라벨, 마일스톤 어떻게 관리할 지)

### 이슈 목록 조회, 필터링
1. UI 구현
- 검색창 (검색 기능은 제외하고 UI만)
    - 필터링 하는 조건들이 검색창에 뜨게
- 이슈 리스트
    - 전체 리스트 목록
    - 추가 필터 토글 및 팝업 창(체크 박스 하나라도 선택 시 mark as로 변경 및 해당 팝업창 포함)
    - 체크박스
- 라벨 버튼
- 마일스톤 버튼

2. API 구현 (조회, 쿼리 사용하여 필터링)
- 기본 요청 시 (opened 조회)
- 그 외에 필터들은 쿼리스트링으로(+ 시간 나면 페이지네이션까지)

### 이슈 생성
1. UI 구현
- Assignees, Labels, Milestone 선택 사이드바 (클릭 시 작은 모달 형태로 띄워줌)
- Assignees, Labels, Milestone 선택 시 API Fetch 해서 정보 가져오기 (비동기 요청 로딩중에는 spinner 동작)
- 이슈 등록 Form (제목, 댓글 입력 Form)
- Assignees 의 경우 DB에 등록된 모든 유저 보여주기
- Labels 는 현재 등록된 모든 Label(Label 종류별로 다른 색상)
- 각 이슈별로 특정 Milestone 에 등록하며 현재 상태를 progress bar 로 보여줌 
- 이슈 생성, 등록 취소 버튼

2. API 구현
- Assignees, Labels, Milestones 조회 API
- 이슈 등록 API
- 댓글 등록 API (이슈 등록과 댓글 등록을 따로 분리할 경우)

### 이슈 상세정보 조회
1. UI 구현
 - 이슈 상태 (opened or closed)
 - 이슈 제목 수정 버튼
 - 이슈 상태 변경 버튼 (close or reopen)
 - Assignees, Labels, Milestone 선택 사이드바
 - 코멘트
 - 코멘트 입력 창 
 - 코멘트 생성 버튼
 - 코멘트 수정 버튼
3. API 구현
 - 이슈 상태 수정 변경 (opened or closed)
 - 이슈 assign , label , milestone 추가, 변경, 삭제
 - 이슈 제목 수정 
 - 코멘트 생성 , 수정 , 삭제 

## 레이블

### 레이블 목록
1. UI 구현
- 레이블/마일스톤 변경 버튼
- 레이블 목록 테이블
- new label 버튼 / 클릭 시 레이블 추가 영역 생성
    - 라벨 프리뷰 구현
    - 라벨 이름/설명/칼라 입력 폼
    - cancle 버튼
    - create 버튼
2. API 구현
- 레이블 목록 조회 / 레이블 추가 , 수정 , 삭제

## 마일스톤
1. UI 구현
- open / closed milestone 탭 bar
- milestone 리스트
- milestone / labels 탭 bar
- 새로운 milestone 등록 버튼
- 각 milestone 리스트에는 현재 진행 상황 open, closed 된 이슈 개수, due date, 세부 내용 보여줌 (edit, close, delete 버튼도 있음)


2. API 구현
- milestone 조회 API
- milestone 생성 API
- milestone 수정 API