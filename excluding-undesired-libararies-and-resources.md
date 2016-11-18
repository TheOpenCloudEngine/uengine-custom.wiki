Use the exclude option when you build the maven overlay

```
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>2.6</version>
                <configuration>
                    <overlays>
                        <overlay>
                            <groupId>org.uengine</groupId>
                            <artifactId>essencia-portal</artifactId>
                            <excludes>
                                <exclude>jira</exclude>
                                <exclude>WEB-INF/lib/itextpdf-5.5.4.jar</exclude>
                            </excludes>
                        </overlay>
                    </overlays>
                </configuration>
            </plugin>

```