---
slug: managing-user-identity
feature: user-profiles
archetype: identity
sdk_min_version: 3.2.1
sdk_artifact: "@iterable/react-native-sdk"
title: Managing User Identity with Iterable's React Native SDK
source_url: https://iterable.zendesk.com/hc/articles/360045714152
source_repo: Iterable/iterable-docs
source_path: docs/developer-and-api-docs/iterables-react-native-sdk/managing-user-identity/index.md
source_ref: 7131391719931513009021a4427f73f393a4ac5f
source_sha: 3179e9a61beda1f8d7b172e34db7b8ccdf63d9a6
fetched_at: 2026-12-03T00:46:48.004Z
summary: As people use your mobile apps, you'll likely want to save data and
  events to their Iterable user profiles. Your marketing team can then use this
  data to send relevant, personalized messages.
---
# Managing User Identity

As people use your mobile apps, you'll likely want to save data and events to
their Iterable user profiles. Your marketing team can then use this data to send
relevant, personalized messages.

Before you can save data, you'll need to identify the user it belongs to. This
guide describes how to do so.

## Identifying users by user ID

To identify a user by the `userId` field, call the static `setUserId` method on
the `Iterable` class.

- **Method declaration:**

    ```typescript
    static setUserId(userId: string | undefined)
    static setUserId(userId: string | undefined, authToken?: string | undefined)
    ```

    |Parameter Name|Description|
    |:-------------|:--------------------------------------------------------------|
    |`userId`      |The user ID to associate with the current user.                |
    |`authToken`   |A valid, pre-fetched JWT the SDK can use to authenticate API requests for this user.|

