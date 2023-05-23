Welcome to the tech-standard-android-auth wiki!

This is repo contains multiple helper modules which help you quickly adapt your Authentication
process to your application.<br>
See [sample code](app/src/main/java/com/sun/auth/sample) & each library module for more detail.

## [Authentication with credentials](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication)
This [Credentials auth library](https://github.com/sun-asterisk/tech-standard-android-auth/tree/master/credentialsauth) 
provides a simple way to help you easy to handle credentials authentication and token management.
Some of features are `signIn`, `signOut`, `refreshToken`...

## [Biometric authentication](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Biometric-authentication)
This [Biometric authentication library](https://github.com/sun-asterisk/tech-standard-android-auth/tree/master/biometricauth) 
is a small wrapper `androidx biometric` library which provides a simple way to help you easy to handle biometric authentication. 
Combine with `Credentials auth library` to support your user to use biometric to sign in.


## [Authentication with Google](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication)
There are 2 small libraries built on top of `Firebase authentication` and `Google Sign-In SDK` for android.
1. With [Firebase authentication](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase)
you can manage the authentication result from Firebase. 
2. With [Google Standard authentication](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication)
you get the `GoogleSignInAccount` result directly from Google, and provide signIn info to your BackEnd.

## [Authentication with Facebook](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Facebook-Standard-authentication)
Same with Google, the 2 libraries built on top of `Firebase authentication` and `Facebook SDK` for android.
1. With [Firebase authentication](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Facebook-Authentication-via-Firebase)
you can manage the authentication result from Firebase.
2. With [Facebook Standard authentication](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Facebook-Standard-authentication)
you get the result directly from Facebook, and provide signIn info to your BackEnd.

## Getting started
From project `build.gradle` (or `settings.gradle`), add Jitpack maven
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```
Then add required dependencies to your `app/build.gradle`
```groovy
dependencies {
    implementation "com.github.sun-asterisk.tech-standard-android-auth:core:${latest_version}" // required
    
    implementation "com.github.sun-asterisk.tech-standard-android-auth:credentialsauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:googleauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:googlefirebaseauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:facebookauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:facebookfirebaseauth:${latest_version}"
}
```

For more installation detail, read each library's wiki.

## Run sample project
To run sample project, you need provide some info below
- Add your `google-services.json` to sample `app` folder.
- Replace social keys in `res/keys.xml`

