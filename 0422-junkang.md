## 🚨 핵심 요약

### 클래쓰 추가 (ConfigBlock, ConfigLocator)

+ ConfigBlock
  + ConfigServer와 ConfigLocator의 부모클래쓰입니다 
  + 말 그대로 config 파일에서 `{블락}`을 의미합니다
  + 여기서는 `Server {}`  와 `Locator {}` , 두 가지 블락의 공통 변수 및 함수를 가지고 있습니다
+ ConfigLocator
  + ConfigBlock을 상속받습니다
  + `Locator {}` 을 의미합니다
+ ConfigServer
  + ConfigBlock을 상속받습니다
  + 변수 중 ConfigLocator 클래쓰가 있습니다

**📍작업위치: origin/Config/junkang**

---

## 📋 구현 상세

### ConfigBlock
  + 변수
    1. root
    2. error_page
    3. client_body_size
    4. cgi_param
    5. cgi_pass
    6. allowed_methods
    7. index
    8. autoindex
  + 각 변수에 대한 get, add 함수들
  + exception
    + ExceptionInvalidArguments
### ConfigLocator
  + 변수
    1. alias
    2. alias_set
  + 각 변수에 대한 get, add 함수들
  + parseMap 한 개, 초기화 함수 한 개
    + `static parseMap   location_parsing_map;`
    + `static parseMap    init_location_map();`
### ConfigServer
  + 변수
    1. listen
    2. server_name
    3. location
  + 각 변수에 대한 get, add 함수들
  + 함수
    1. parseMap 한 개, 초기화 함수 한 개
       +  `static parseMap    server_parsing_map;`
       + `static parseMap    init_server_map();`
    2. 새로 짤 함수들
       + parse_server
       + pass_members
    3. 보류
       + init_default_server
       + get_default_server
       + get_location_for_request