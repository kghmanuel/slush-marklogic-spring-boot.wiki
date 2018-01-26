A generated project will have the following layout.

```
my-app
│       .bowerrc
│       bower.json
│       build.gradle
│       gradle.properties
│       gradlew
│       gradlew.bat
│       gulpfile.js
│       README.md
└───src
    └───main
        ├───java
        ├───ml-config
        ├───ml-content
        ├───ml-modules
        ├───resources
        │       application.properties
        └───webapp
```

`java` will contain various spring-boot classes that focuses on proxy-ing transactions to the configured mlRest port. In particular `org.example.web.AppController`. All endpoints to be proxied would have to implement a method similar to the following:
```
    @RequestMapping(value = "/v1/search", method = {RequestMethod.GET, RequestMethod.POST})
    @ResponseBody
    public void proxySearch(HttpServletRequest httpRequest, HttpServletResponse httpResponse) {
        httpProxy.proxy(httpRequest, httpResponse, "Content-length", "Content-type");
    }
```
> Make sure that none of the paths conflict with your webapp resources

These set of classes depend on [marklogic-spring-web](https://github.com/rjrudin/marklogic-spring-web) for authentication and communication to the MarkLogic REST API.

`ml-config` and `ml-modules` follow the structure defined in [ml-gradle](https://github.com/marklogic-community/ml-gradle). More information is available in their wiki regarding the expected contents of these folders.

For quick reference, folders have been added that includes README files for expected documents in each folder. Files that are of immediate interest would be as follow:
```
ml-config
│   rest-api.json
│
├───databases
│       content-database.json
│       modules-database.json
│       schemas-database.json
│
└───security
    ├───roles
    │       app-role.json
    │
    └───users
            default-user.json
```

> ml-gradle property entries in `gradle.properties` are recommended to be placed in `src/main/resources/application.properties` instead. This will avoid duplication and enable springboot to take advantage of these configurations during execution.

`ml-content` is added to contain data targetted to be ingested using mlcp. A custom task `importSampleData` is present within `build.gradle` that can be used as reference for building your own gradle tasks.

`webapp` contains the web application. The generated web application depends on the theme that was selected during the `slush marklogic-springboot` wizard phase. All themes are single page applications implemented using AngularJS.

Changes to these files will require `gulp build` to reflect in the packaged (build/war) / hosted (bootRun) application. You may also need to reload the page.

`error.html` and `login.html` are not part of this AngularJS application. Rather, these are loaded as part of [spring security](https://docs.spring.io/spring-security/site/docs/3.2.0.RELEASE/guides/form.html#creating-a-login-view) and [error handling](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-web-applications.html#boot-features-error-handling).