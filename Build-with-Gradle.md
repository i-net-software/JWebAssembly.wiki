# Build with Gradle
## Load the compiler Gradle plugin

Until there is a stable version of JWebAssembly we recommended the snapshot version. Declare the repository and classpath of the plugin first.

```gradle
buildscript {
    repositories {
        maven { url uri('https://jitpack.io') }
    }
    dependencies {
        classpath 'com.github.i-net-software:jwebassembly-gradle:master-SNAPSHOT'
    }
}
```
And apply the plugin to load it.
```gradle
apply plugin: 'de.inetsoftware.jwebassembly'
```
This implicit apply the Java plugin. We want compile Java sources first and the compile it to the WebAssembly files.

## Library Dependencies
Add the library dependencies. Here also the snapshot version of the JWebAssembly API is recommended currently. You can also add other Java libraries that you need. If there calls into libraries then the needed Java code will be compiled.

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
dependencies {
    compile 'com.github.i-net-software:jwebassembly-api:master-SNAPSHOT'
}
```

## Wasm file name
Like in Java you can optional define a custom file name for the output:

```gradle
archivesBaseName = 'HelloWorld'
```

## Source files
Like in Java you can optional define the source files that want compile if you does not use the defaults. Resources are not supported yet.
```gradle
sourceSets {
    main {
        java {
            srcDir 'src/main/java'
        }
    }
}
```

## wasm task
The wasm files will be build from the `wasm` task.
```gradle
```