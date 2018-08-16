font-awesome 은 웹 폰트 아이콘이라고 보면 된다.
원래 부트스트랩에서는 glipyicons라는 아이콘을 사용했었는데 bootstrap 4 부터는 지원을 안하는건지 안하려고하는건지 무튼 비추한다고 함
그래서 font-awesome을 쓰도록 한다!
![](https://i.stack.imgur.com/98yvZ.png)

1. font-awesome을 쓸 때는, 
```html
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css" >
```html
을 header에 선언해준다.

2. 사용방법은,
```html
<i class="fa fa-plus"></i> 
```html
로 쓰는데 fa fa-plus의 예약어들은 아래의 사이트에서 확인할 수 있다.

https://fontawesome.bootstrapcheatsheets.com/ 에서 원하는 아이콘을 찾아, copy 한 후 html에 붙여넣으면 끝!

3. 사용 예시
```html
<div class="board-title">
    <i class="fa fa-user-o"></i> JunsuLime
          <div class="board-setting-button"><i class="fa fa-th-list ml-1"></i> Boards</div>
          <div class="board-setting-button"><i class="fa fa-user-o"></i> Members</div>
          <div class="board-setting-button"><i class="fa fa-cog"></i> Settings</div>
    </div>
```html

4. font awesome의 장점
Font Awesome 아이콘은 모두 벡터 방식으로 만들어지기 때문에 확대를 해도 아이콘의 모서리 부분이 깨지는 현상이 발생안함
반응형 레이아웃에서는 데스크탑 컴퓨터나 모바일 환경에서 모두 동일한 아이콘 모양이 출력되어야 하므로 반응형 레이아웃에서 특수한 아이콘을 사용하기 위해서는 반드시 Font Awesome을 이용해야 한다..고 합니다!

5. 내가 생각한 font awesome의 단점
페이지가 처음 로딩될때(캐시 강력 새로고침? 같은거 할때) 텍스트에 비해 한박자 늦게 뜨는 거..?