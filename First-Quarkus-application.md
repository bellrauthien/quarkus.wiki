# Before to begin
We will need:
* Any IDE
* JDK installed and JAVA_HOME exported
* Apache Maven 3.5.3+

# Create the code project
To create the code you only need the following Maven command:

mvn io.quarkus:quarkus-maven-plugin:0.11.0:create \
    -DprojectGroupId=org.acme \
    -DprojectArtifactId=getting-started \
    -DclassName="org.acme.quickstart.GreetingResource" \
    -Dpath="/hello"