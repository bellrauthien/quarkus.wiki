# Before to begin

We will need:

* A text editor (just to view the code) or an IDE (if you want to code more things)
* JDK installed and JAVA_HOME exported
* Apache Maven 3.5.3+

# Create the code project

To create the code you only need to run the following Maven command:

```
mvn io.quarkus:quarkus-maven-plugin:0.11.0:create \
    -DprojectGroupId=org.acme \
    -DprojectArtifactId=getting-started \
    -DclassName="org.acme.quickstart.GreetingResource" \
    -Dpath="/hello"
```

# Ready to run

That's it! Now you can run the sample code with this Maven command:

```
mvn compile quarkus:dev
```

# Take a look into your browser

Open your preferred browser and go to http://127.0.0.1:8080

# How it works

## Welcome page
The home page is served by Quarkus and its source code is here:

```
src/main/resources/META-INF/resources/index.html
```

## Source code
Then you can add REST resources, Servlets, functions and other services here:

```
src/main/java
```

## Static assets
Any static files will be here. Here is where this index.html is living:

```
src/main/resources/META-INF/resources
```
## App Config
Application configuration is always needed, you will find it in this file:

```
src/main/resources/META-INF/microprofile-config.properties
```

# There is no magic

If all of this was easy there are code behind the scenes. Let's take a look into the code.

## Project code

```
➜  quarkus tree
.
├── pom.xml
├── src
│   ├── main
│   │   ├── docker
│   │   │   └── Dockerfile
│   │   ├── java
│   │   │   └── org
│   │   │       └── acme
│   │   │           └── quickstart
│   │   │               └── GreetingResource.java
│   │   └── resources
│   │       └── META-INF
│   │           ├── microprofile-config.properties
│   │           └── resources
│   │               └── index.html
│   └── test
│       └── java
│           └── org
│               └── acme
│                   └── quickstart
│                       ├── GreetingResourceTest.java
│                       └── NativeGreetingResourceIT.java
└── target
```

### pom.xml

