Basic은 인증 type의 한 종류이다

인증은 클라와 서버 간에 인증을 말한다

유저 아이디와 비밀번호를 문자 그대로 전달하는 방식이다 (안전하지 않다)

따라서 HTTPS/TLS 와 함께 사용해야한다 (이 부분이 중요한가보다)

# 📋목차

+ [문법](#문법)

+ [방법](#방법)

+ [관련 상태 코드](#관련-상태-코드)

---

# 🎈문법

## 응답헤더

> WWW-Authenticate: <type\> realm=<realm\> [, charset="UTF-8"]

+ 예시

> WWW-Authenticate: Basic realm="Access to. he staging site", charset="UTF-8"

## 요청헤더

> Authorization: <type\> <credentials\>

---

# 🎈방법

<img width="756" alt="스크린샷 2021-05-11 오전 12 14 04" src="https://user-images.githubusercontent.com/59286081/117682734-561ce880-b1ee-11eb-87f6-2823005eaea1.png">

1. 서버가 클라에게 401(Unauthorized) 응답코드를 보냅니다. 그리고 `WWW-Authenticate` 응답 헤더로 인증방식을 알려줍니다. 응답 헤더는 하나 이상의 challenge를 포함하고 있습니다
2. `Authorization`을 포함한 요청헤더로 자격증명을 합니다
3. 일반적으로 클라이언트는 사용자에게 암호 프롬프트를 표시 한 다음 올바른 `Authorization`헤더를 포함하는 요청을 발행합니다

---

# 🎈관련 상태 코드

+ 401(Unauthorized) : 인증서가 필요하다
+ 403(Forbidden) : 유효하지 않은 자격증명이다
+ 407(Proxy Authentication Required) : 프록시 인증 관련

---

# 📚참조

+ https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication#security_of_basic_authentication