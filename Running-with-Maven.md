<a href="https://maven.apache.org" target="_blank">Apache Maven</a> is a build automation tool to manage a project's build, reporting and documentation. 

Maven plugin for running XSpec tests as part of a build is available at [the XSpec org repository](https://github.com/xspec/xspec-maven-plugin-1) (a fork of <a href="http://github.com/adamretter/xspec-maven-plugin" target="_blank">Adam's now inactive one</a>). Another implementation is available at <a href="http://github.com/daisy/xspec-maven-plugin" target="_blank">Daisy's</a>.

An external project, <a href="http://code.google.com/p/jxsl/" target="_blank">jxsl</a>, provides a Maven archetype for XSpec. The goal is to provide everything needed to integrate with Continuous Integration tools for Java (like Hudson, Cruise Control, etc.) See <a href="http://www.balisage.net/Proceedings/vol7/html/Mercier01/BalisageVol7-Mercier01.html" target="_blank">Benoit Mercier's presentation at Balisage 2011</a> for more info.

Another external project, [Maven Plugin for XSpec](https://github.com/nkutsche/xspec-maven-plugin/), is a Maven plugin wrapper to execute the native XSpec framework by an internal ANT process.

## Fetching XSpec file set in Maven

Starting with v2.0, Maven artifact [`io.xspec:xspec`](https://search.maven.org/artifact/io.xspec/xspec) provides `enduser-files` classifier. It is a zip file containing a subset of this repository, chosen for end-users. Files useless for end-users to run XSpec are not included.

For example, with this `pom.xml`

```xml
    <repositories>
        <!-- Added to get the 2.0-SNAPSHOT of XSpec. Can be removed when the 2.0 stable is released -->
        <repository>
            <id>ossrh-snapshot</id>
            <url>http://oss.sonatype.org/content/repositories/snapshots</url>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
    
    <build>
        <plugins>
            <plugin>
                <artifactId>maven-dependency-plugin</artifactId>
                <executions>
                    <execution>
                        <id>unpack-xspec</id>
                        <goals>
                            <goal>unpack</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <artifactItems>
                        <artifactItem>
                            <groupId>io.xspec</groupId>
                            <artifactId>xspec</artifactId>
                            <version>2.0-SNAPSHOT</version>
                            <classifier>enduser-files</classifier>
                            <type>zip</type><!-- tar.gz is also available -->
                        </artifactItem>
                    </artifactItems>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

you can fetch the XSpec file set

```console
$ mvn dependency:unpack
...
[INFO] --- maven-dependency-plugin:2.8:unpack (default-cli) @ ... ---
[INFO] Configured Artifact: io.xspec:xspec:enduser-files:2.0-SNAPSHOT:zip
Downloading from ...
[INFO] Unpacking ...
```

and once fetched, you can run XSpec from there:

```console
$ target/dependency/xspec-2.0-SNAPSHOT/bin/xspec.sh -h
Saxon script not found, invoking JVM directly instead.

SAXON_CP and SAXON_HOME both not set!
Usage: xspec [-t|-q|-s|-c|-j|-catalog file|-h] file

  file           the XSpec document
  -t             test an XSLT stylesheet (the default)
  -q             test an XQuery module (mutually exclusive with -t and -s)
  -s             test a Schematron schema (mutually exclusive with -t and -q)
  -c             output test coverage report (XSLT only)
  -j             output JUnit report
  -catalog file  use XML Catalog file to locate resources
  -h             display this help message
$ ant -buildfile target/dependency/xspec-2.0-SNAPSHOT/build.xml -projecthelp
Buildfile: .../target/dependency/xspec-2.0-SNAPSHOT/build.xml

    Usage:
    
      * Command-line
          https://github.com/xspec/xspec/wiki/Running-with-Ant
          
      * Oxygen XSLT transformation scenario
          https://github.com/xspec/xspec/wiki/Running-with-Oxygen
  
Main targets:

 xspec  Generates the result of XSpec tests
Default target: xspec
```