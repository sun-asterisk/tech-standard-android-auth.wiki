One method of protecting sensitive information or premium content within your app is to request biometric authentication, such as using face recognition or fingerprint recognition. This guide explains how to support biometric login flows in your app.

Note: This library is a small wrapper on the latest `androidx biometric` library to support you quickly setup secure biometric authentication for your app. If you want more controls then you should combine to read this [library's code](https://github.com/sun-asterisk/tech-standard-android-auth/tree/master/biometricauth) and follow the [official androidx biometric docs](https://developer.android.com/training/sign-in/biometric-auth#biometric-or-lock-screen) to implement your feature.

Before you get started, I recommend you to read these articles below to understand what is biometric authentication, how it work and what we need to do to implement the biometric authentication process.

- https://ondato.com/blog/benefits-of-biometric-authentication/
- https://medium.com/androiddevelopers/biometric-authentication-on-android-part-1-264523bce85d
- https://medium.com/androiddevelopers/biometric-authentication-on-android-part-2-bc4d0dae9863
- https://medium.com/androiddevelopers/using-biometricprompt-with-cryptoobject-how-and-why-aace500ccdb7
- https://developer.android.com/training/sign-in/biometric-auth#biometric-or-lock-screen

# Features
- Checking supported biometric devices
- Create BiometricPrompt
- Verify Biometric, encrypt and save authentication data for next login
- Verify Biometric and decrypt saved authentication data for login process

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
    implementation "com.github.sun-asterisk.tech-standard-android-auth:biometricauth:${latest_version}"
    implementation "com.github.sun-asterisk.tech-standard-android-auth:credentialsauth:${latest_version}" // Optional, you can use your own credentials authentication method.
}
```
# Usage
## Checking supported biometric devices
To check the device has supported biometric or not

```kt
context?.isBiometricAvailable() // support and enrolled
context?.isBiometricUnAvailable() // not support 
context?.isBiometricInsecure() // support but insecure
context?.isBiometricNotEnrolled() // support but not enrolled
```
## Create BiometricPrompt

This help when you prompt the clear biometric description to user when they want to enable biometric authentication or use biometric authentication for login

```kt
biometricHelper.createPromptInfo(
   context = requireContext(),
   title = "Biometric Authentication Sample",
   subtitle = "Enable biometric authentication",
   description = "Please complete biometric to enable biometric authentication",
   confirmationRequired = false,
   negativeTextButton = "Cancel",
   allowDeviceCredentials = true,
)
```
## Verify Biometric, encrypt and save authentication data for next login
To show biometric prompt to user when they want to enable biometric authentication for the next login.
```kt
biometricHelper.processBiometric(
   fragment = this,
   mode = BiometricMode.ENCRYPT, // encrypt mode
   promptInfo = getBiometricPrompt(),
) { result ->
    // handle result from biometric verification
}
```
When the result is success, you will need to get the `cipher` from result to encrypt your data (which is used to verify for the next login, it can be a token, credentials, or an secret key which to confirm with server... this is decided by your application business), then save the encrypted result
```kt
if (result is BiometricResult.Success) {
   val cipher = result.getCipher() // get the cipher
   val data = biometricHelper.encryptData(YOUR_AUTHENTICATION_DATA, cipher) // encrypt data
   biometricHelper.saveEncryptedData(data) // save encrypted data
}
or more simple
if (result is BiometricResult.Success) {
   val cipher = result.getCipher() // get the cipher
   val data = biometricHelper.encryptAndPersistAuthenticationData(YOUR_AUTHENTICATION_DATA, cipher) {
      // TODO: Unrecoverable error case.
   }
}

```
When the result is failed, you will to check and try to resolve each case of error.
```kt
// This is an example, you can handle error by your requirement
// biometric is locked out when attempts failed many times
if (result is BiometricResult.Error) {
   when {
       result.isBiometricLockout() => // TODO: notify to user
       result.isKeyInvalidatedError() => // TODO: a new biometric is added or all biometrics are removed => should login to re-enable biometric
       else => // TODO: other error cases
   
}
```
## Verify Biometric and decrypt saved authentication data for login process
In the next login, user can present their biometric data to do login process. You need to asks user to do that
```kt
val biometricPrompt = biometricHelper.createPromptInfo(...) // see create BiometricPrompt
biometricHelper.processBiometric(
    fragment = this,
    mode = BiometricMode.DECRYPT, // decrypt mode
    promptInfo = biometricPrompt,
) { result ->
    // handle result from biometric verification
}
```
When the result is success, you will need to get the `cipher` from result to decrypt your last saved encrypted data. Use this data to verify and confirm that this user can be logged in now (maybe verify with your server, depends on your business).
```kt
if (result is BiometricResult.Success) {
   val clazz = YOUR_AUTHEN_CLASS::class.java
   val cipher = result.getCipher() // get the cipher
   val savedData = biometricHelper.getEncryptedData() // get the encrypted data
   val authenData = biometricHelper.decryptData(savedData.ciphertext, cipher, clazz) // decrypted data
   // verify authenData to confirm that user can be logged in
}
```
Like encrypt mode when the result is failed, you will to check and try to resolve each case of error.

