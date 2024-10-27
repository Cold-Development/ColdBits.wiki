[![ColdBits](https://imgur.com/RN0PdF0.png)](https://github.com/Cold-Development/ColdBits)<br>
--
* You can use ColdBitsAPI to hook your plugin into it.<br>
* This API is good to use since `org.black_ixx`'s API (_original creator_) is proxied in `dev.padrewin`.<br>
* This meaning that, if you change ColdBits plugins, there are NO changes in how other plugins will work with PremiumPoints. (_nothing will break_)

## MAVEN

### Add to `pom.xml` as **dependency**.
```pom.xml
<dependency>
  <groupId>dev.padrewin</groupId>
  <artifactId>coldbits</artifactId>
  <version>${version}</version>
</dependency>
```
- check latest API version [**here**](https://hub.colddev.dev/#browse/browse:public-releases:dev%2Fpadrewin%2Fcoldbits)

### Add to `pom.xml` as **repository**.
```pom.xml
<repository>
   <id>colddev-repo</id>
   <url>https://repo.colddev.dev</url>
</repository>
```

### Gradle
```gradle
maven { url 'https://repo.colddev.dev/' }
```