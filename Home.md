# # ## Welcome to the Mini-Todo-Management-Project wiki!
Running the Application
We have successfully developed the Mini Todo Management web application. Now it's time to deploy our application in a servlet container(embedded tomcat). Two ways we can start the standalone Spring boot application.
> 1. From the root directory of the application and type the following command to run it -
`$ mvn spring-boot:run`
> 2. From your IDE, run the TodoManagementSpringBoot2Application.main() method as a standalone Java class that will start the embedded Tomcat server on port 8080 and point the browser to http://localhost:8080/.
![](https://1.bp.blogspot.com/-19si4SQ9vJo/XJ3to8ycnwI/AAAAAAAAFzM/L8fwPZMU4D4nWy9_R70UEwXf1M03ED24gCLcBGAs/s1600/running-spring-boot-application.gif)

## 1.  Login Page
URL : http://localhost:8080/login
* Username: admin
* Password: admin

![image](https://user-images.githubusercontent.com/71889452/204076459-92a84b0c-c4c4-4a7a-8218-4835123d8986.png)
## 2.  Home Page
After successfully user logged in navigate to a home page.
![image](https://user-images.githubusercontent.com/71889452/204076471-ec321f27-6a36-44da-9aea-f7b28d772cc3.png)

## 3.  List Todos
URL: http://localhost:8080/list-todos
![image](https://user-images.githubusercontent.com/71889452/204076493-d08fff45-d7f7-4f18-96bb-f2b4bdee1d76.png)

## 4.  Create Todo
URL: http://localhost:8080/add-todo
![image](https://user-images.githubusercontent.com/71889452/204076175-dd45da0a-d525-49de-a1a2-c9db688a985c.png)

## 5.  Update Todo
URL: http://localhost:8080/update-todo?id=28
![image](https://user-images.githubusercontent.com/71889452/204076537-e8dbf4e4-ac61-4cfb-af33-2760d00a0dca.png)

## 6.  Logout Page
URL: http://localhost:8080/login?logout
![image](https://user-images.githubusercontent.com/71889452/204076233-a62beafd-77a0-4edd-9aad-2ef3ade483bb.png)
