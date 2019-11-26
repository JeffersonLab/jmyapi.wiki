To publish changes to our internal ACE Artifactory repo ensure you have a gradle.properties file in your ~/gradle directory with the following values:

```
artifactory_user=<user>
artifactory_password=<password>
```
Then execute:
```
gradlew artifactoryPublish
```