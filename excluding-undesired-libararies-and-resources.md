Use the exclude option for exclusion libraries
```
        <dependency>
            <groupId>org.uengine</groupId>
            <artifactId>essencia-portal</artifactId>
            <classifier>classes</classifier>
            <version>${uengine.essencia.version}</version>
            <scope>compile</scope>
            <exclusions>
                <exclusion>  <!-- declare the exclusion here -->
                    <groupId>com.itextpdf</groupId>
                    <artifactId>itextpdf</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
```

For the web resource exclusion, use the packagingExcludes option in maven overlay plugin too.
```
<plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>3.0.0</version>
                <configuration>
                    <overlays>
                        <overlay>
                            <groupId>org.uengine</groupId>
                            <artifactId>essencia-portal</artifactId>
                            <excludes>
                                <exclude>scripts/ext.ux.gantt/**</exclude>
                                <exclude>jira/**</exclude>
                                <exclude>scripts/ext.v.3.1.1/**</exclude>
                            </excludes>
                        </overlay>
                    </overlays>

                    <packagingExcludes>
                        WEB-INF/lib/*.jar
                        scripts/ext*/**
                        scripts/ext.ux.gantt/**
                        scripts/ext.v.3.1.1/**
                    </packagingExcludes>
                </configuration>
            </plugin>
            
```