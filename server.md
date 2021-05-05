가장 큰 놈, 대빵임

# 📋클래쓰 목차

+ [Server](#Server)
+ [ServerSocket](#ServerSocket)

# Server

## 멤버함수

### 📌set_config

파일 파싱해서 Config 객체에 저장

+ [config.pull]() 호출

### 📌set_socket

config의 모든 t_listen(host, port)을 받아다가 서버측 소켓을 만들고 listen하도록 함

그리고 준비된 소켓들은 [server_socket_mapping](#map<int, ServerSocket> server_socket_mapping)에 저장

#### 포함함수

+ socket
+ bind
+ listen

### 📌run

[fd_status](#fd_set-fd_status) 를 이용해서 클라측 소켓으로부터 정보를 받고 보냄

#### 포함함수

+ accept
+ recv
+ send

## 멤버변수

### 📌Config config

.config 파일로부터 파싱한 정보를 구분해서 저장함

### 📌map<int, ServerSocket> server_socket_mapping

서버측 fd와 그 fd가 담당하는 ServerSocket을 묶어서 저장함

### 📌map<int, ServerSocket*> client_socket_mapping

서버측 fd로 클라가 요청을 보냈을 때, 클라측 fd를 받아서 해당 소켓 주소와 묶어서 저장함

### 📌vector<int\> ready_to_send

[do_request](#do_request) 작업을 끝낸 client_fd를 저장

### 📌fd_set fd_status

reading_status에 덮어씌울 fd_status

### 📌size_t fd_size

[config](Config-config)에서 얻은 모든 t_listen의 갯수를 저장함

**쓰인 곳이 있나? 사실 필요없는거 아닌가...?**

### 📌int max_fd

서버측, 클라측 fd 중 가장 큰 놈

select 함수 사용 시, 0번재 인자로 넣어줌

# ServerSocket