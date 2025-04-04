Sometimes it may be desirable for a library to make information about itself available _at runtime_.  For example:

- What is the version of this library?
- When was it build?
- etc


## Solution

Suppose you can have a source code file, i.e. `Foo.java` where values are just substituted, for example `"${project.version}"` --> 
`"3.2.14"`. This would seem like the most obvious solution to the problem at hand. No need for "loading" the values from anywhere,
they are merely in the source code itself. Very simple!

However, this is actually tricky with traditional Maven Filtering which is designed to filter on resources, not source
code files. But there is a solution:

Use the [Templating Maven Plugin](https://www.mojohaus.org/templating-maven-plugin/). It was designed for exactly this purpose.

Create Java source code file which exposes static information, for example like this `LibraryInfo` class:

```java
package org.example.serendipity.core;

import java.time.Instant;
import java.util.Optional;
import java.util.regex.Pattern;

/** Static information about this library. */
public class LibraryInfo {

    // This class is meant to be used with the Template Maven Plugin
    // (https://www.mojohaus.org/templating-maven-plugin/)
    //
    // The plugin will replace the ${...} values at build time with values from the Maven session.

    private static final Pattern REPLACEMENT_VAR_PATTERN =
            Pattern.compile("\\$\\{[A-Za-z0-9.\\-_\\[\\]]+}");

    private LibraryInfo() {
    }

    /**
     * Version of library.
     *
     * <p>
     * Returns empty string if unknown, never {@code null}.
     */
    public static String version = fixUnresolved("${project.version}");

    /**
     * Time the library was build/compiled.
     *
     * <p>
     * Returns empty if no build time information is available.
     */
    // Note: This comes from 'maven.build.timestamp' but Maven does not make this property available for 
    // property substition directly. Instead, we have to create a user property for it ('buildTime'). 
    // And then use that as an alias.
    // 
    // Therefore, in the POM this is needed:
    //
    //   <properties>
    //       <buildTime>${maven.build.timestamp}</buildTime> <!-- allow 'maven.build.timestamp' to be available for property substitution -->
    //       ...
    //   </properties>
    //
    public static Optional<Instant> buildTime = getInstant("${buildTime}"); // input string must be in RFC-3339 format


    /**
     * Time of the commit to version control system (VCS) for the commit
     * from which this library was build.
     *
     * <p>
     * Returns empty if unknown/unavailable.
     */
    //
    // Value is from the io.github.git-commit-id:git-commit-id-maven-plugin Maven Plugin
    //
    public static Optional<Instant> vcsCommitTime = getInstant("${git.commit.time}"); // input string must be in RFC-3339 format

    /**
     * Commit identifier in the version control system (VCS) for the commit
     * from which this library was. A commit identifier is typically an SHA-1 value.
     *
     * <p>
     * Also sometimes referred to as a <i>commit reference</i>.
     *
     * <p>
     * Returns empty string if unknown/unavailable, never {@code null}.
     */
    //
    // Value is from the io.github.git-commit-id:git-commit-id-maven-plugin Maven Plugin
    //
    public static String vcsCommitId = fixUnresolved("${git.commit.id}");

    /**
     * URL which allows to browse the exact version of the source code
     * that produced this library. This represents a view of the source code
     * at the time this library was build.
     *
     * <p>
     * For example: {@code 'https://github.com/foo/bar/tree/3.0.1'}
     *
     * <p>
     * Returns empty string if unknown/unavailable, never {@code null}.
     */
    public static String vcsUrl = fixUnresolved("${scm.url}");

    /**
     * URL for the home page for the project which produced this library.
     * <p>
     * Returns empty string if unknown, never {@code null}.
     */
    public static String projectUrl = fixUnresolved("${project.url}");

    /**
     * Name of license which applies to this library.
     * For example: {@code 'The Apache License, Version 2.0'}.
     *
     * <p>
     * Returns empty string if unknown or no license, never {@code null}.
     *
     * @see #licenseUrl
     */
    public static String licenseName = fixUnresolved("${project.licenses[0].name}");

    /**
     * URL from where the full license text can be retrieved for the license which applies to this library.
     * For example: {@code 'https://www.apache.org/licenses/LICENSE-2.0.txt'}.
     *
     * <p>
     * Returns empty string if unknown or no license, never {@code null}.
     *
     * @see #licenseName
     */
    public static String licenseUrl = fixUnresolved("${project.licenses[0].url}");


    /**
     * Replaces unresolved placeholders with an empty string.
     *
     * Note that unresolved placeholders typically point to a flaw in your POM or similar.
     * Therefore, you may want to skip this logic and deal with it as a runtime failure
     * instead? Or simply not deal with it?
     */
    private static String fixUnresolved(String str) {
        if (str == null || str.isEmpty()) {
            return str;
        }
        return REPLACEMENT_VAR_PATTERN
                .matcher(str).replaceAll("");
    }

    private static Optional<Instant> getInstant(String str) {
        String s = fixUnresolved(str);
        if (s == null || (s.isEmpty())) {
            return Optional.empty();
        }
        return Optional.of(Instant.parse(s));
    }
}
```


Place the file in `src/main/java-templates/<classpath-as-path>/LibraryInfo.java`. Regarding the classpath, I recommend to place the file in the package's root.

Apply plugin configuration to your POM:

```xml
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>templating-maven-plugin</artifactId>
        <executions>
          <execution>
            <goals><goal>filter-sources</goal></goals>
          </execution>
        </executions>
      </plugin>

      <!-- get Git information and make it available as Maven props -->
      <plugin>
        <groupId>io.github.git-commit-id</groupId>
        <artifactId>git-commit-id-maven-plugin</artifactId>
        <executions>
          <execution>
            <id>get-the-git-infos</id>
            <goals>
              <goal>revision</goal>
            </goals>
            <phase>initialize</phase>
          </execution>
        </executions>
      </plugin>
```

## Proposed alternative solutions

Some other solutions to the problem that  .. and why I don't recommend them.

### Properties file 

In your project, create a template `library.properties`  (or whatever) file and have Maven replace its content at build time using 
[Resource Filtering](https://maven.apache.org/plugins/maven-resources-plugin/examples/filter.html).

Then, at runtime this file must be loaded from classpath so as to present the information.

But this is sub-optimal:

Firstly, it seems a bit tedious to load something from a file which is static. Why not have it 
directly in the Java source code?

Secondly, loading it is not straight forward. The problem we run into is that there may be other JARs on the classpath which also 
embeds a `library.properties` file. Java does not have a way to directly distinguish between these.
There is for example no way to say: "Please load `library.properties` from the classpath. If several of
these exist then use the one which is from the same JAR as class X". It possible to overcome this with
some clever matching on the [classpath URL](https://docs.oracle.com/javase/8/docs/api/java/lang/ClassLoader.html#getResources-java.lang.String-)
but it is not easy. And not fast.

### JAR Manifest

The [JAR specification](https://docs.oracle.com/en/java/javase/21/docs/specs/jar/jar.html) details that a JAR can
have any number of name-value pairs in its Manifest. This would seem like the obvious place to put library information.

However, this solution suffers from the same problems as the properties file solution presented above, namely 
that loading the Manifest from the classpath in a way that is unambiguous is really hard.