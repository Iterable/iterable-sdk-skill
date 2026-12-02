---
slug: sdk-testing-and-troubleshooting
feature: integration
archetype: feature
sdk_min_version: 6.7.5
sdk_artifact: IterableSDK
title: Testing and Troubleshooting Iterable's iOS and Android SDKs
source_url: https://support.iterable.com/hc/articles/360035392251
source_repo: Iterable/iterable-docs
source_path: docs/developer-and-api-docs/iterables-ios-and-android-sdks/testing-and-troubleshooting/index.md
source_ref: 84c7a6ae32bb7b8a7a6d2b9cf3e7da7ae1267300
source_sha: 2b9b87fb2e18d6679db706a71bd86f078a5e7a69
fetched_at: 2026-12-02T17:03:28.573Z
summary: Here are some common issues with troubleshooting your SDK
  initialization. Iterable SDK skills can check and help you troubleshoot an
  existing integration. Read [Overview of Iterable's SDK
  Skills](https://support.iterable.com/hc/articles/55389033538452).
---
# Testing and Troubleshooting Iterable's iOS and Android SDKs

Here are some common issues with troubleshooting your SDK initialization.

Iterable SDK skills can check and help you troubleshoot an existing
integration. Read
[Overview of Iterable's SDK Skills](https://support.iterable.com/hc/articles/55389033538452).

## iOS SDK initialization testing

- Verify that you can add the import library without an error:

  ```groovy
  import IterableSDK	
  ```

- Double check your API credentials.

## iOS SDK troubleshooting

### CocoaPods troubleshooting

- Update your pods.
- Check the syntax of your `Podfile`.
- Ensure you're opening the Xcode `.xcworkspace`, not the `.xcodeproject` file.

If you see this error: 

```
[!] CocoaPods could not find compatible versions for pod "Iterable-iOS-AppExtensions":
  In Podfile:
    Iterable-iOS-AppExtensions

There are only pre-release versions available satisfying the following requirements:
	'Iterable-iOS-AppExtensions', '>= 0'

You should explicitly specify the version in order to install a pre-release version
```

1. Make sure that you're using the verified latest release of [CocoaPods](https://github.com/CocoaPods/CocoaPods/releases).

   To update CocoaPods run following command in the terminal:

   ```groovy
   sudo gem install cocoapods
   ```

2. Make sure that you add the `Iterable-iOS-AppExtensions` pod, without a specific
   version (or `=>0`). 

### Carthage troubleshooting

If you encounter errors when building the SDK with Carthage:

- Update to the latest released version of the SDK (6.6.5 or later).
- Update Carthage.

For example, update your SDK to version 6.6.5 or later if you see errors like
these (which occur when internal types are referenced in the module interface
files that are generated during Carthage builds where 
`BUILD_LIBRARY_FOR_DISTRIBUTION=YES`).

```
error: no type named 'SendRequestValue' in module 'IterableSDK'
error: no type named 'SendRequestError' in module 'IterableSDK'
```

### Manual import troubleshooting

- Ensure that you manually linked the libraries.
- Check that the libraries are listed in your `Linked Frameworks and Library`
section under the `General` tab.

## Android SDK initialization testing

To make sure the SDK is successfully integrated, perform a `gradle` sync. 

## Android SDK initialization troubleshooting

If you're having trouble installing or initializing the SDK, read the following sections.

### Gradle sync failed

Gradle sync failed with
```groovy
ERROR: Failed to resolve: com.iterable:iterableapi:3.1.3
```
Ensure you have `jcenter()` in project level gradle file:

```groovy
allprojects {
    repositories {
        google()
        jcenter()
    }
}
```

### Multiple push providers

To learn how to work with multiple push providers, read 
[Setting up Android Push Notifications](https://support.iterable.com/hc/articles/115000331943).

### The build can't find `IterableApi` or `google-services.json`

Add the Iterable and Firebase dependencies, and the
`com.google.gms.google-services` plugin, to the module that applies
`com.android.application`, and put `google-services.json` in that module's
directory. In a multi-module project, this module isn't always named `app`
(check `settings.gradle`).

### `initializeInBackground` ignores your configuration, or doesn't compile

Make sure you're calling the four-argument overload. The third argument of the
three-argument overload is a callback. For more information, read
[Step 5.1: Background Initialization](https://support.iterable.com/hc/articles/360035019712#step-5-1-background-initialization).

### A configuration change has no effect

The SDK reads `IterableConfig` only once, at initialization. Changes you make
to the builder after initialization have no effect. Set every option before you
initialize the SDK.

### API calls fail with authentication errors after the first session

If the API key is JWT-enabled, check that you identify the user from your
sign-in or session-restore flow, inside `IterableApi.onSDKInitialized { }`,
and not from the `initializeInBackground` callback. Also check that your
`onAuthTokenRequested` implementation reads the current user when it's called,
rather than a value it captured when the app started. The SDK calls it when it
refreshes or retries a token, so a captured value can be empty or belong to a
previous user. For more information, read
[JWT-Enabled API Keys](https://support.iterable.com/hc/articles/360050801231).

### The same person appears as two users in Iterable

Identify each user consistently with either `setEmail` or `setUserId`. For more
information, read
[Identifying the User](https://support.iterable.com/hc/articles/360035402531).

### A link opens the app but doesn't navigate

For more information, read
[Android App Links](https://support.iterable.com/hc/articles/360035127392) and
[Step 5.3: Set allowed URL protocols](https://support.iterable.com/hc/articles/360035019712#step-5-3-set-allowed-url-protocols).

## Next steps

After installing the SDK, read [Identifying the User](https://support.iterable.com/hc/articles/360035402531).
