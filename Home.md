# # ## Welcome to the Mini-Todo-Management-Project wiki!
Running the Application
We have successfully developed the Mini Todo Management web application. Now it's time to deploy our application in a servlet container(embedded tomcat). Two ways we can start the standalone Spring boot application.
From the root directory of the application and type the following command to run it -
`$ mvn spring-boot:run`
From your IDE, run the TodoManagementSpringBoot2Application.main() method as a standalone Java class that will start the embedded Tomcat server on port 8080 and point the browser to http://localhost:8080/.
![](https://1.bp.blogspot.com/-19si4SQ9vJo/XJ3to8ycnwI/AAAAAAAAFzM/L8fwPZMU4D4nWy9_R70UEwXf1M03ED24gCLcBGAs/s1600/running-spring-boot-application.gif)

1. Login Page
URL : http://localhost:8080/login
Username: admin
Password: admin
![image](https://user-images.githubusercontent.com/71889452/204076202-e99de76d-63d8-499e-aefc-625c4b6f05c4.png)

2. Home Page
After successfully user logged in navigate to a home page.
![image](https://user-images.githubusercontent.com/71889452/204076209-dc01c478-dfb1-43d1-914f-f89394d5f6e4.png)

3. List Todos
URL: http://localhost:8080/list-todos
![image](https://user-images.githubusercontent.com/71889452/204076214-c49b2600-12bf-4ce2-bc92-65c618c163f7.png)

4. Create Todo
URL: http://localhost:8080/add-todo
![image](https://user-images.githubusercontent.com/71889452/204076175-dd45da0a-d525-49de-a1a2-c9db688a985c.png)

6. Logout Page
URL: http://localhost:8080/login?logout
![image](https://user-images.githubusercontent.com/71889452/204076233-a62beafd-77a0-4edd-9aad-2ef3ade483bb.png)
