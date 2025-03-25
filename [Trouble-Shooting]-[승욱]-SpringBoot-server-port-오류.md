## 오류 내용

SpringBoot의 포트가 도커의 내부포트인 8080으로 실헹되어야 하는데 외부포트인 19099로 실행이 되어서 FeignClinet요청이 안되는 오류가 있었습니다

### 도커 실행 화면
<img width="1387" alt="image" src="https://github.com/user-attachments/assets/7ec68bfe-a5de-4f10-9c58-fa78a22a6785" />

### user application.yml포트 설정 화면
![image](https://github.com/user-attachments/assets/f9055431-cdb2-4458-87ba-f437b509aeb6)

### user server log 화면
![image](https://github.com/user-attachments/assets/61ae6eb1-dda4-40fd-9ccf-8952d62d6ee6)

## 해결방법
<img width="492" alt="image" src="https://github.com/user-attachments/assets/4a807e1f-0f1a-42b2-b589-fdd50527c21b" />

env파일에 SERVER_PORT가 SpringBoot가 실행되면서 SERVER.PORT로 인식되어 application.yml파일에 설정을 덮어 씌어져 19099로 실행되고 있었습니다. 

env파일의 SERVER_PORT를 ENV_SERVER_PORT로 변경하여 해결했습니다