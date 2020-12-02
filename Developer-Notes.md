

## Publishing Releases to Bintray
To publish a new release to the Bintray artifact repository:

1. Ensure you have a **~/.gradle/gradle.properties** file in your home directory with the following values:

```
bintrayUser=<user>
bintrayApiKey=<password>
```

2. Update the version number in the **build.gradle** file and commit and push to GitHub:

3. Execute:
```
gradlew build
gradlew bintrayUpload
gradlew bintrayPublish
```

## Internal (jlab.org Intranet) MYA Docs
[MYAPI DOCS](http://devweb.acc.jlab.org/controls_web/certified/myapi/)