Clone this project: git clone 

## Modify the build.xml file

The values of `groupId` and `artifactId` should be significant even if they won't be exposed publicly (unless you want to publish your artifacts to a public repository e.g. [Maven Central](http://central.sonatype.org/)).

Here is the example for Canadensys:
```xml
<groupId>net.canadensys</groupId>
<artifactId>canadensys-web-theme</artifactId>
<version>0.1</version>
```

If you do not plan to publish your artifacts to a public repository, you could also remove the `maven-gpg-plugin` section from your `pom.xml` file.
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-gpg-plugin</artifactId>
  ...
</plugin>
```
All other sections referring to Canadensys can be updated or removed (e.g. `<licenses>`, `<scm>`, `<developers>`).