## 0423 구현사항

### webserv.hpp typedef 추가, 변경사항.

```c++
move typedef
//ConfigReader.hpp -> /includes/webserv.hpp
typedef std::vector<std::string> fileVector;

//ConfigUtil.hpp - > /includes/webserv.hpp
typedef struct	s_error_page{
  std::vector<int>	error_codes;
  sd::string				uri;
}								t_error_page;
```

<hr/>

### ConfigReader 기본골격 및 구현사항

Reader 학습 진행 후 기본골격부터 구현예정.