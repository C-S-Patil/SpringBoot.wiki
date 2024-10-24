Writing API's with SpringBoot is easy if you know how to use the annotations.

So let's start with the annotations:
[@RestController](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html)
[@GetMapping](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/GetMapping.html)
[@PostMapping](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/PostMapping.html)
[@DeleteMapping](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/DeleteMapping.html)

Add Lombok dependency in the pom XML to use the annotation for the [@Data](https://projectlombok.org/features/Data).

I started with the basic class TaskObj. Since I don't want to use the DataBase here, I have stored the values in a map.
Please check this PR for ref: https://github.com/C-S-Patil/SpringBoot/pull/4/files
