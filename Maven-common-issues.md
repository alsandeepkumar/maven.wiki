# How to solve “Plugin execution not covered by lifecycle configuration” for Maven Builds
What a mess. I don't remeber where I found this but I had to add the following to get m2Eclipse to be happy. Even more sad is that it isn't exactly easy to understand why this tag is needed...

      <pluginManagement>
        <plugins>
            <!--This plugin's configuration is used to store Eclipse 
                m2e settings only. It has no influence on the Maven build itself. -->
            <plugin>
                <groupId>org.eclipse.m2e</groupId>
                <artifactId>lifecycle-mapping</artifactId>
                <version>1.0.0</version>
                <configuration>
                    <lifecycleMappingMetadata>
                        <pluginExecutions>
                            <pluginExecution>
                                <pluginExecutionFilter>
                                    <groupId>org.codehaus.mojo</groupId>
                                    <artifactId>aspectj-maven-plugin</artifactId>
                                    <versionRange>[1.0,)</versionRange>
                                    <goals>
                                        <goal>test-compile</goal>
                                        <goal>compile</goal>
                                    </goals>
                                </pluginExecutionFilter>
                                <action>
                                    <execute />
                                </action>
                            </pluginExecution>
                        </pluginExecutions>
                    </lifecycleMappingMetadata>
                </configuration>
            </plugin>
        </plugins>
    </pluginManagement>
There were a number of other issues with the m2Eclipse plug-in that simply didn't work with Spring Data. In the end I disabled m2Eclipse in favor of the Apache Eclipse plug-in.


# Eclipse - plugin execution not covered by lifecycle configuration
![](http://i.stack.imgur.com/8ixNW.png)