# 🚨주요 알림

## webserv.hpp

+ `#include <set>` 추가

## ConfigServer

+ 참고코드 형태로 되돌림...
+ `get_location_for_request()` 주석처리
+ `Init_default_server()` 주석처리

## Test

+ `Configserver::parse_server()`
  + Index, server_name이 서버의 하위 location에서 두번씩 저장되는 문제가 발생
+ `ConfigReader::readFile()`
  + 이상무

---

# 📝기타 알림

+ `ft_atoi` 를 `std::atoi`로 임시로 바꿈
+ .gitignore 에 .DS_Store, .vscode 추가