# 🚨주요 알림

## parseMap을 parseServerMap, parseLocatorMap으로 변경

+ 기존
  1. parseMap std::map<std::string, void (ConfigServer::*)(fileVector)>
+ 신규
  1. parseServerMap std::map<std::string, void (ConfigServer::*)(fileVector)>
  2. parseLocatorMap std::map<std::string, void (ConfigLocator::*)(fileVector)>

## ConfigServer 클래쓰 구현 완료 (일부 제외)

### 제외된 함수 및 변수

+ Pass_member()
+ get_location_for_request()
+ default_server

### parse_server 구현 완료

+ 1차 테스트 완료 (정상 케이스)
+ 다양한 테스트 및 에러 케이스 확인 필요

**📍작업 위치: origin/Config/junkang**

---

# 📋상세 내용

## 변경 이유

참고하는 코드에서는 ConfigServer 클래쓰 하나로 `server {}`과 `location{}` 블록 모두를 담당했는데

두 개의 클래쓰로 나누면서 기존의 `parseMap std::map<std::string, void (ConfigServer::*)(fileVector)>`으로는

ConfigLocator 클래쓰의 함수를 담을 수가 없습니다

그래서 각각의 map을 만들었습니다

## 해당 변경 내용에 맞게 클래쓰들을 변경 완료했습니다

### 대상

1. ConfigServer
2. ConfigLocator
3. ConfigBlock