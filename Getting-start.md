From project `build.gradle` (or `settings.gradle`), add Jitpack maven
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```
Then add required dependencies to your app/build.gradle
```groovy
dependencies {
    implementation "com.github.sun-asterisk.tech-standard-android-auth:core:${latest_version}" // required
    
    implementation "com.github.sun-asterisk.tech-standard-android-auth:credentialauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:googleauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:googlefirebaseauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:facebookauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:facebookfirebaseauth:${latest_version}"
}
```

For more installation detail, read library wiki.
