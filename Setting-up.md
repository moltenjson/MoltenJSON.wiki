**Content**:

* [Not using any build system](https://github.com/ReflxctionDev/SimpleJSON/wiki/Setting-up#not-using-any-build-system)
* [Using Maven](https://github.com/ReflxctionDev/SimpleJSON/wiki/Setting-up#using-maven)
* [Using Gradle](https://github.com/ReflxctionDev/SimpleJSON/wiki/Setting-up#using-gradle)

=========================================

SimpleJSON, as a library, **does** need to be added in production in order to be usable. Depending on your build-system (Ant, Gradle, Maven, None, etc.), this process will vary.

# Not using any build system
If your project does not use a specific build system, and instead adds all libraries as **external JARs (included in project classpath)**, then you may consider doing the same with SimpleJSON. 

With every build, **sources JAR**, **(sometimes) javadoc JAR**, and **implementation JAR** are released and are found in the [releases area](https://github.com/ReflxctionDev/SimpleJSON/releases).

**Latest release** can be found [here](https://github.com/ReflxctionDev/SimpleJSON/releases/latest).

# Using **Maven**
Maven is a build system released and maintained by **Apache**. It's a powerful **XML-based** system which is very easy to use, giving developers a great opportunity to manage dependencies in an extremely clean matter.

**Using SimpleJSON in Maven**:

SimpleJSON hasn't been (yet) deployed to Maven central, so as for now you can use the library freely from **JitPack Services**. Simply add this to your **pom.xml**:

 ```xml
<repositories>
    <repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
    </repository>
</repositories>
```

...and to your dependencies:
```xml
<dependency>
	 <groupId>com.github.ReflxctionDev</groupId>
	 <artifactId>SimpleJSON</artifactId>
	    <version>VERSION</version>
</dependency>
```

# Using **Gradle**

Gradle is a build system released by **Groovy**. It's feature-rich and very human-friendly, allowing developers to approach their tasks without messing their hands up.

**Using SimpleJSON in Gradle**:

Simply add the following lines to your **build.gradle**:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

...and to your dependencies:
```grovy
compile 'com.github.ReflxctionDev:SimpleJSON:VERSION'
```