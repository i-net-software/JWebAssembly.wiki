# Getting Started with JWebAssembly
## Add Dependency to API
First you must add the references of the JWebAssembly API to a new Java project in your IDE.

Latest release: **de.inetsoftware:jwebassembly-api:+**

Or Snapshot: **com.github.i-net-software:jwebassembly-api:master-SNAPSHOT**

For Gradle this can look like:
```gradle
repositories {
    jcenter()
    maven { url 'https://jitpack.io' } // for snapshot of the API
}
dependencies {
    compile 'com.github.i-net-software:jwebassembly-api:master-SNAPSHOT'
}
```

For Maven this can look like:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
<dependency>
    <groupId>com.github.i-net-software</groupId>
    <artifactId>jwebassembly-api</artifactId>
    <version>master-SNAPSHOT</version>
</dependency>
```

Tip: Until a stable version is available the snapshot version is the better choice.

## Content of the API
The library jwebassembly-api contains:
* some important annotations. We will see it use later.
* Replacements for native Java methods.
* API to access the DOM.

You can also write or use an alternative API. The compiler is independent of the API.