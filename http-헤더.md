# 📋목차

+ [공통헤더 general-header](#공통헤더-general-header)
+ [요청헤더 request-header](#요청헤더-request-header)
+ [응답헤더 response-header](#응답헤더-response-header)
+ [엔티티헤더 entity-header](#엔티티헤더-entity-header)

---

# 🎈공통헤더 general-header

요청 및 응답 메시지 모두에서 사용 가능한 일반 목적의(기본적인) 헤더 항목



## Date

> Date: Thu, 12 Jul 2018 03:12:27 GMT

## Transfer-Encoding

> Transfer-Encoding: chunked

서버와 클라 간에 정해진 변환 유형

http/1.0 은 지원하지 않음

---



# 🎈요청헤더 request-header

## Host

> Host: www.zerocho.com

도메인 네임이 나타남

Host는 하나만 있어야된다

## User-Agent

> User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.99 Safari/537.36

클라이언트 및 운영체제 정보

## Accept-Charsets

> Accept-Charset: utf-8

accept는 클라가 서버한테 요구하는 양식이다

## Accept-Language

> Accept-Language: ko, en-US

## Authorization

> Authorization: Bearer XXXXXXXXXXXXX

토큰종류: Bearer

토큰 문자: XXXXXXXXXX

401응답을 수신한 후, 이 헤더를 추가해서 요청한다

## Referer

> Referer: https://www.zerocho.com/category/JavaScript

이 페이지 이전 페이지의 주소

---



# 🎈응답헤더 response-header

## Location

> HTTP/1.1 302 Found
> Location: /

300번대 또는 201 Created 응답일 때, Location 주소로 클라가 리다이렉트함

## Retry-After

> Retry-After: Fri, 31 Dec 1999 23:59:59 GMT
> Retry-After: 120

## Server

>  Server: CERN/3.0 libwww/2.17

서버의 소프트웨어 정보

## WWW-Authenticate

---



# 🎈엔티티헤더 entity-header

+ 응답, 요청 모두 사용가능
+ entity에 대한 설명을 기술
  + entity란? 콘텐츠, 본문, 리소스 등



## Content-Language

사용자의 언어

## Content-Length

> Content-Length: 52

본문크기를 바이트 단위로 표시

## Content-Type

> Content-Type: text/html; charset=utf-8

## Allow

> Allow: GET, HEAT, PUT
>
> Allow: GET

아래 예시는 GET 요청만 받겠다는 뜻

## Content-Location

## Last-Modified

오리진 서버가 마지막으로 수정된 날짜

---


# 📚reference

+ 헤더 종류 구분: https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html
+ 헤더 예시: https://www.zerocho.com/category/HTTP/post/5b3ba2d0b3dabd001b53b9db