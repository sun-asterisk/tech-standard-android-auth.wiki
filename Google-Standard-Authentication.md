# Features

- [SignIn Google](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#signin-google)
- [Check signed in status](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#check-signed-in-status)
- [Gets signed in account](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#gets-signed-in-account)
- [SignOut current account](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#signout-current-account)
- [Check and show OneTap UI](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Google-Standard-Authentication#check-and-show-onetap-ui)

# Installation

## Prerequisites
- Android 23+
- Before you start, [configure Google API Console and setup your project](https://developers.google.com/identity/sign-in/android/start-integrating).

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
        signInCallback = object : SignInCallback<GoogleSignInAccount> {
            override fun onResult(data: GoogleSignInAccount?, error: Throwable?) {
                _signInState.value = SocialAuthResult(data = data, error = error)
            }
        }
    )
}
```
**Important Note:**
- Because this client is designed follow `LifecycleObserver`, so call initialize method before `Activity or Fragment` falls in `STARTED` state.
### Call signIn method
```kt
fun onClick(view: View) {
   GoogleStandardAuth.signIn()
}
```
### Sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant Application
    participant GoogleStandardAuth
    note over GoogleStandardAuth: GoogleAuth Module
    participant Google
    Application->>GoogleStandardAuth: Check Signed status
    GoogleStandardAuth->>Google: check SignIn status
    Google-->>GoogleStandardAuth: response status
    GoogleStandardAuth-->>Application: response status
    alt is Signed In
        rect rgb(0, 0, 255, .1)
            break when is SignedIn
                GoogleStandardAuth-->>Application: 
            end
        end
    else is Not Signed In
        GoogleStandardAuth-->>Application: 
    end
    Application->>GoogleStandardAuth: send signIn() request
    GoogleStandardAuth-->>Application: launch signIn UI
    Application->>Application: Input Account
    Application->>Google: request SignIn
    Google->>Google: Handle Request
    alt signIn process fails
        rect rgb(0, 0, 255, .1)
            break
                Google-->>GoogleStandardAuth: return error
                GoogleStandardAuth-->>Application: Callback error
            end
        end
    else signIn Success
        Google-->>GoogleStandardAuth: return GoogleSignInAccount
        GoogleStandardAuth-->>Application: Callback GoogleSignInAccount
    end
```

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
    GoogleStandardAuth.signOut(
        revokeAccess = true,
        signOutCallback = object : SignOutCallback {
            override fun onResult(error: Throwable?) {
                _signOutState.value = error
            }
        },
    )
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
    GoogleStandardAuth.showOneTapSignIn(object : OneTapSignInCallback {
         override fun onResult(credential: SignInCredential?, error: Throwable?) {
             _signInState.value = SocialAuthResult(data = credential, error = error)
             // TODO: Handle your credentials if needed
             // https://developers.google.com/identity/one-tap/android/get-saved-credentials#4_handle_the_users_response
             // NOTE: about Stop displaying OneTap UI if user cancel multiple times
             // https://developers.google.com/identity/one-tap/android/get-saved-credentials#disable-one-tap
             if (error is CancellationAuthException) {
                  // memorize this 
             }
         }
    })
}
```
### Notes
- If a user cancels several OneTap UI prompts in a row, the One Tap client will not prompt the user for the next 24 hours.
- In development mode, you can reset the cooldown by clearing Google Play services' app storage.
### Sequence diagram
```mermaid
sequenceDiagram
    autonumber
    participant Application
    participant GoogleStandardAuth
    note over GoogleStandardAuth: GoogleAuth Module
    participant Google
    Application->>Application: onCreate
    Application-->>GoogleStandardAuth: lifecycle callback
    GoogleStandardAuth->>Google: check SignIn status
    Google->>GoogleStandardAuth: response status
    alt is Signed In
        rect rgb(0, 0, 255, .1)
            break when is SignedIn
                GoogleStandardAuth-->>Application: 
            end
        end
    else is Not Signed In
        GoogleStandardAuth-->>Application: 
    end
    Application->>GoogleStandardAuth: request launch OneTap UI
    GoogleStandardAuth-->>Application: launch OneTap UI
    Application->>Application: Choose Account
    Application->>Google: request SignIn
    Google->>Google: Handle Request
    alt signIn process fails
        rect rgb(0, 0, 255, .1)
            break
                Google-->>GoogleStandardAuth: return error
                GoogleStandardAuth-->>Application: Callback error
            end
        end
    else signIn Success
        Google-->>GoogleStandardAuth: return SignIn Credentials
        GoogleStandardAuth-->>Application: Callback SignIn Credentials
    end
```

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

