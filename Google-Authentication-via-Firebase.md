# Features

- [SignIn Google with Firebase Authentication](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase#signin-google-with-firebase-authentication)
- [Check signed in status](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase#check-signed-in-status)
- [Gets signed in FirebaseUser](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase#gets-signed-in-firebaseuser)
- [SignOut current user](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase#signout-current-user)
- [Gets Firebase Multiple Auth Providers UserInfo](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase#gets-firebase-multiple-auth-providers-userinfo)
- [Check and show OneTap UI](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Authentication-via-Firebase#check-and-show-onetap-ui)

# Installation

## Prerequisites
- Android 23+
- Before you start using Google Authentication via Firebase, you must [Add Firebase to your project](https://firebase.google.com/docs/android/setup).

## Add library
From project `build.gradle` (or `settings.gradle`), add Jitpack maven
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```
Add these dependencies to your `app/build.gradle`
```groovy
dependencies {
    implementation "com.github.sun-asterisk.tech-standard-android-auth:core:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:googlefirebaseauth:${latest_version}"
}
```

# Usage

## SignIn Google with Firebase Authentication

### Setup your GoogleConfig
From `Application` class, call `initGoogleAuth` method

```kt
private fun setupGoogleFirebaseAuth() {
    initGoogleAuth(
        webClientId = getString(R.string.google_web_client_id),
    ) {
        enableOneTapSignIn = false
        enableFilterByAuthorizedAccounts = false // work only when enableOneTapSignIn is true
        // ... other configs
    }
}
```
### Initialize activity/fragment with callbacks you want to get result.

```kt
fun initGoogleSignIn(activity: FragmentActivity) {
    GoogleFirebaseAuth.initialize(
        activity,
        signInCallback = object : SignInCallback {
            override fun onResult(authResult: AuthResult?, error: Throwable?) {
                // Handle authentication result or error
            }
        },
        signOutCallback = object : SignOutCallback {
            override fun onResult(error: Throwable?) {
                // Handle signOut error if have
            }
        },
    )
}
```
### Call signIn method
```kt
fun onClick(view: View) {
   GoogleFirebaseAuth.signIn()
}
```
### Sequence diagram

![googlefirebase](https://user-images.githubusercontent.com/49388417/220817899-da12d365-a724-47c7-aa46-835aa3ae67ad.png)

## Check signed in status
To verify the current signed in status
```kt
fun isSignedIn(): Boolean {
    return GoogleFirebaseAuth.isSignedIn()
}
```
## Gets signed in FirebaseUser
```kt
fun getUser(): FirebaseUser? {
    return GoogleFirebaseAuth.getUser()
}
```
## SignOut current user
```kt
fun signOut() {
    GoogleFirebaseAuth.signOut()
}
```
## Gets Firebase Multiple Auth Providers UserInfo
You can allow users to sign in to your app using [multiple authentication providers](https://firebase.google.com/docs/auth/android/account-linking) by linking auth provider credentials to an existing user account. Users are identifiable by the same Firebase user ID regardless of the authentication provider they used to sign in. For example, a user who signed in with a password can link a Google account and sign in with either method in the future. Or, an anonymous user can link a Facebook account and then, later, sign in with Facebook to continue using your app.

To get the UserInfo of linked account 
```kt
fun getUserInfo(): UserInfo? {
    return GoogleFirebaseAuth.getLinkedAccounts(PROVIDER_GOOGLE)
}
```
## Check and show OneTap UI
This module also supports [OneTap Sign-in](https://developers.google.com/identity/one-tap/android/overview) UI

### Enable OneTap sign-in in config
```kt
initGoogleAuth(...) {
    enableOneTapSignIn = true
    enableFilterByAuthorizedAccounts = true
}
```
### Notes
- If a user cancels several OneTap UI prompts in a row, the One Tap client will not prompt the user for the next 24 hours.
- In development mode, you can reset the cooldown by clearing Google Play services' app storage.
### Sequence diagram
![googleFirebaseOneTap](https://user-images.githubusercontent.com/49388417/220819043-aec0da99-5b95-45bc-9c2d-fd7fcf1aeef3.png)

# Documentation
## [GoogleConfig](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/googlefirebaseauth/src/main/java/com/sun/auth/google/firebase/GoogleConfig.kt)
| **Method / field**                        | **Purpose**                                        |
|-------------------------------------------|----------------------------------------------------|
| webClientId : String                      | The web client id from Google Cloud console        |
| enableOneTapSignIn: Boolean               | Config OneTap Sign-in, default true                |
| enableFilterByAuthorizedAccounts: Boolean | Config filter by authorized accounts, default true |
| enableLinkAccounts: Boolean               | Config link multiple Auth Providers, default false |

## [GoogleFirebaseAuth](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/googlefirebaseauth/src/main/java/com/sun/auth/google/firebase/GoogleFirebaseAuth.kt)
| **Method**                                         | **Purpose**                                   |
|----------------------------------------------------|-----------------------------------------------|
| fun signIn(): Unit                                 | Start SignIn process                          |
| fun isSignedIn(): Boolean                          | Check current SignIn status                   |
| fun signOut(): Unit                                | SignOut current user                          |
| fun getUser(): FirebaseUser?                       | Gets current user                             |
| fun getLinkedAccounts(provider: String): UserInfo? | Gets Firebase Multiple Auth Providers UserInfo |
