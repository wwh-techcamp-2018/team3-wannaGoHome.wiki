# Stomp Messaging을 활용하 Websocket을 위한 구성요소
* WebSocketConfig
* WebSocket Messaging Controller
* HttpHandshakeInterceptor
* Client 쪽 sockjs와 stomp messaging 처리

# Stomp messaging에 대하여
웹소켓을 통해서 서버와 클라이언트가 정보를 주고 받으려면 공통의 메시지 프로토콜이 필요하다. 그로 사용하기에 적합한 프로토콜이 바로 STOMP이다.
[STOMP Messaging](https://stomp.github.io/)

* WebSocketConfig
웹소켓을 통해 서버 어플리케이션과 통신을 하겠다는 등록을 하는 컨피규레이션 파일이다.
```java
    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic");
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/websocket").addInterceptors(new HttpHandshakeInterceptor()).withSockJS();
    }
```
사용하는 함수는 일단은 크게 저 두가지이다. configureMessageBroker은 서버에서 outbound 와 inbound url prefix를 등록해주는 부분이다.
enableSimpleBroker은 outbound prefix setApplicationDestinationPrefixes는 inbound url prefix를 등록해주는 부분이다. 현재 확인한 바로는 일단 현재 구성 아키텍쳐로는 모든 inbound url은 app을 prefix로 갖고 있는것 같다.

# Websocket Messaging Controller
Websocket 메시지를 관리하는 컨트롤러 함수들은, 클라이언트 쪽에서 메시지가 날아오면 호출되는 함수다 (사실 컨트롤러 함수들이 이미 이런 방식이긴 하다). 일반 컨트롤러 함수들과의 차이점이라고 짚는다면 웹소켓은 현재 소켓으로 연결된 모든 클라이언트 들에게 리스폰스를 쏴준다는 것이다. 즉 클라이언트 하나가 요청을 보내면, 모든 클라이언트들이 변경사항을 볼 수 있다는 것이다.
```java
    // headerAccessor maintains link to session
    @MessageMapping("/message/board/{boardId}")
    @SendTo("/topic/board/{boardId}")
    public BoardDto getBoardState(@Payload String message, @DestinationVariable Long boardId,
                                  SimpMessageHeaderAccessor headerAccessor) throws Exception {
        HttpSession session = (HttpSession) headerAccessor.getSessionAttributes().get(HttpHandshakeInterceptor.SESSION_ID);
        headerAccessor.setSessionId(session.getId());
        return boardService.findById(boardId).getBoardDto();
    }

    @MessageMapping("/message/add/{boardId}/task")
    @SendTo("/topic/board/{boardId}")
    public BoardDto addTaskToBoard(@Payload String message, @DestinationVariable Long boardId,
                                   SimpMessageHeaderAccessor headerAccessor, TaskDto taskDto) throws Exception {
        HttpSession session = (HttpSession) headerAccessor.getSessionAttributes().get(HttpHandshakeInterceptor.SESSION_ID);
        headerAccessor.setSessionId(session.getId());

        return boardService.addBoardTask(boardId, new Task(taskDto)).getBoardDto();
    }

    @MessageMapping("/message/reorder/{boardId}/task")
    @SendTo("/topic/board/{boardId}")
    public BoardDto reorderTasks(@Payload String message, @DestinationVariable Long boardId,
                                 SimpMessageHeaderAccessor headerAccessor, TaskOrderDto taskOrderDto) throws Exception {
        HttpSession session = (HttpSession) headerAccessor.getSessionAttributes().get(HttpHandshakeInterceptor.SESSION_ID);
        headerAccessor.setSessionId(session.getId());

        return boardService.reorderBoardTasks(boardId, taskOrderDto).getBoardDto();
    }
```
현재 보드를 관리하는 페이지에서 사용하고 있는 함수들은 위와 같다. @MessageMapping에서 써있는 url은 서버 측 inbound url이다. 즉 클라이언트쪽에서 메시지를 보내는 url이다. @SendTo는 url에 subscribe돼있는 클라이언트 측에 메시지를 쏘기 위한 mapping이다. 위의 함수 구조를 보면 받는 데이터의 종류는 다르지만, 항상 BoardDto를 쏴준다. 클라이언트 측에서는 항상 같은 종류의 데이터를 받아서 일관성 있는 처리를 위해 저런 아키텍쳐로 구성했다.