## 0421 Config part Config app, cpp 구현사항

### -Writer Youlee

- 함수명 변경사항

  ```c++
  //function name change
  //Config.hpp -> function name change
  int load_config(const char *filename);
  -> int pull(const char *filename);
  ```

- <hr/>

  Request part

  **구현사항 중 Request Header 를 불러 Request part 와 함께 구현이진행된다.**

  **그렇기에 결과적으로 현재 테스트진행을 위하여 Config.hpp 포함 Request part를 제외하고 구현을 진행한다.**

  
