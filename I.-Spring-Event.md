## 스프링 이벤트란?
스프링에서는 특정 event가 발생할 경우 listener를 추가하여 이벤트를 처리하게 해서,기능 간의 dependency를 줄일 수 있도록 지원한다. 이는 스프링에서 옵저버 패턴을 활용하여 내부적으로 제공하는 기능이다. 스프링에서는 이 기능을 지원하기 위해 ApplicationEvent, ApplicationEventPublisher, ApplicationListener를 제공한다.
아래 내용부터는 각각 기능에 대해 알아보겠다. 해당하는 소스는 이벤트가 발생했을때 이메일을 보내는 행동을 하는 예제를 작성하겠다.

## ApplicationEvent
스프링은 ApplicationEvent 클래스를 제공하여 사용자가 자체적으로 Event 객체를 지정할수 있게 설정하였다. 이 클래스를 상속받아 구현함으로써 원하는 Listener에게 이벤트가 전달되도록 할 수 있고, 이벤트를 처리하기 위한 데이터를 담아서 보내줄 수 있다. 
아래 코드에서는 이메일을 받을 대상, 그리고 내용을 커스텀이벤트 객체를 통해 전달하는 코드이다.
```java
public class EmailEvent extends ApplicationEvent {
	private String target
	private String contents;

	public EmailEvent(Object source, String target, String contents) {
		super(source)
		this.target = target;
		this.contents = contents;
	}

	public String getTarget() {
		return targer;
	}

	public String getContents() {
		return contents;
	}
}
```
이렇게 이벤트 객체를 만들면 이 객체를 통해 ApplicationEventPublisher가 이벤트를 발생시키고 ApplicationListener가 이벤트를 처리할 수 있다.

## ApplicationListener
ApplicationListener 인터페이스를 상속 받아서 커스텀 리스너를 구현할 수 있다. 이벤트 발생시 리스너를 찾아주는것은 스프링에서 지원해주는 기능이기 때문에 제너릭 타입에서 자신이 원하는 이벤트 객체를 정해주면 된다. 그리고 이벤트 리스너는 빈 객체로 관리해야한다. 아래 코드는 EmailEvent를 받아서 처리하는 리스너 예제 코드이다.
```java
@Component
public class EmailEventListener implements ApplicationListener<EmailEvent> {

    @Autowired
    private EmailService emailService

    @Override
    public void onApplicationEvent(EmailEvent event) {
        emailService.send(event.getTarger(), event.getContents);
    }
}
```
이제 EmailEvent가 발생하면 이 리스너에서 비즈니스 로직을 통해 처리한다.

## ApplicationEventPublisher
ApplicationEventPublisher는 스프링에서 제공해주는 빈이다.  ApplicationEventPublisher를 DI 받고 이벤트를 발생시켜야하는 위치에서 publish 하면 이벤트 리스너로 이벤트가 전달된다.
```java
@Autowired
public ApplicationEventPublisher applicationEventPublisher

public void doSomething() {
    ...
    //이메일 발송
    applicationEventPublisher.publish(new EmailEvent(this, "수신자", "이메일 내용"));
    ...
}
```
이렇게 하면 실제로 이벤트가 발생하여 이메일이 발송 된다.

출처 : https://blog.naver.com/songintae92