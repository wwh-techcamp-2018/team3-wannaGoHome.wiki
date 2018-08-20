# Stomp Messaging을 활용하 Websocket을 위한 구성요소
* WebSocketConfig
* WebSocket Messaging Controller
* HttpHandshakeInterceptor
* Client 쪽 sockjs와 stomp messaging 처리

# Stomp messaging에 대하여
웹소켓을 통해서 서버와 클라이언트가 정보를 주고 받으려면 공통의 메시지 프로토콜이 필요하다. 그로 사용하기에 적합한 프로토콜이 바로 STOMP이다.
[STOMP Messaging](https://stomp.github.io/)