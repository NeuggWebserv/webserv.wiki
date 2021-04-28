# Config

경로로 들어오는 config파일을 파싱하고 필요한 정보를 저장합니다<br>
request에 필요한 함수들도 존재합니다

---

## 📋목차
* [Config](#Config)<br>
* [ConfigReader](#ConfigReader)<br>
* [ConfigServer](#ConfigServer)<br>
* [ConfigRequest](#ConfigRequest)<br>
* [ConfigUtil](#ConfigUtil)<br>

## Config

---

## ConfigReader

---

## ConfigServer
ConfigReader에서 파싱한 `fileVector file`을 가지고 필요한 정보를 판단해서 저장함

### ✏️저장하는 정보
1. listen
2. server_name
3. root
4. error_page
5. client_body_buffer_size
6. cgi_param
7. cgi_pass
8. allow_methods
9. index
10. autoindex
11. alias
12. location

### ✏️구조
+ `server {}` 또는 `location {}` 안에 `location {}`이 여러개 들어있을 수 있다<br>
+ server 블록과 location 블록 모두 ConfigServer로 선언된다<br>
+ `init_server_map()`과 `init_location_map()`이 현재 블록(server 또는 location)에서 고려하는 인자를 구분함<br>

---

## ConfigRequest

---

## ConfigUtil
유틸함수 및 디파인들

### ✏️함수들
1. `bool is_digits(const std::string &str);`
    * 0~9의 문자들로만 이뤄진 `atoi()` 가능한 `std::string`인지를 판단
2. `unsigned int str_to_ip(std::string str_ip);`
3. `std::string remove_adjacent_slashes(const std::string &str);`

### ✏️define
+ `parseMap` : `std::map<std::string, void (ConfigServer::*)(fileVector)>`