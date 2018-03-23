Welcome to the java_game_V2 wiki!
## Get the JavaDoc
With [Maven](https://maven.apache.org/plugins/maven-javadoc-plugin/usage.html):
Add the following line in the pom.xml:
```xml
<project>
    <build>
       <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <version>3.0.0</version>
                <configuration></configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

then in the console: 
```bash
mvn javadoc:javadoc
```
