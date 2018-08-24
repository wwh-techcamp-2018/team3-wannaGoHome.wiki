## Index

### <a href="#intro">0. 서비스 설명 및 시나리오 

### <a href="#login-page">1. Login Page</a>

### <a href="#main-page">2. Main Page</a>

### <a href="#board-page">3. Board Page</a>


<a name="intro"><h1>서비스 설명 및 시나리오</h1></a> 
Trello와 같은 일정 관리 서비스로, 같은 팀의 사람들이 보드 내에서 일정을 관리하고 협업할 수 있는 툴이다. 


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
![](https://user-images.githubusercontent.com/19780879/44565447-24943280-a7a3-11e8-9922-89a5b072708e.png)

로그인 후 메인 페이지에서 팀을 만들고, 팀 내에서 보드를 생성할 수 있다. 이미 존재하는 팀에서 보드를 생성할 수도 있으며 새로 팀을 생성한 후 보드를 생성할 수도 있다. 

## Side Bar
<img width="300" alt="2018-08-24 3 18 03" src="https://user-images.githubusercontent.com/19780879/44565507-63c28380-a7a3-11e8-8c0b-f2914af8b201.png">

자신이 속한 팀을 확인할 수 있으며 새로 팀을 만들 수 있다. 생성한 팀은 즉각적으로 side bar와 board summary에 반영된다.

## Board Summary
![](https://user-images.githubusercontent.com/19792798/44566268-8c4c7c80-a7a7-11e8-9d74-500c8e4b75aa.png)

자신이 속한 팀의 보드 내용을 보여준다. 또한 Create new board 버튼을 클릭하여 새로운 보드를 만들 수 있다.

![](https://user-images.githubusercontent.com/19792798/44566366-20b6df00-a7a8-11e8-948e-a4debfd1eb47.png)
보드를 생성하는 화면에서는 보드명(최대 20글자), 보드 바탕색, 팀을 골라서 보드를 생성할 수 있다.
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

## 알람
<img width="300" src="https://user-images.githubusercontent.com/17852124/44567829-2532c600-a7af-11e8-86f0-adedbd42aed9.png">

Board, Task, Card 의 생성에 대한 알림을 준다. 더보기 버튼을 누르면 이전 알림에 대한 내용을 추가적으로 볼 수 있다.


# Board Page
![](https://user-images.githubusercontent.com/19780879/44565553-aedc9680-a7a3-11e8-9a68-119eabe9fca7.png)

보드 페이지에서는 

1. 유저간 채팅을 할 수 있고

2. Task를 생성할 수 있고

3. Task 내에 Card를 생성할 수 있다.

보드 페이지는 웹 소켓으로 구현되어 같은 페이지에 있는 모든 유저에게 실시간으로 변경사항이 반영된다. 

## Task 와 Card

Task와 Card는 drag & drop으로 자유롭게 이동할 수 있다. 

다만 아직 삭제 기능이 구현되지 않았기 때문에, 생성 및 이동은 가능하나 삭제는 불가하다.

## 달력
![](https://user-images.githubusercontent.com/19780879/44565638-1e528600-a7a4-11e8-9097-46268a11efe5.png)

Due date가 존재하는 카드에 대해서 달력에 카드의 start date-due date를 표시해준다. 

다만 아직 card에 due date를 지정하는 기능이 구현되지 않았기 때문에 현재는 카드가 나타나지 않는다. 

## 채팅
![](https://user-images.githubusercontent.com/19780879/44565642-26122a80-a7a4-11e8-9782-9f6315fb7825.png)

보드 내에 채팅 단톡방 기능이다. 텍스트를 치고 Shift + Enter를 하면 엔터 입력도 되고 엔트 누르면 메시지 전달이 된다.