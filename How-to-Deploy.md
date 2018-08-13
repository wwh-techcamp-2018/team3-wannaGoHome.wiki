```bash
#!/bin/bash

#실행시킬 jar 파일이 있는 Repository 설정
REPOSITORY=/home/ubuntu/wannagohome/build/libs

# 현재 Gradle로 구동중인 pid 확인 및 종료
pid=`jps | grep wannagohome | awk '{print $1}'`
echo "$pid"
if [ -z $pid ]; then
    echo "> 현재 구동중인 애플리케이션이 없으므로 종료하지 않습니다."
else
    echo "> kill -15 $pid"
    kill -15 $pid
    sleep 5
fi

#실행시킬 jar 파일 명을 얻어온다.
JAR_NAME=$(ls $REPOSITORY |grep 'wannagohome' | tail -n 1)

echo "> JAR Name : $JAR_NAME"

#실행(-D 옵션을 주어서 application.properties에 값을 할당할 수 있다.)
PORT=8080
ACTIVE=prod
USERNAME=
PASSWORD=
URL='jdbc:mysql://localhost:3306/wannagohome?characterEncoding=UTF-8&serverTimezone=UTC&useSSL=false'
java -jar -Dserver.port=$PORT -Dspring.profiles.active=$ACTIVE -Dspring.datasource.url=$URL -Dspring.datasource.username=$USERNAME -Dspring.datasource.password=$PASSWORD $REPOSITORY/$JAR_NAME
```