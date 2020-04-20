### Dependency Repository Config

Xenn.io Android SDK releases can be reachable from maven public repositories. Be sure that following line is present in your `build.gradle` file

```
repositories {
    mavenCentral()
}
```

### Application Module Config

In app module's build.gradle file, add dependency statement inside of dependencies block : **

```
dependencies {
    implementation group: 'io.xenn', name: 'android-sdk', version: '2.6'
}
```
> Check latest version of SDK from [here](https://mvnrepository.com/artifact/io.xenn/android-sdk)

### Configuring SDK

After resolving dependencies add following line to your Application

```
     Xennio.configure(this, "XENN_SDK_KEY");
```
