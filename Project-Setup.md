
***
## IntelliJ project setup

Create an IntelliJ - new Spring Initializr project and add required Spring-dependencies.
Then create a **pom.xml** and configure the project to be a Maven project.
Create required packages and classes inside the _/src/main/java_ folder.
Then create a new directory under _/resources_ called static where all the static files are saved.
Define required properties in the **application.properties** file under _/resources_ folder.
Create a directory **webapp** under _src/main_ where we maintain WEB-INF/jsp.

## pom.xml

    Need this to compile JSPs
        `<dependency>`
            `<groupId>org.apache.tomcat.embed</groupId>`
            `<artifactId>tomcat-embed-jasper</artifactId>`
            `<scope>provided</scope>`
        `</dependency>`
    
        `<dependency>`
            `<groupId>javax.servlet</groupId>`
            `<artifactId>jstl</artifactId>`
            `<scope>provided</scope>`
        `</dependency>`

## Define Spring MVC configurations like below in application.properties file:

`spring.mvc.view.prefix = /WEB-INF/jsp/`
`spring.mvc.view.suffix = .jsp`
`server.contextPath=/timesheetApp`

## Spring Boot Run Configuration

Select edit configurations and then select Maven project.
Then the ide pre-populates the package information that it runs, enter spring-boot:run in the terminal parameter field.
This ensures that the maven will run it using the given configuration for Spring Boot application.
