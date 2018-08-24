## Index

### <a href="#login-page">1. Login Page</a>

### <a href="#main-page">2. Main Page</a>

### <a href="#board-page">3. Board Page</a>


<a name="login-page"><h1>Login Page</h1></a> 

<img width="494" alt="2018-08-24 3 13 28" src="https://user-images.githubusercontent.com/17852124/44543930-e9b2e000-a74b-11e8-8433-6b8a3ef2a549.png">


로그인 할 수 있는 ID (password 공통 : password1)
1. example1@woowahan.com
2. example2@woowahan.com
3. example3@woowahan.com
4. example4@woowahan.com

로그인 실패시 해당 input field 에 실패 메세지가 보여짐

로그인 성공시 Main Page 로 이동

회원가입기능또한 로그인과 마찬가지의 기능이 들어가있다. 

하지만 현재 팀원 초대 기능이 없기 때문에 사용자간 상호 작용 확인을 위해서는 로그인 할 수 있는 아이디로 들어가는 것을 권장함.

# Main Page

로그인 후 메인 페이지에서 팀을 만들고, 팀 내에서 보드를 생성할 수 있다.

## Side Bar

자신이 속한 팀을 확인할 수 있으며 새로 팀을 만들 수 있다. 생성한 팀은 즉각적으로 side bar와 board summary에 반영된다.


## Board Summary

## 공통 상단바

<img width="842" alt="2018-08-24 3 18 03" src="https://user-images.githubusercontent.com/17852124/44544138-6645be80-a74c-11e8-928c-7eb370ad05e1.png">

1. Board 전체 보기

2. Home 버튼

3. 좌 상단 버튼들

    - 마이페이지 (준비 중)

    - 알람

        여러가지 알림 사항에 대해 실시간으로 알림을 준다. 현재는 Board, Task, Card 의 생성에 대한 알림을 준다.

    - 로그아웃

        버튼을 누르면 로그아웃이 된다.
        

# Board Page

보드 페이지에서는 1. 유저간 채팅을 할 수 있고, 2. Task를 생성할 수 있고, 3. Task 내에 Card를 생성할 수 있다.

보드 페이지는 웹 소켓으로 구현되어 같은 페이지에 있는 모든 유저에게 실시간으로 변경사항이 반영된다. 

## Task 와 Card


## 달력

## 채팅
