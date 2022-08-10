![img](https://img.shields.io/nexus/r/net.suqatri.redicloud.api/api?label=release&nexusVersion=3&server=http%3A%2F%2Frepo.suqatri.net%3A8081%2F)
![img](https://img.shields.io/nexus/s/net.suqatri.redicloud.api/api?label=snapshot&server=http%3A%2F%2Frepo.suqatri.net%3A8081)

## Clone project

Linux / OSX
```
git clone https://github.com/RediCloud/cloud
cd cloud
./gradlew build
```

Windows
```
git clone https://github.com/RediCloud/cloud
cd cloud
gradlew.bat
```
<br>

## Repository
```
maven {
    url = "https://repo.redicloud.dev/repository/maven-snapshots/"
    allowInsecureProtocol = true
}

maven {
    url = "https://repo.redicloud.dev/repository/maven-releases/"
    allowInsecureProtocol = true
}
```

## Dependencies
```
implementation('dev.redicloud.api:api:VERSION')
```
