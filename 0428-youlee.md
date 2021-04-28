## 0428 youlee

### 구현사항

```c++
//ConfigReader, ConfigRequest file 추가 및 구현 진행
//ConfigReader::readfile함수 내부 for문을 -> while문으로 바꾸어줌
res = BUFFER_SIZE;
 	while(res)
 	{
 		if (!(res = read(fd, buf, BUFFER_SIZE)))
 			throw (ConfigReader::ReadFunctionException());
 		else
 		{
 			buf[res] = '\0';
 			contents += buf;
 		}
 	}
//EOF까지 문제가없는지는 명확하지않으니 테스트 필요.
//Exception 함수 read함수관련 추가
 const char *ConfigReader::ReadFunctionException::what() const throw()
 {
 	return ("Read file Error Exception!\n");
 } 
//구현 중 ConfigRequest 내부 Request class사용 부분은 추가해뒀으나 class를 구현안했기 때문에 컴파일 불가능
  
```

<hr/>
ConfigRequest class 는 결국 Config 파일에서 Request에 대한 파일정보만을 담고있는 데이터베이스라고 기억하는것이 좋다.

그외에 /srcs/config/config.hpp 에 Config관련 헤더파일 include 추가.

ConfigRequest생성자까지 구현하였으나 utils미구현으로 멈추었고 utils에 pathIsFile파일을 만들어주었다.

그러나 pathIsFile내부 stat struct를 이용하는데 이 구조체관련 함수도사용하기에 이 부분을 찾아서 공부한 후 ConfigRequest를 이어서 구현해나가야함 추가로 Request 클래스의 함수 및 변수도 활용되었기에 이 부분도 한번 더 공부 후에 Config Request class를 완성해야한다.