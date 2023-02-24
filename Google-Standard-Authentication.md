# Features

- [SignIn Google](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#signin-google)
- [Check signed in status](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#check-signed-in-status)
- [Gets signed in account](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#gets-signed-in-account)
- [SignOut current account](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#signout-current-account)
- [Check and show OneTap UI](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#check-and-show-onetap-ui)

# Installation

## Prerequisites
- Android 23+
- Before you start, [Configure a Google API Console project and set up your Android Studio project](https://developers.google.com/identity/sign-in/android/start-integrating).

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
    implementation "com.github.sun-asterisk.tech-standard-android-auth:googleauth:${latest_version}"
}
```

# Usage

## SignIn Google

### Setup your GoogleConfig
From `Application` class, call `initGoogleAuth` method

```kt
initGoogleAuth(
     webClientId = getString(R.string.google_web_client_id),
     signInOptions = GoogleSignInOptions.Builder(GoogleSignInOptions.DEFAULT_SIGN_IN)
          .requestEmail()
          .requestIdToken(getString(R.string.google_web_client_id))
          .requestProfile()
          .build(),
) {
     enableOneTapSignIn = true
     //.. other config
}
            
```
### Initialize activity/fragment with callbacks you want to get result.

```kt
fun initGoogleSignIn(activity: FragmentActivity) {
    GoogleStandardAuth.initialize(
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
        oneTapSignInCallback = object : OneTapSignInCallback {
            override fun onResult(credential: SignInCredential?, error: Throwable?) {
                // Handle signIn credential from OneTap Sign-in or error
            }
        }
    )
}
```
### Call signIn method
```kt
fun onClick(view: View) {
   GoogleStandardAuth.signIn()
}
```
### Sequence diagram

![googleStandard](https://user-images.githubusercontent.com/49388417/220823713-74734a22-9bc4-424d-8a37-c2dcc9189a9c.png)

## Check signed in status
```kt
fun isSignedIn(): Boolean {
    return GoogleStandardAuth.isSignedIn()
}
```
## Gets signed in account
```kt
fun getUser(): GoogleSignInAccount? {
    return GoogleStandardAuth.getUser()
}
```
## SignOut current account
```kt
fun signOut(revokeAccess: Boolean) {
    GoogleStandardAuth.signOut(revokeAccess)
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
### Show OneTap Sign-In account manually
> It's important to implement your own rate limiting of One Tap sign-in prompts. If you don't, and a user cancels several prompts in a row, the One Tap client will not prompt the user for the next 24 hours.

So, this module allows you manually show OneTap Sign-In if needed. [More detail](https://developers.google.com/identity/one-tap/android/get-saved-credentials#disable-one-tap)
```kt
fun showOneTapSignIn() {
    GoogleStandardAuth.showOneTapSignIn()
}
```
To know whenever user cancel the OneTap Sign-in process
```kt
    oneTapSignInCallback = object : OneTapSignInCallback {
         override fun onResult(credential: SignInCredential?, error: Throwable?) {
              if (error is ApiException && error.statusCode == CommonStatusCodes.CANCELED) {
                  // memorize this 
              }
         }
    },
```
### Notes
- If a user cancels several OneTap UI prompts in a row, the One Tap client will not prompt the user for the next 24 hours.
- In development mode, you can reset the cooldown by clearing Google Play services' app storage.
### Sequence diagram

![googleStandardOneTap](https://user-images.githubusercontent.com/49388417/220831446-8fc155e4-90b7-472e-b94a-b046449b11d6.png)

# Documentation
## [GoogleConfig](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/googleauth/src/main/java/com/sun/auth/google/standard/GoogleConfig.kt)
| **Method / field**                        | **Purpose**                                        |
|-------------------------------------------|----------------------------------------------------|
| webClientId : String                      | The web client id from Google Cloud console        |
| signInOptions: GoogleSignInOptions        | Config signIn scope                                |
| enableOneTapSignIn: Boolean               | Config OneTap Sign-in, default true                |
| enableFilterByAuthorizedAccounts: Boolean | Config filter by authorized accounts, default true |

## [GoogleStandardAuth](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/googleauth/src/main/java/com/sun/auth/google/standard/GoogleStandardAuth.kt)
| **Method**                          | **Purpose**                     |
|-------------------------------------|---------------------------------|
| fun signIn(): Unit                  | Start SignIn process            |
| fun isSignedIn(): Boolean           | Check current SignIn status     |
| fun signOut(): Unit                 | SignOut current account         |
| fun getUser(): GoogleSignInAccount? | Gets current account            |
| fun showOneTapSignIn(): Unit        | Manually show OneTap Sign-in UI |

