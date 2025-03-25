## 오류 내용

SpringBoot의 포트가 도커의 내부포트인 8080으로 실헹되어야 하는데 외부포트인 19099로 실행이 되어서 FeignClinet요청이 안되는 오류가 있었습니다

![image.png](attachment:40099eab-eb8a-46d3-a303-ae2d4f250df6:image.png)

![image.png](attachment:f8300e87-da91-441b-945f-edd5bf5cd6b6:image.png)

![image.png](attachment:968cc56f-8a42-42a7-ab87-95e68854f85f:image.png)

## 해결방법

![image.png](attachment:9e6f1d02-a9ed-403d-821e-fb971faabdf7:image.png)

env파일에 SERVER_PORT가 SpringBoot가 실행되면서 SERVER.PORT로 인식되어 application.yml파일에 설정을 덮어 씌어져 19099로 실행되고 있었습니다. 

env파일의 SERVER_PORT를 ENV_SERVER_PORT로 변경하여 해결했습니다