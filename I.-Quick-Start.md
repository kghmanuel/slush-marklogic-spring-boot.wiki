# Install prerequisites

To install and use slush-marklogic-spring-boot, you need a few things installed locally first:

1. A [Java Development Kit (JDK) 1.7+](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (needed to compile a small amount of Java code in the Spring Boot app, as well as run the Spring Boot app)
1. [Node 4.x+](https://nodejs.org/en/download/)
1. [Slush](https://www.npmjs.com/package/slush)
```bash
npm install -g slush
```
1. [Bower](https://www.npmjs.com/package/bower)
```bash
npm install -g bower
```
1. [Gulp](https://www.npmjs.com/package/gulp)
```bash
npm install -g gulp
```
1. [Git](https://git-scm.com/downloads) (required by Bower)
1. (Optional) [Gradle](http://gradle.org/gradle-download/). 
    * There are some known issues between [gradle 3 and springboot](https://github.com/spring-gradle-plugins/dependency-management-plugin/issues/87). Alternatively, you can use the [Gradle wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html) that's included in the generated project. Just run e.g. "./gradlew" instead of "./gradle".

# Getting Started

Install `slush-marklogic-spring-boot` globally:

```bash
$ npm install -g slush-marklogic-spring-boot
```

To check, let's ask about the version
```bash
$ slush
[slush] Installed generators
[slush] └── marklogic-spring-boot (0.5.2)
```

# Usage / Generating the project

Create a new folder for your project:

```bash
$ mkdir my-app
```

Run the generator from within the new folder:

```bash
$ cd my-app && slush marklogic-spring-boot
```

You'll be prompted several questions like the following:
```
[13:36:46] Starting 'marklogic-spring-boot:default'...
? What is the name of your application? my-app
? What MarkLogic host do you want to deploy to? localhost
? What MarkLogic admin user do you want to deploy with? admin
? What is the MarkLogic admin user password? (Or keep blank and modify in gradle.properties afterwards)
? What port do you want the MarkLogic application REST API server to use? 8014
? (Optional) What port do you want a MarkLogic REST API server for testing to use? (zero means no test server) 0
? What port do you want the Spring Boot server to use? 8080
? Select Template: (Use arrow keys)
> default
  3-columns
  ...
```

This will trigger a lot of download activity. You may need to resolve some library version conflicts. You will see a summary of bower modules installed at the end of the install. If you hit an issue, just hit `bower install/update` to retry.

Afterwards, review the 'ml' prefixed properties in src/main/resources/application.properties. The rest of the steps here assume that these properties are properly set to match your target MarkLogic instance:

```
mlAppName=my-app
mlHost=localhost
mlRestPort=8003

# Credentials for deploying
mlUsername=admin
mlPassword=admin

# Spring Boot property for the port that the app server runs on
server.port=8080
```

> `mlPassword` can be supplied as part of the command line call as `-PmlPassword <password>`

Note that the project generated has its own README. But for the purpose of getting you started right away just run the following commands
```
npm install mlpm
mlpm install visjs-graph
gradle mlDeploy deployContent importSampleData add_semantics_index_template mlLoadMlpm
gradle bootRun
```

Once all of the above completes, you can now load `localhost:8080` (Or whatever port was specified above)

Congratulations! Your project is now wired up and good to go!