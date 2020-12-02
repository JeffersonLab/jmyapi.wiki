

## Publishing Releases to Bintray
To publish a new release to the Bintray artifact repository ensure you have a gradle.properties file in your ~/.gradle directory with the following values:

bintrayUser=<user>
bintrayApiKey=<password>

Update the version number in the build.gradle file and commit and push to GitHub.

Next execute:

```
gradlew build
gradlew bintrayUpload
gradlew bintrayPublish
```