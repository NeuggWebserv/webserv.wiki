## 0421 Config part Config app, cpp 구현사항

### -Writer Youlee

<hr/>

- 함수명 변경사항

  ```c++
  //function name change
  //Config.hpp -> function name change
  int load_config(const char *filename);
  -> int pull(const char *filename);
  std::vector<ConfigServer> getServers() const;
  -> std::vector<ConfigServer> getServer_list() const;
  //getServerForRequest 함수는 구현하지않고 미뤄두었다.
  ```

  <hr/>

- Request part

  **구현사항 중 Request Header 를 불러 Request part 와 함께 구현이진행된다.**

  **그렇기에 결과적으로 현재 테스트진행을 위하여 Config.hpp 포함 Request part를 제외하고 구현을 진행한다.**

  <hr/>

- 변수명 변경사항

  ```c++
  //Config.hpp -> variable name change
  std::vector<ConfigServer>	_servers; //server vector name change
  -> std::vector<ConfigServer> server_list;
  // 여러서버의 대한 정보를 list로 담는다 표현했다. 이후 참조는 Config class내부 변수이기때문에 Config.server_list~ 식으로 참조하여 이용될것을 기대한다.
  ```

- 파일 변경사항

  **webserv/srcs/config/config.hpp -> Config.hpp**

  **webserv/srcs/config/Config.cpp add**
