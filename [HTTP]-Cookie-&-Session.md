## Cookie

### 정의
- 클라이언트(브라우저)와 서버 사이에 헤더로 전달되는 key=value 값을 가지는 작은 문자열
- 두 요청이 동일한 브라우저에서 들어왔는지 아닌지를 판단할 때 사용 -> 로그인, 장바구니 등 상태 유지 가능

### 목적
- 세션 관리: 서버에 저장해야 하는 로그인, 장바구니, 스코어 등의 정보를 관리
- 개인화: 사용자 설정 기억
- 트래킹: 사용자의 행동을 기록 & 분석

### 특징
- 4KB까지 저장 가능, 최대 300개까지 저장 가능
- 클라이언트에 저장
- 이름, 값, 만료날짜, 경로 정보
- 기본적으로 웹 브라우저가 종료되면 삭제
- 해당 서버의 쿠키 정보 존재 시 HTTP Request Header에 무조건 담아 전송

### 작동방식
![image](https://github.com/jjy0709/be-was/assets/48046928/8d6e8287-22a3-4da7-b1c8-d9fba3b9afd9)


### 설정
- 주로 웹 서버에 의해 만들어짐:  Set-Cookie에 내용을 넣어서 전달하면 브라우저가 자체적으로 저장 -> 동일 서버에 접속할 때마다 쿠키의 내용을 Cookie 헤더에 넣어서 함께 전달
- 만료일/지속 시간 명시 가능, 특정 도메인/결오 제한 가능

`Set-Cookie: <cookie-name>=<cookie-value>`
`Cookie: <cookie-name>=<cookie-value>; ...`

### Lifetime
- 세션 쿠키: 세션이 끝날 때 삭제
- 영속 쿠키: Expires 속성에 명시된 날짜에 삭제, Max-Age에 명시된 기간 이후 삭제 -> relative to client, not the server

### Scope
- Domain: 쿠키가 전송되게 할 호스트 명시, 명시 X -> 현재 문서 위치의 호스트 일부를 기본값으로(서브 도메인 포함 X)
- Path: 요청 URL 내에 반드시 존재해야 하는 URL 경로

<br/>

*참고*
- https://developer.mozilla.org/ko/docs/Web/HTTP/Cookies
- https://ko.javascript.info/cookie

---

## Session

### 정의
- 통신을 하기 위해 연결된 순간부터 통신을 마칠 때까지의 기간
- 서버에 세션에 대한 정보를 저장해두고 세션 쿠키를 클라이언트에게 주어 서버가 클라이언트를 식별할 수 있도록 하는 방식

### 특징
- 용량의 제한 X (서버의 능력에 의존)
- 서버에서 생성, 각 클라이언트 마다 고유한 세션 ID 부여
- 쿠키를 통해 세션 ID 값을 전달
- 웹 브라우저 종료 시 세션 쿠키 삭제

### 작동방식
![image](https://github.com/jjy0709/be-was/assets/48046928/abd4012b-7cb9-4b41-8137-3ad9a3f5db58)


