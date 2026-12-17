# GreetingApp

A small Spring Boot application that shows two ways to respond to an HTTP request. One route returns plain text. The other renders an HTML page with a personalized greeting and the Vistula University logo.

## Run locally

Install JDK 21 and set JAVA_HOME to its installation directory. The Maven wrapper downloads Maven on the first run.

~~~sh
git clone https://github.com/abdellatife00/GreetingApp.git
cd GreetingApp/GreetingApp
~~~

| Platform | Run the application | Run the tests |
| --- | --- | --- |
| Windows PowerShell | `.\mvnw.cmd spring-boot:run` | `.\mvnw.cmd test` |
| macOS or Linux | `./mvnw spring-boot:run` | `./mvnw test` |

## Try the routes

Open these links while the app is running. Replace `Vistula` with your own name to change the greeting.

| GET request | Response |
| --- | --- |
| [ / ](http://localhost:8080/) | Hello Vistula, in my first Spring controller. |
| [/greeting](http://localhost:8080/greeting) | Hello, World! |
| [/greeting?name=Vistula](http://localhost:8080/greeting?name=Vistula) | Hello, Vistula! |

### Plain text

![Text returned by the root route](GreetingApp/src/main/resources/screenshots/hello.png)

### Default and personalized greetings

| Without a name | With name=Vistula |
| --- | --- |
| ![Hello, World!](GreetingApp/src/main/resources/screenshots/default.png) | ![Hello, Vistula!](GreetingApp/src/main/resources/screenshots/personalized.png) |

## How it works

[HelloController](GreetingApp/src/main/java/pl/edu/vistula/greeting/HelloController.java) uses `@ResponseBody` for the root route. For `/greeting`, Spring MVC reads the optional `name` parameter and defaults to `World` when it is missing or empty. The controller adds the name to the model and returns the view name `greeting`. Thymeleaf renders [greeting.html](GreetingApp/src/main/resources/templates/greeting.html) and escapes the name as text.

## Project structure

~~~text
GreetingApp/src/
├── main/
│   ├── java/pl/edu/vistula/greeting/
│   │   ├── GreetingAppApplication.java
│   │   └── HelloController.java
│   └── resources/
│       ├── application.properties
│       ├── screenshots/
│       ├── static/images/vistula.png
│       └── templates/greeting.html
└── test/java/pl/edu/vistula/greeting/
    └── GreetingAppApplicationTests.java
~~~

[The Maven build](GreetingApp/pom.xml) targets Java 21 and uses Spring Boot 4.2.0, Spring Web MVC, Thymeleaf and JUnit Jupiter.
