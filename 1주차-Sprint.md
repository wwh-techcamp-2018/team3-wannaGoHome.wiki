## 페이지 구현 우선순위
0. 공통 페이지
1. 회원가입/로그인
2. 메인 페이지
3. 보드 페이지
------------------이번주
4. 카드 세부 페이지
5. 팀 메인화면
6. 마이 페이지

## 페이지 별 세부 기능
0. 공통(상단바)
	- 레이아웃 작성(버튼 넣기/ 반응형으로 만들기)
	- 알림

1. 회원가입/로그인
	- validation
	- message properties
	- argument resolver(@LoginUser)
	- password Encoder
	- regex validation
	- input form에 focus 주기
	- form태그 적용

2. 메인 페이지
	- 사이드바(+공통 레이아웃 작성)
		- 팀 만들기/ 모든 팀 보여주기 등
	- board summary
		- 모든 보드 보여주기
		- recent view는 DB에

3. 보드 페이지
	- task CRUD
	- 상단 팀원관리/ 보드관리
	- card CRUD
	- activity
	- chatting
	- 카드 필터링
	- 달력 기능