- **Description:**

    These methods associate the current user with the specified `userId`. If
    your Iterable project doesn't yet have a user with that `userId`,
    `setUserId` creates one.

    They also add a placeholder `email` address to the user's Iterable profile,
    in the form: `userId` + hash + `@placeholder.email` (email-based projects
    only). To learn more, read [Handling Anonymous Users](https://support.iterable.com/hc/articles/208499956).

    :::tip NOTES
    - Specify an `email` or a `userId`, but not both.
    - Iterable's React Native SDK persists a `userId` or `email` across app
      sessions and restarts, until you manually change it.
    - Assuming `IterableConfig.autoPushRegistration` is `true` (its default
      value), setting a `userId` or `email` automatically registers the device for
      push notifications and sends the `deviceId` and `token` to Iterable.
    - Use the `authToken` parameter to pass in a pre-fetched JWT, as needed, to
      avoid race conditions.
    :::

 - **Example:**

    ```javascript
    Iterable.setUserId("testUser123");
    ```

    This example associates the app's current user with a `userId` of
    `testUser123`. The placeholder email it creates would look something like
    `testUser123+1033671565@placeholder.email`.

## Identifying users by email

To identify a user by their email address, call the static `setEmail` method
on the `Iterable` class:

- **Method declaration:**

    ```typescript
    static setEmail(email: string | undefined)
    static setEmail(email: string | undefined, authToken?: string | undefined)
    ```

    |Parameter Name|Description|
    |:-------------|:--------------------------------------------------------------|
    |`email`       |The email address to associate with the current user.          |
    |`authToken`   |A valid, pre-fetched JWT the SDK can use to authenticate API requests for this user.|

- **Description:**

    These methods associates the current user with the specified `email`.
    If your Iterable project doesn't yet have a user profile with that `email`,
    `setEmail` creates one.

    :::tip NOTES
    - Specify an `email` or a `userId`, but not both.
    - Iterable's React Native SDK persists a `userId` or `email` across app
      sessions and restarts, until you manually change it.
    - Assuming `IterableConfig.autoPushRegistration` is `true` (its default value),
      setting a `userId` or `email` automatically registers the device for push
      notifications and sends the `deviceId` and `token` to Iterable.
    - Use the `authToken` parameter to pass in a pre-fetched JWT, as needed, to
      avoid race conditions.
    :::

- **Example:**

    ```javascript
    Iterable.setEmail("user@example.com");
    ```

    This example associates the app's current user with an `email` of
    `user@example.com`.

## Getting the current `userId`

To get the `userId` your app associates with the current user, call the static
`getUserId` method on the `Iterable` class.

- **Method declaration:**

    ```typescript
    static getUserId(): Promise<string | undefined>
    ```

    Returns a [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise).
    Use [`then`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)
    to get the results.

- **Description:**

    Returns the `userId` your app associates with its current user.

- **Example:**

    ```javascript
    Iterable.getUserId().then(userId => {
        console.log("Current userId: " + userId);
    });
    ```

    This example fetches the current `userId` and outputs it to the console.

## Getting the current email

To get the `email` associated with the current user, call the static `getEmail`
method on the `Iterable` class.

- **Method declaration:**

    ```typescript
    static getEmail(): Promise<string | undefined>
    ```

    Returns a [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise).
    Use [`then`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise/then)
    to get the results.

- **Description**:

    Returns the `email` your app associates with its current user.

- **Example:**

    ```javascript
    Iterable.getEmail().then(email => {
        console.log("Current email: " + email);
    });
    ```

    This example fetches the current `email` and outputs it to the console.

## Modifying an email address

To modify a user's email address, or to give a real (non-placeholder) email
address to a user identified by `userId`, call the static `updateEmail` method on
the `Iterable` class.

- **Method declaration:**

    ```typescript
    static updateEmail(email: string, authToken?: string | undefined)
    ```

    |Parameter Name|Description|
    |:-------------|:--------------------------------------------------------------|
    |`email`       |The new email address to associate with the current user.      |
    |`authToken`   |A valid, pre-fetched JWT the SDK can use to authenticate API requests for this user.|

- **Description:**

    This method changes the value of the `email` field on the current user's Iterable
    profile.

- **Example:**

    ```javascript
    Iterable.updateEmail("newEmail@example.com")
    ```

    This example changes the current user's `email` to `newEmail@example.com`.

## Signing out

### Signing out with `Iterable.logout()`

Call `Iterable.logout()` to sign the current user out of the Iterable SDK. This
method removes the JavaScript event listeners that `Iterable.initialize` set up,
then clears identity by calling `Iterable.setEmail(null)` and
`Iterable.setUserId(null)` so native code runs full logout cleanup on both
platforms.

> [!WARNING]
> After `logout()`, the handlers in your `IterableConfig` (for example
> `authHandler`, `urlHandler`, `inAppHandler`, `unknownUserHandler`, and the
> embedded messaging callbacks) don't run. Call
> `Iterable.initialize(apiKey, config)` again before you identify the next user.

`logout()` clears both identifiers because, on iOS, `setEmail(null)` is a no-op
when the user is identified only by `userId`, and `setUserId(null)` is a no-op
when the user is identified only by `email`.

Calling `logout()` when no user is signed in is safe.

```typescript
Iterable.logout();
```

### Disabling push for every user on the device

**Available in SDK version 4.0.0 or later.**

On **iOS**, `Iterable.disableDeviceForAllUsers()` disables this device's push
token for every profile associated with the device, not only the active user.
On **Android**, the call only logs a warning. Use
`Iterable.disableDeviceForCurrentUser()` to disable push for the signed-in user.

### Signing out manually

You can still sign out by setting `email` or `userId` (whichever is currently
set) to `null`.

Assuming `IterableConfig.autoPushRegistration` is `true` (its default value),
setting that identifier to `null` prevents Iterable from sending further push
notifications to that user, for that app, on that device. On the user's Iterable
profile, in the `devices` array, `endpointEnabled` is `false` for that device.

> [!TIP]
> To disable push only for the current user without a full logout, call
> `Iterable.disableDeviceForCurrentUser()`.
