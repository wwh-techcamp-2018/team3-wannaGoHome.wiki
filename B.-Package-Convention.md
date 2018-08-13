### JAVA
- domain/service/repository/exception/util 로 폴더 만들어서 모아두기

### Javascript
```
- main directory --- /class/
                   ㄴ/pageName/ (페이지별로 디렉터리 생성)
                   ㄴ/common/ (여러 페이지에서 쓰일 법한 스크립트 파일)
```

### CSS
- font랑 image분리 다른 디렉터리로
ex) /fonts/
/fonts/fonts.css
- page별로 css파일 분리 (페이지별로 디렉터리 생성) 
- common부분은 common directory 하위에 넣는다.

## HTML
- 공통 template 파일은 common 디렉터리에 넣음 (header, footer, Handlebars.js, main.js같은 공통 파일 로딩 일관성)
- 페이지별 template 파일은 페이지별로 디렉터리 생성해서 넣기
- 나머지는 그냥 메인 디렉터리 아래에