# Features

- [SignIn with provided credentials](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication#signin-with-provided-credentials)
- [Refresh token manually or automatically](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication#refresh-token)
- [Local check you are logged in or not](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication#local-check-you-are-logged-in-or-not)
- [Gets the current authentication token](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication#gets-the-current-authentication-token)
- [Logout current user from local](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication#logout-current-user-from-local)

# Installation

## Prerequisites
- Android 23+

## Steps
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
    implementation "com.github.sun-asterisk.tech-standard-android-auth:credentialauth:${latest_version}"
}
```

# Usage

## SignIn with provided credentials

There are 3 steps for signIn with username & password using `CredentialsAuth` module.

### Create your token model extends from [AuthToken](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/credentialauth/src/main/java/com/sun/auth/credentials/repositories/model/AuthToken.kt)

```kt
data class Token(
    @Expose @SerializedName("id") val id: String? = null,
    @Expose @SerializedName("user_id") val userId: String? = null,
    @Expose @SerializedName("token") val accessToken: String? = null,
    @Expose @SerializedName("refresh_token") val refreshToken: String? = null,
    @Expose @SerializedName("expired_at") val expiresIn: String? = null
) : AuthToken {
    override val crAccessToken: String
        get() = accessToken.orEmpty() // required
    override var crRefreshToken: String? = null
        get() = refreshToken ?: field // required
}
```

### Create configuration for [CredentialsAuth](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/credentialauth/src/main/java/com/sun/auth/credentials/CredentialsAuth.kt) via [Builder](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/credentialauth/src/main/java/com/sun/auth/credentials/CredentialsAuth.kt).

```kt
CredentialsAuth.Builder()
    .context(applicationContext)
    .signInUrl(url = "https://your.url/api/v1/users/sign_in")
    .basicAuthentication(username = "username", password = "password") // if needed
    .authTokenClazz(Token::class.java) // required
    .build()
```

You can add more configurations,
see [`CredentialsAuth.Builder`](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/credentialauth/src/main/java/com/sun/auth/credentials/CredentialsAuth.kt)

### Call your signIn API to get result.

```kt
fun signIn(username: String, password: String) {
    viewModelScope.launch(Dispatchers.IO) {
        CredentialsAuth.getInstance().signIn(
            requestBody = SignInRequest(username, password), // change to your signin request body
            callback = object : AuthCallback<Token> {
                override fun success(data: Token?) {
                    _authenResult.postValue(AuthenResult(success = data))
                }

                override fun failure(exception: AuthException?) {
                    _authenResult.postValue(AuthenResult(error = exception))
                }
            }
        )
    }
}
```

### Sequence diagram

![signin](https://user-images.githubusercontent.com/49388417/220601118-7b1b9033-d8df-484d-8dcf-9e1edf4b41f3.png)

## Refresh token

### Refresh token manually

Refresh token manually with 2 steps:

#### Create refresh token Request using OkHttp

```kt
import okhttp3.Request
// PATCH request body sample
val requestBody = MultipartBody.Builder().addPart(
    MultipartBody.Part.createFormData(
        "refresh_token",
        getToken()?.crRefreshToken.orEmpty() // to retrieve the last saved refresh token
    )
).build()

// PUT, POST request body sample
val json = JsonObject().apply { // using gson
    addProperty("refresh_token", getToken()?.crRefreshToken.orEmpty())
}
val requestBody = json.toString().toRequestBody(CredentialsAuth.JSON_MEDIA_TYPE)

val refreshTokenRequest = Request.Builder()
      .url("https://your.url/api/v1/auth_tokens")
      .put(requestBody)
    //.post(requestBody) 
    //.patch(requestBody)
      .build()
```

#### Call refresh token manually

```kt
fun refreshToken() {
    viewModelScope.launch(Dispatchers.IO) {
        CredentialsAuth.getInstance().refreshToken(
            request = refreshTokenRequest,
            callback = object : AuthCallback<Token> {
                override fun success(data: Token?) {
                    _refreshTokenResult.postValue(AuthenResult(success = data))
                }

                override fun failure(exception: AuthException?) {
                    _refreshTokenResult.postValue(AuthenResult(error = exception))
                }
            }
        )
    }
}
```

### Refresh token automatically using `OkHttp`

There are 2 steps to achieve this

#### Build refresh token request when token is updated via `Credentials.Builder`, see [create configurations](https://github.com/sun-asterisk/tech-standard-android-auth/wiki/Credential-authentication#create-configuration-for-credentialsauth-via-builder)

```kt
CredentialsAuth.Builder()
    ...
    .authTokenChanged(object : AuthTokenChanged<Token> {
        override fun onTokenUpdate(token: Token?): Request {
            return buildRefreshTokenRequest(token)
        }
    })
    .build()

fun buildRefreshTokenRequest(token: Token?): Request? {
    // See "create refresh token Request using OkHttp" above
}
```

#### Add TokenAuthenticator to your OkHttp client setting

```kt
client = OkHttpClient().newBuilder()
    .authenticator(TokenAuthenticator<Token>())
    .addInterceptor(...)
    ...
    .build()
```

#### Sequence diagram

![refreshToken](https://user-images.githubusercontent.com/49388417/220600537-88000b5d-05b6-4d52-ba2c-368316443888.png)

## Local check you are logged in or not.

Just simply call this method

```kt
fun isSignedIn(): Boolean {
   return CredentialsAuth.getInstance().isSignedIn<Token>()
}
```

## Gets the current authentication token

Just simply call this method

```kt
fun getToken(): Token? {
    return CredentialsAuth.getInstance().getToken()
}
```

## Logout current user from local.

Just simply call this method

```kt
CredentialsAuth.getInstance().logout {
  // Do your job when logout. Ex: clear other local data.
}
```

# Documentation
## [CredentialsAuth](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/credentialauth/src/main/java/com/sun/auth/credentials/CredentialsAuth.kt)

| **Method**                                                                | **Purpose**                              |
|---------------------------------------------------------------------------|------------------------------------------|
| fun getInstance(): CredentialsAuth                                        | Gets a singleton CredentialAuth instance |
| suspend fun signIn(requestBody: Any?, callback: AuthCallback): Unit       | SignIn with given credentials            |
| fun <T : AuthToken> isSignedIn(): Boolean                                 | Local check user is signed in            |
| fun signOut(doOnSignedOut: () -> Unit): Unit                              | Local remove token                       |
| fun <T : AuthToken> getToken(): T?                                        | Gets saved token                         |
| suspend fun refreshToken(request: Request, callback: AuthCallback?): Unit | Manually refresh token                   |

## [CredentialsAuth.Builder](https://github.com/sun-asterisk/tech-standard-android-auth/blob/master/credentialauth/src/main/java/com/sun/auth/credentials/CredentialsAuth.kt)

| **Method**                                                                                   | **Purpose**                          |
|----------------------------------------------------------------------------------------------|--------------------------------------|
| fun context(context: Context): CredentialsAuth.Builder                                       | Sets context                         |
| fun signInUrl(url: String): CredentialsAuth.Builder                                          | Sets full signIn URL                 |
| fun authTokenClazz(clazz: Class): CredentialsAuth.Builder                                    | Sets token model class               |
| fun connectTimeout(timeout: Long): CredentialsAuth.Builder                                   | Sets authentication connect timeout  |
| fun readTimeout(timeout: Long): CredentialsAuth.Builder                                      | Sets authentication read timeout     |
| fun writeTimeout(timeout: Long): CredentialsAuth.Builder                                     | Sets authentication write timeout    |
| fun headers(headers: Headers): CredentialsAuth.Builder                                       | Sets authentication headers          |
| fun <T : AuthToken> authTokenChanged(listener: AuthTokenChanged<T>): CredentialsAuth.Builder | Sets Token changed callback          |
| fun basicAuthentication(username: String?, password: String?): CredentialsAuth.Builder       | Sets api basic authentication        |
| fun build(): CredentialsAuth                                                                 | Build an instance of CredentialsAuth |
