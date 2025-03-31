Sometimes it may be desirable for a library to make information about itself available _at runtime_.  For example:

- What is the version of this library?
- When was it build?
- etc


## Proposed alternative solutions



### Properties file 

In your project,  create a template `library.properties`  (or whatever) file and have Maven replace its content at build time using 
[Resource Filtering](https://maven.apache.org/plugins/maven-resources-plugin/examples/filter.html).

Then, at runtime this file must be loaded from classpath so as to present the information.


Firstly, it seems a bit tedious to load something from a file which is static. Why not have it 
directly in the Java source code?

Secondly, loading it is not straight forward. The problem we run into is that there may be other JARs on the classpath which also 
embeds a `library.properties` file. Java does not have a way to directly distinguish between these.
There is for example no way to say: "Please load `library.properties` from the classpath. If several of
these exist then use the one which is from the same JAR as class X". It possible to overcome this with
some clever matching on the [classpath URL](https://docs.oracle.com/javase/8/docs/api/java/lang/ClassLoader.html#getResources-java.lang.String-)
but it is not easy. And not fast.

### JAR Manifest

