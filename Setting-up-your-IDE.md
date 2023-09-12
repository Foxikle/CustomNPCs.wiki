## Installing CustomNPCs into your build enviornment
_This guide assumes you are using a build system like [maven](https://maven.apache.org/) or [gradle](https://gradle.org/)._

# Maven Users
To get started using maven, go to your `pom.xml`
Add my maven repository
```xml
<repository>
    <id>foxikle-public</id>
    <name>Foxikle Repository</name>
    <url>https://repo.foxikle.dev/public</url>
</repository>
```
Then add CustomNPCs as a dependency
```xml
<dependency>
    <groupId>dev.foxikle</groupId>
    <artifactId>customnpcs</artifactId>
    <version>VERSION</version>
</dependency>
```
The latest version as of writing is 1.4

Then you must exclude the artifact from the maven shade plugin.
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.2.4</version>
    <executions>
        <execution>
        <phase>package</phase>
        <goals>
            <goal>shade</goal>
        </goals>
            <configuration>
                <artifactSet>
                    <excludes>
                        <exclude>dev.foxikle:customnpcs</exclude>
                    </excludes>
                </artifactSet>
                <createDependencyReducedPom>false</createDependencyReducedPom>
            </configuration>
        </execution>
    </executions>
</plugin>
```

# Gradle Users (Kotlin)
Add my maven repository
```kt
maven("https://repo.foxikle.dev/public")
```
and add CustomNPCs as a dependency.
###### NOTE: It is critical that you use `compileOnly`, as this doesn't shade the artifact into the final jar. 
```kt
compileOnly("dev.foxikle:customnpcs:VERSION")
```
The latest version as of writing is 1.4

# Gradle Users (Groovy)
Add my maven repository
```groovy
maven {
    name "foxikle"
    url "https://repo.foxikle.dev/<repository>"
}

```
and add CustomNPCs as a dependency.
###### NOTE: It is critical that you use `compileOnly`, as this doesn't shade the artifact into the final jar. 
```kt
compileOnly "dev.foxikle:customnpcs:VERSION"
```
The latest version as of writing is 1.4


Now your build enviornment should be ready to start using the CustomNPCs API!