Look at the dependencies in the POM file. We can notice that there are dependencies for RestEasy (https://resteasy.github.io/) and ArC runtime (ArC is a CDI-based dependency injection solution tailored for Quarkus architecture), this allow us to implement REST applications.

```
  <dependencies>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-resteasy</artifactId>
    </dependency>
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-arc</artifactId>
    </dependency>
```
Also we will found Maven dependencies for JUnit and REST Assured (http://rest-assured.io/). Testing REST services is cool, we don't want to have only crazy exposed endpoints, what we need is reliable and tested services. So you can implement test cases using JUnit.

```
    <dependency>
      <groupId>io.quarkus</groupId>
      <artifactId>quarkus-junit5</artifactId>
    </dependency>
    <dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>rest-assured</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>
```

### The Dockerfile

This is a very cool feature, our application is container-ready! If you want to create a Docker container with the application inside you should run the following Maven commands before to build the container:

Download Graal VM image and package the code. If you want to learn more about GraalVM just go here: https://www.graalvm.org/

```
mvn package -Pnative -Dnative-image.docker-build=true
```

Then build the Docker image:
```
docker build -f src/main/docker/Dockerfile -t quarkus/getting-started .
```

This is what is generated after to package the Docker image:

```
└── target
    ├── classes
    │   ├── META-INF
    │   │   ├── microprofile-config.properties
    │   │   └── resources
    │   │       └── index.html
    │   ├── native-image.properties
    │   ├── org
    │   │   └── acme
    │   │       └── quickstart
    │   │           └── GreetingResource.class
    │   └── quarkus.log
    ├── generated-sources
    │   └── annotations
    ├── generated-test-sources
    │   └── test-annotations
    ├── getting-started-1.0-SNAPSHOT.jar
    ├── getting-started-1.0-SNAPSHOT-runner
    ├── getting-started-1.0-SNAPSHOT-runner.jar
    ├── lib
    │   ├── commons-codec.commons-codec-1.10.jar
    │   ├── commons-io.commons-io-2.5.jar
    │   ├── commons-logging.commons-logging-1.2.jar
    │   ├── com.sun.activation.jakarta.activation-1.2.1.jar
    │   ├── io.quarkus.arc.arc-runtime-0.11.0.jar
    │   ├── io.quarkus.quarkus-arc-runtime-0.11.0.jar
    │   ├── io.quarkus.quarkus-core-runtime-0.11.0.jar
    │   ├── io.quarkus.quarkus-jaxb-runtime-0.11.0.jar
    │   ├── io.quarkus.quarkus-resteasy-common-runtime-0.11.0.jar
    │   ├── io.quarkus.quarkus-resteasy-runtime-0.11.0.jar
    │   ├── io.quarkus.quarkus-undertow-runtime-0.11.0.jar
    │   ├── io.smallrye.smallrye-config-1.3.5.jar
    │   ├── io.undertow.undertow-core-2.0.17.Final.jar
    │   ├── io.undertow.undertow-servlet-2.0.17.Final.jar
    │   ├── javax.annotation.javax.annotation-api-1.3.2.jar
    │   ├── javax.el.javax.el-api-3.0.0.jar
    │   ├── javax.enterprise.cdi-api-2.0.SP1.jar
    │   ├── javax.inject.javax.inject-1.jar
    │   ├── javax.interceptor.javax.interceptor-api-1.2.jar
    │   ├── javax.validation.validation-api-2.0.1.Final.jar
    │   ├── javax.xml.bind.jaxb-api-2.3.1.jar
    │   ├── net.jcip.jcip-annotations-1.0.jar
    │   ├── org.apache.httpcomponents.httpclient-4.5.6.jar
    │   ├── org.apache.httpcomponents.httpcore-4.4.10.jar
    │   ├── org.eclipse.microprofile.config.microprofile-config-api-1.3.jar
    │   ├── org.graalvm.sdk.graal-sdk-1.0.0-rc12.jar
    │   ├── org.jboss.logging.jboss-logging-3.3.2.Final.jar
    │   ├── org.jboss.logging.jboss-logging-annotations-2.1.0.Final.jar
    │   ├── org.jboss.logmanager.jboss-logmanager-embedded-1.0.0.jar
    │   ├── org.jboss.resteasy.resteasy-core-4.0.0.Beta8.jar
    │   ├── org.jboss.resteasy.resteasy-core-spi-4.0.0.Beta8.jar
    │   ├── org.jboss.slf4j.slf4j-jboss-logging-1.1.0.Final.jar
    │   ├── org.jboss.spec.javax.servlet.jboss-servlet-api_4.0_spec-1.0.0.Final.jar
    │   ├── org.jboss.spec.javax.ws.rs.jboss-jaxrs-api_2.1_spec-1.0.2.Final.jar
    │   ├── org.jboss.spec.javax.xml.bind.jboss-jaxb-api_2.3_spec-1.0.1.Final.jar
    │   ├── org.jboss.threads.jboss-threads-3.0.0.Alpha4.jar
    │   ├── org.jboss.xnio.xnio-api-3.6.5.Final.jar
    │   ├── org.jboss.xnio.xnio-nio-3.6.5.Final.jar
    │   ├── org.osgi.org.osgi.annotation.versioning-1.0.0.jar
    │   ├── org.reactivestreams.reactive-streams-1.0.2.jar
    │   ├── org.slf4j.slf4j-api-1.7.25.jar
    │   ├── org.wildfly.common.wildfly-common-1.5.0.Final-format-001.jar
    │   ├── org.wildfly.security.wildfly-elytron-asn1-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-auth-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-auth-server-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-base-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-credential-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-permission-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-ssl-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-util-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-x500-2.0.0.Alpha1.jar
    │   ├── org.wildfly.security.wildfly-elytron-x500-cert-2.0.0.Alpha1.jar
    │   └── org.wildfly.security.wildfly-elytron-x500-cert-util-2.0.0.Alpha1.jar
    ├── maven-archiver
    │   └── pom.properties
    ├── maven-status
    │   └── maven-compiler-plugin
    │       ├── compile
    │       │   └── default-compile
    │       │       ├── createdFiles.lst
    │       │       └── inputFiles.lst
    │       └── testCompile
    │           └── default-testCompile
    │               ├── createdFiles.lst
    │               └── inputFiles.lst
    ├── quarkus.log
    ├── reports
    │   ├── call_tree_getting-started-1.0-SNAPSHOT-runner_20190315_004207.txt
    │   ├── used_classes_getting-started-1.0-SNAPSHOT-runner_20190315_004210.txt
    │   └── used_packages_getting-started-1.0-SNAPSHOT-runner_20190315_004210.txt
    ├── surefire-reports
    │   ├── org.acme.quickstart.GreetingResourceTest.txt
    │   └── TEST-org.acme.quickstart.GreetingResourceTest.xml
    ├── test-classes
    │   ├── io
    │   │   ├── quarkus
    │   │   │   ├── arc
    │   │   │   │   ├── runtime
    │   │   │   │   └── setup
    │   │   │   ├── deployment
    │   │   │   │   └── steps
    │   │   │   ├── runner
    │   │   │   └── runtime
    │   │   │       └── generated
    │   │   └── undertow
    │   │       └── server
    │   │           └── protocol
    │   │               └── ajp
    │   ├── javax
    │   │   └── enterprise
    │   │       └── context
    │   │           └── control
    │   ├── META-INF
    │   │   └── services
    │   └── org
    │       ├── acme
    │       │   └── quickstart
    │       │       ├── GreetingResourceTest.class
    │       │       └── NativeGreetingResourceIT.class
    │       └── jboss
    │           └── logmanager
    │               └── formatters
    ├── transformed-classes
    ├── wiring-classes
    │   ├── io
    │   │   └── quarkus
    │   │       ├── arc
    │   │       │   ├── ActivateRequestContextInterceptor_Bean.class
    │   │       │   ├── runtime
    │   │       │   │   └── LifecycleEventRunner_Bean.class
    │   │       │   └── setup
    │   │       │       └── Default_ComponentsProvider.class
    │   │       ├── deployment
    │   │       │   └── steps
    │   │       │       ├── ArcAnnotationProcessor$build4.class
    │   │       │       ├── LifecycleEventsBuildStep$startupEvent9.class
    │   │       │       ├── LoggingResourceProcessor$setupLoggingRuntimeInit2.class
    │   │       │       ├── LoggingResourceProcessor$setupLoggingStaticInit1.class
    │   │       │       ├── ResteasyScanningProcessor$setupInjection6.class
    │   │       │       ├── UndertowArcIntegrationBuildStep$integrateRequestContext5.class
    │   │       │       ├── UndertowBuildStep$boot8.class
    │   │       │       └── UndertowBuildStep$build7.class
    │   │       ├── runner
    │   │       │   ├── ApplicationImpl1.class
    │   │       │   ├── AutoFeature.class
    │   │       │   └── GeneratedMain.class
    │   │       └── runtime
    │   │           └── generated
    │   │               ├── ConfigHelper.class
    │   │               ├── ConfigHelperData.class
    │   │               └── ConfigRoot.class
    │   ├── javax
    │   │   └── enterprise
    │   │       └── context
    │   │           └── control
    │   │               └── ActivateRequestContext_Shared_AnnotationLiteral.class
    │   ├── META-INF
    │   │   ├── quarkus-default-config.properties
    │   │   └── services
    │   │       └── io.quarkus.arc.ComponentsProvider
    │   └── org
    │       └── acme
    │           └── quickstart
    │               └── GreetingResource_Bean.class
    └── wiring-devmode
        ├── io
        │   └── quarkus
        │       ├── arc
        │       │   ├── ActivateRequestContextInterceptor_Bean.class
        │       │   └── runtime
        │       │       └── LifecycleEventRunner_Bean.class
        │       └── runtime
        │           └── generated
        │               ├── ConfigHelper.class
        │               ├── ConfigHelperData.class
        │               └── ConfigRoot.class
        └── javax
            └── enterprise
                └── context
                    └── control
                        └── ActivateRequestContext_Shared_AnnotationLiteral.class
```

There are, under the lib folder, all the dependencies for the application and also, under target folder, the executable file of the app. For this application it is a 20 MB executable file:

```
➜  quarkus ll target/*-runner
-rwxr-xr-x 1 root root 20M Mar 14 18:43 target/getting-started-1.0-SNAPSHOT-runner
```

After build the container, we will have a 125MB docker container for this small application. What do you think about the container size?:
```
➜  quarkus docker images
REPOSITORY                                      TAG                 IMAGE ID            CREATED             SIZE
quarkus/getting-started                         latest              8e0bac93f64e        17 hours ago        125MB
```

What the Dockerfile does is to start from a minimal Fedora image, then copy and run the executable file of the application. This application is exposed through 8080 port.

```
FROM registry.fedoraproject.org/fedora-minimal
WORKDIR /work/
COPY target/*-runner /work/application
RUN chmod 775 /work
EXPOSE 8080
CMD ["./application", "-Dquarkus.http.host=0.0.0.0"]
```

### The Service

Let's take a look into the implementation class of the service. It is in the GreetingResource.java file.

```
package org.acme.quickstart;

import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.core.MediaType;

@Path("/hello")
public class GreetingResource {

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String hello() {
        return "hello";
    }
}
```

Just that! If you are familiar with JAX-RS you will notice that there is no application class. That is one of the main differences when you use Quarkus, you don't need to create an application class. They (Quarkus) say that application class is supported but not required. In case we need to add an application class, we can do this using annotations (ApplicationScoped or RequestScoped). I think this is cool, our code will be clean.

# Hot deployment

Probably you noticed that we run the following Maven command with dev at the end of the line when we started the app for the first time.

```
mvn compile quarkus:dev
```

What this means? Quarkus have a development mode. This is very cool when you want to increase the developer productivity. This means that when you change your source code (including resource files), those changes will be available when you send a new request to your services. You don't need to stop and start your application again when it is running on development mode. This is very nice, just change your code, test it again and you are done. Try it!

I made some changes in the code. Let's see how the hot deployment works:

```
2019-03-15 12:24:30,883 INFO  [io.qua.dep.QuarkusAugmentor] (main) Beginning quarkus augmentation
2019-03-15 12:24:31,636 INFO  [io.qua.dep.QuarkusAugmentor] (main) Quarkus augmentation completed in 753ms
2019-03-15 12:24:31,942 INFO  [io.quarkus] (main) Quarkus 0.11.0 started in 1.233s. Listening on: http://127.0.0.1:8080
2019-03-15 12:24:31,944 INFO  [io.quarkus] (main) Installed features: [cdi, resteasy]
2019-03-15 12:25:29,143 INFO  [io.qua.dev] (XNIO-1 task-1) Changes source files detected, recompiling [/home/curso/quarkus/src/main/java/org/acme/quickstart/GreetingResource.java]
2019-03-15 12:25:29,815 INFO  [io.quarkus] (XNIO-1 task-1) Quarkus stopped in 0.004s
2019-03-15 12:25:29,815 INFO  [io.qua.dep.QuarkusAugmentor] (XNIO-1 task-1) Beginning quarkus augmentation
2019-03-15 12:25:30,136 INFO  [io.qua.dep.QuarkusAugmentor] (XNIO-1 task-1) Quarkus augmentation completed in 321ms
2019-03-15 12:25:30,155 INFO  [io.quarkus] (XNIO-1 task-1) Quarkus 0.11.0 started in 0.340s. Listening on: http://127.0.0.1:8080
2019-03-15 12:25:30,156 INFO  [io.quarkus] (XNIO-1 task-1) Installed features: [cdi, resteasy]
2019-03-15 12:25:30,157 INFO  [io.qua.dev] (XNIO-1 task-1) Hot replace total time: 1.016s 
2019-03-15 12:26:32,610 INFO  [io.qua.dev] (XNIO-1 task-1) Changes source files detected, recompiling [/home/curso/quarkus/src/main/java/org/acme/quickstart/GreetingResource.java]
2019-03-15 12:26:32,734 INFO  [io.quarkus] (XNIO-1 task-1) Quarkus stopped in 62.923s
2019-03-15 12:26:32,736 INFO  [io.qua.dep.QuarkusAugmentor] (XNIO-1 task-1) Beginning quarkus augmentation
2019-03-15 12:26:32,986 INFO  [io.qua.dep.QuarkusAugmentor] (XNIO-1 task-1) Quarkus augmentation completed in 250ms
2019-03-15 12:26:33,013 INFO  [io.quarkus] (XNIO-1 task-1) Quarkus 0.11.0 started in 0.278s. Listening on: http://127.0.0.1:8080
2019-03-15 12:26:33,014 INFO  [io.quarkus] (XNIO-1 task-1) Installed features: [cdi, resteasy]
2019-03-15 12:26:33,020 INFO  [io.qua.dev] (XNIO-1 task-1) Hot replace total time: 0.411s 
```

The application started in 1.233 seconds and the hot replacements were about 1.016 seconds and 0.411 seconds. Very fast!

# Repo

If you want to take a look into the code, just clone the repo:
https://github.com/bellrauthien/quarkus.git

# Conclusions

1. I will make tests with other frameworks and libraries such as Helidon and others just to compare the starting time and resource usage (CPU, Memory), the executable file size, the container size and others.
2. I like very much the hot deployment for development mode. I think it is useful when you are coding and you don't want to waste time restarting the application.
3. I think the starting time is very fast, I need to compare with other technologies but I think Quarkus is very decent.
4. I like that it is container ready (you will have a Dockerfile) but I would like to have an app.yml for K8s-ready apps. This can be a good new feature. (I did not notice this, but they did it. They added a knative folder with all needed for k8s deployment).
5. I will to collect some metrics for this and more applications and compare the performance between different technologies. That will be interesting.

# Update

I did build a Docker container for a Helidon similar app. The results are the following.

## Containers

This is the size of the Docker containers, Quarkus container smaller than the Helidon container:

```
➜  helidon-quickstart-mp docker images
REPOSITORY                                      TAG                 IMAGE ID            CREATED             SIZE
helidon-quickstart-mp                           latest              d9debbc656fd        4 seconds ago       210MB
quarkus/getting-started                         latest              8e0bac93f64e        18 hours ago        125MB
```
## Maven Packages

This is the size of Maven packages for both applications:

```
-rw-r--r-- 1 curso curso 5.3K Mar 14 18:39 getting-started-1.0-SNAPSHOT.jar
-rw-r--r-- 1 curso curso  11K Mar 15 12:38 helidon-quickstart-mp.jar
```
Helidon package is bigger than Quarkus.