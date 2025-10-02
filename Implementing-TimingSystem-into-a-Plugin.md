# TimingSystem Implementation

TimingSystem can be implemented into your plugin with [Jitpack](https://jitpack.io/) if you wish to access the plugin's API and Events.

## Maven

To implement TimingSystem via Maven, add the `jitpack.io` repository and `TimingSystem` dependency to your `pom.xml`:

```xml
<repositories>
    <repository>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.elytrarush</groupId>
        <artifactId>TimingSystem</artifactId>
        <version>[VERSION]</version> <!-- Add a tag/commit version here. -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```
