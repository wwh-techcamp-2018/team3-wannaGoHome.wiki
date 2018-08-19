# File Log 남기기.

Local 개발일 경우 콘솔 로그를 남겨도 개발자가 확인할 수 있지만 실제 운영 서버에서는 콘솔 로그를 보기가 힘들다.  따라서 이번엔 파일로그 남기는 예제를 진행해 보겠다.

일단 설정파일을 보자 Logback이 로그를 어디다 남길지는 Appender를 이용한다. 아래는 Console로 남길때 설정이다.
```xml
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
```

그렇다면 File을 남기기 위해서는 어떤 Appender 클래스를 사용해야할까? 여기에는 여러 종류 Appender가 있다.

## FileAppender
fileAppender는 가장 간단한 file을 남기는 Appender이다.  ConsoleAppender처럼 encoder,pattern을 사용할수 있으며, log 지정된 file에 저장할 수 있다. 이때 파일 포맷중 날짜형식은 java.text.SimpleDateFormat을 따른다.
```xml
<appender name="FILE" class="ch.qos.logback.core.FileAppender">
...
</appender>
```
## RollingFileAppender
file로 로그를 남기다보면 용량 제한도 있고, 로그를 파악하기도 어렵다. RollingFIleAppender는 파일을 용량별, 날짜별로 관리할 수있는 기능을 제공한다. 즉 FileAppender보다 더 많은 부가적인 기능을 제공하기 때문에 보통 RollingFileAppender을 많이 사용한다.
```xml
<appender name="ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
...
</appender>
```
## RollingFileAppender 설정
우리는 RollingFileAppender를 사용한다.  아래의 예제 설정파일을 보자. 예제는 날짜별, 크기별로 log File을 관리하고 로그파일을 언제까지 관리할지 보유(관리)일자를 지정해주었다.
```xml
    <appender name="ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <!--기본 Log File 지정.-->
        <file>${LOG_FILE_PATH}${LOG_FILE_NAME}.log</file>
        <!--여러개의 vm이 동시에 파일로그를 남길수 있도록 지원해주는 속성. Lock을 걸어 동기화해준다. -->
        <!--<prudent>true</prudent>-->
        <append>true</append>
        <!--log Pattern을 지정해준다.-->
        <encoder>
            <pattern>[%d{yyyy-MM-dd HH:mm:ss}:%-3relative][%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
        <!--File을 어떻게 관리할지 정책을 지정.-->
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!--날짜별로 Log File을 관리하도록 File 이름을 패턴을 지정.-->
            <fileNamePattern>${LOG_FILE_PATH}${LOG_FILE_NAME}.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <!--File의 최대 Size 지정-->
            <timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <maxFileSize>100MB</maxFileSize>
            </timeBasedFileNamingAndTriggeringPolicy>
            <!--로그파일을 언제까지 관리할지 지정.-->
            <maxHistory>${LOG_DAYS}</maxHistory>
        </rollingPolicy>
    </appender>
```
위의 파일설정을 보면 각각 어떻게 설정을 했는지 알 수 있도록 주석을 작성했다. 위에서 설명은 하지 않았지만 logback.xml 파일에서도 환경변수를 사용할 수 있다. 환경 변수를 등록하고  ${}를 이용하여 해당하는 환경변수를 가져올 수 있다.
이렇게 설정한 Appender를 이제 root에다 등록해주면 모든 로그가 File로 남게 된다. 
```xml
   <root level="INFO">
        <appender-ref ref="STDOUT" />
        <appender-ref ref="ROLLING" />
    </root>
```
## 패키지(Package)별 File log 남기기.
프로젝트가 커지면 모든 패키지를 하나의 로그파일에서 관리하면 로그내용을 찾기 힘들 수 도 있다. 좀더 규모가 크면 로그 서버를 만들어서 MongoDB 같은 NoSql에서 관리하고 간단히 조회할 수 있다. 우리는 간단히 Pacakge별로 로그를 쌓이게 해서 조금 더 간편하게 로그를 관리하도록 설정해보자.
설정은 간단하다 Pacakge 별로 Appender를 생성하고 logger 태그를 사용해 Packege별로 로그 레벨을 지정하고 Appender를 등록해주면 된다. 아래 예제에서는 Controller, Excpetion 패키지 별로 로그파일을 분리한 예제이다. 일단 Appender부터 보자
```xml
<appender name="CONTROLLER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_FILE_PATH}${CONTROLLER_LOG_FILE_NAME}.log</file>
        <append>true</append>
        <encoder>
            <pattern>[%d{yyyy-MM-dd HH:mm:ss}:%-3relative][%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_FILE_PATH}${CONTROLLER_LOG_FILE_NAME}.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <maxFileSize>100MB</maxFileSize>
            </timeBasedFileNamingAndTriggeringPolicy>
            <maxHistory>${LOG_DAYS}</maxHistory>
        </rollingPolicy>
    </appender>

    <appender name="EXCEPTION" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_FILE_PATH}${EXCEPTION_LOG_FILE_NAME}.log</file>
        <append>true</append>
        <encoder>
            <pattern>[%d{yyyy-MM-dd HH:mm:ss}:%-3relative][%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_FILE_PATH}${EXCEPTION_LOG_FILE_NAME}.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <maxFileSize>100MB</maxFileSize>
            </timeBasedFileNamingAndTriggeringPolicy>
            <maxHistory>${LOG_DAYS}</maxHistory>
        </rollingPolicy>
    </appender>
CONTROLLER, EXCEPTION이라는 두개의 Appender를 만들어 주었다. 이제 이것을 해당하는 패키지 logger에다 등록해주면 된다.
    <logger name="exceptionAdvice.controller" level="DEBUG">
        <appender-ref ref="CONTROLLER" />
    </logger>
    <logger name="exceptionAdvice.exception" level="DEBUG">
        <appender-ref ref="EXCEPTION" />
    </logger>
```
이렇게 설정하면 패키지 별로 로그 파일을 관리할 수 있다.
로깅 전체적인 내용 정리 : https://blog.naver.com/songintae92/221341488470