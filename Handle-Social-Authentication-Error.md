In social authentication, all libraries follow these predefined exceptions below:

## [SocialAuthException](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/core/src/main/java/com/sun/auth/core/SocialAuthException.kt)

| **Method/field**                           | **Purpose**                                                 |
|--------------------------------------------|-------------------------------------------------------------|
| originalThrowable: Throwable               | The original error which is threw from Social Login process |

This wrapper class for all error which is threw from Social Login process. Maybe it from `Provider` service (Ex: Google, Facebook) or from `Firebase` service.
## [UnexpectedAuthException](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/core/src/main/java/com/sun/auth/core/SocialAuthException.kt)

This exception is occurred when the `Provider` can not generate authentication token from the given credentials.

## [CancellationAuthException](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/core/src/main/java/com/sun/auth/core/SocialAuthException.kt)

This exception is occurred when user cancel social signIn process.
## [InvalidCredentialsException](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/core/src/main/java/com/sun/auth/core/SocialAuthException.kt)

This exception is occurred when device's time or the given credentials is incorrect.

## Handle Social Authentication error
Basically, it depends on you decision, however, we provides you a simple example to handle them

```kt
// Just example, you should handle more detail.
fun Context.handleSocialAuthError(error: Throwable) {
    val message = when (error) {
        is CancellationAuthException -> "User cancel signIn process!"
        is InvalidCredentialsException -> "Device's time or provided credentials is incorrect!"
        is UnexpectedAuthException -> "Provider can not verify this user, try later!"
        is SocialAuthException -> {
            error.originalThrowable?.message.orEmpty()
        }
        else -> "An unknown error occurs, try later!"
    }
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
}
```

