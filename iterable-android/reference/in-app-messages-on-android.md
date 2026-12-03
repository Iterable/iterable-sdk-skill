---
slug: in-app-messages-on-android
feature: in-app-messages
archetype: feature
sdk_min_version: 3.7.0
sdk_artifact: iterableapi
title: In-App Messages on Android
source_url: https://support.iterable.com/hc/articles/360035537231
source_repo: Iterable/iterable-docs
source_path: docs/developer-and-api-docs/in-app-messages/in-app-messages-on-android/index.md
source_ref: 7131391719931513009021a4427f73f393a4ac5f
source_sha: 3acd59c12208315adb88032286f5b40967d94de6
fetched_at: 2026-12-03T00:46:29.796Z
summary: By default, when an in-app message arrives from the server, the SDK
  automatically shows it if the app is in the foreground. If an in-app message
  is already showing when the new message arrives, the new message will be shown
  30 seconds after the currently displayed in-app message closes ([see how to
  change this default value
  below](#changing-the-display-interval-between-in-app-messages)). Once an…
---
# In-App Messages on Android

## Default behavior

By default, when an in-app message arrives from the server, the SDK automatically
shows it if the app is in the foreground. If an in-app message is already showing
when the new message arrives, the new message will be shown 30 seconds after the
currently displayed in-app message closes ([see how to change this default value below](#changing-the-display-interval-between-in-app-messages)).  
Once an in-app message is shown, it will be "consumed" from the server queue and
removed from the local queue as well. There is no need to write any code to get this
default behavior.

## Overriding whether to show or skip a particular in-app message

An incoming in-app message triggers a call to the `onNewInApp` method of
`IterableConfig.inAppHandler` (an `IterableInAppHandler` object). To override the
default behavior, set `inAppHandler` in `IterableConfig` to a custom class that
overrides the `onNewInApp` method. `onNewInApp` should return `InAppResponse.SHOW`
to show the incoming in-app message or `InAppResponse.SKIP` to skip showing it.

> [!TIP]
> To determine the priority of an `IterableInAppMessage` object, call its
> `getPriorityLevel` method. You can use this priority to help determine whether or
> not to display it.

```java
class MyInAppHandler implements IterableInAppHandler {
    @Override
    public InAppResponse onNewInApp(IterableInAppMessage message) {
        if (/* add conditions here */) {
            return InAppResponse.SHOW;
        } else {
            return InAppResponse.SKIP;
        }
    }
}

// ...

IterableConfig config = new IterableConfig.Builder()
  .setPushIntegrationName("myPushIntegration")
  .setInAppHandler(new MyInAppHandler())
  .build();
IterableApi.initialize(context, "<your-api-key>", config);
```

### Deferring an in-app message (SDK v3.10.0 and above)

Starting with SDK version 3.10.0, `onNewInApp` can also return
`InAppResponse.DEFER`. Unlike `SKIP`, which permanently drops the message,
`DEFER` keeps the message pending so the SDK reconsiders it on a later display
pass (for example, on the next foreground, sync, or newly arrived message). This
is useful for temporary, per-message suppression—for example, while a splash
screen is showing.

```java
class MyInAppHandler implements IterableInAppHandler {
    @Override
    public InAppResponse onNewInApp(IterableInAppMessage message) {
        if (appIsShowingSplashScreen()) {
            return InAppResponse.DEFER;
        }
        return InAppResponse.SHOW;
    }
}
```

Once your app is ready to display in-app messages, call
`resumeInAppDisplay()` (see [Pausing the display of in-app messages](#pausing-the-display-of-in-app-messages-sdk-v3-2-6-and-above))
to re-check pending messages immediately, instead of waiting for the next
foreground or sync trigger.

> [!NOTE]
> In Kotlin, add a `DEFER` branch to any exhaustive `when` expression over
> `InAppResponse`.

## Getting the local queue of in-app messages

The SDK keeps the local in-app message queue in sync by checking the server queue
every time the app goes into foreground, and via silent push messages that arrive
from Iterable servers to notify the app whenever a new in-app message is added to
the queue.

To access the in-app message queue, call
`IterableApi.getInstance().getInAppManager().getMessages()`. To show a message, call
`IterableApi.getInstance().getInAppManager().showMessage(message)`.

```java
// Get the in-app messages list
IterableInAppManager inAppManager = IterableApi.getInstance().getInAppManager();
List<IterableInAppMessage> messages = inAppManager.getMessages();

// Show an in-app message 
inAppManager.showMessage(message);

// Show an in-app message without consuming (not removing it from the queue)
inAppManager.showMessage(message, false)

```

### Showing an in-app message from a background thread (SDK v3.11.2 and above)

Starting with SDK version 3.11.2, you can call `showMessage` from any thread.
The SDK always displays the message on the main thread:

- When you call `showMessage` from the main thread, the SDK displays the
  message, marks it as read, and, by default, consumes it before the call
  returns.
- When you call `showMessage` from a background thread, the SDK queues the
  display on the main thread and returns right away. The SDK marks the message
  as read and, by default, consumes it after the call returns, so don't check
  the message's read state immediately after the call.

In SDK versions 3.9.0 through 3.11.1, call `showMessage` from the main thread.
In those versions, calling it from a background thread crashes the app with an
`IllegalStateException` when the current activity isn't a `FragmentActivity`,
such as a Jetpack Compose `ComponentActivity`.

## Handling in-app message buttons and links

The SDK handles in-app message buttons and links as follows:

- If the URL of the button or link uses the `action://` URL scheme, the SDK passes
  the action to `IterableConfig.customActionHandler.handleIterableCustomAction()`. If
  `customActionHandler` (an `IterableCustomActionHandler` object) has not been set,
  the action will not be handled.

  For the time being, the SDK will treat `itbl://` URLs the same way as `action://`
  URLs. However, this behavior will eventually be deprecated (timeline TBD), so it's
  best to migrate to the `action://` URL scheme as it's possible to do so.

- The `iterable://` URL scheme is reserved for action names predefined by
  the SDK. If the URL of the button or link uses an `iterable://` URL known
  to the SDK, it will be handled automatically and will not be passed to the
  custom action handler. For example, buttons or links with URL `iterable://dismiss` 
  dismiss an in-app message and create in-app click and in-app close events.

- The SDK passes all other URLs to `IterableConfig.urlHandler.handleIterableURL()`. 
  If `urlHandler` (an `IterableUrlHandler` object) has not been set, or if it
  returns `false` for the provided URL, the URL will be opened by the system
  (using a web browser or other application, as applicable).

## Configuring how in-app messages interact with system bars (SDK v3.8.0 and above)

By default, Iterable's Android SDK draws in-app messages edge-to-edge, with
content extending behind the status bar and navigation bar. This was the only
behavior in SDK versions 3.6.1 through 3.7.0.

Starting with SDK version 3.8.0, you can configure how in-app messages interact
with system bars by setting `IterableInAppDisplayMode` on `IterableConfig`.
This setting applies globally to all in-app messages displayed by the SDK.

The available modes are:

- `FORCE_EDGE_TO_EDGE` (default) — Forces in-app messages to display
  edge-to-edge, drawing content behind the status bar and navigation bar.
  This preserves the behavior of previous SDK versions.
- `FOLLOW_APP_LAYOUT` — Matches the host app's current layout configuration.
  If your app is edge-to-edge, in-app messages display edge-to-edge; if your
  app respects system bar bounds, so do in-app messages.
- `FORCE_FULLSCREEN` — Hides the status bar entirely while in-app messages
  are displayed. Uses the legacy `FLAG_FULLSCREEN` on API levels below 30 and
  `WindowInsetsController` on API 30 and above.
- `FORCE_RESPECT_BOUNDS` — Ensures in-app content never draws behind the
  status bar or navigation bar, keeping UI elements like the close button
  always accessible.

To configure the display mode, call `setInAppDisplayMode()` on
`IterableConfig.Builder`:

```java
IterableConfig config = new IterableConfig.Builder()
    .setInAppDisplayMode(IterableInAppDisplayMode.FOLLOW_APP_LAYOUT)
    .build();
IterableApi.initialize(context, "<your-api-key>", config);
```

> [!TIP]
> If the close button (or other interactive elements) in your fullscreen in-app
> messages is being obscured by the status bar, switch to `FOLLOW_APP_LAYOUT`
> or `FORCE_RESPECT_BOUNDS`.

## Displaying in-app messages in Jetpack Compose apps (SDK v3.9.0 and above)

In SDK versions before 3.9.0, displaying an in-app message required a
`FragmentActivity`, because the SDK rendered in-app messages using a `Fragment`.
This meant that apps built fully with [Jetpack Compose](https://developer.android.com/compose)
(and without the Android fragment framework) couldn't display in-app messages.

Starting with SDK version 3.9.0, the SDK can also render in-app messages using a
`Dialog`-based renderer (`IterableInAppDialogNotification`) that doesn't require
a `FragmentActivity`. When the current activity is a `FragmentActivity`, the SDK
continues to use the existing `Fragment`-based rendering; when it isn't (for
example, a Compose-based `ComponentActivity`), the SDK falls back to the
`Dialog`-based renderer. As a result, in-app messages now display correctly in
apps built fully with Jetpack Compose.

No code changes are required to take advantage of this—just upgrade to SDK
version 3.9.0 or later. (The host must still be an `Activity`.)

If your app calls `showMessage` from a background thread, upgrade to SDK
version 3.11.2 or later, or call `showMessage` from the main thread. For
details, read
[Showing an in-app message from a background thread](#showing-an-in-app-message-from-a-background-thread-sdk-v3-11-2-and-above).

### Controlling the HTML color scheme

By default, HTML in-app messages follow the host activity's Android UI mode.
This determines whether CSS such as
`@media (prefers-color-scheme: dark)` uses its light or dark styles.

If your app keeps its theme choice only in Compose state, Android's UI mode may
not match the theme shown by your composables. In that case, provide the current
scheme when you configure the SDK:

_Kotlin_

```kotlin
val inAppColorScheme = AtomicReference(IterableInAppColorScheme.LIGHT)

val config = IterableConfig.Builder()
    .setInAppColorSchemeProvider(inAppColorScheme::get)
    .build()

IterableApi.initialize(applicationContext, apiKey, config)
```

Update the value when your app's Compose theme changes:

```kotlin
inAppColorScheme.set(
    if (useDarkTheme) {
        IterableInAppColorScheme.DARK
    } else {
        IterableInAppColorScheme.LIGHT
    }
)
```

The SDK queries the provider whenever it creates an in-app message, so the next
message uses the updated scheme. If the app always uses one scheme, configure a
fixed value instead:

```kotlin
val config = IterableConfig.Builder()
    .setInAppColorScheme(IterableInAppColorScheme.DARK)
    .build()
```

Use `IterableInAppColorScheme.AUTOMATIC` (the default) to follow the host
activity's Android UI mode.

> [!WARNING]
> This Compose compatibility applies to **in-app message rendering** only. Iterable's
> mobile inbox UI is still fragment-based and requires a `FragmentActivity` host. For
> more information, see [Setting up Mobile Inbox on Android](https://support.iterable.com/hc/articles/360038744152#displaying-the-mobile-inbox).

## Changing the display interval between in-app messages

To customize the time delay between successive in-app messages, set
`inAppDisplayInterval` on `IterableConfig` to an appropriate value in
seconds. The default value is 30 seconds.

## Pausing the display of in-app messages (SDK v3.2.6 and above)

In certain areas of your app, you may want to prevent interruptions. To pause the
display of in-app messages, call the following method:

_Kotlin_

```kotlin
IterableApi.getInstance().inAppManager.setAutoDisplayPaused(true)
```

_Java_

```java
IterableApi.getInstance().getInAppManager().setAutoDisplayPaused(true);
```

With this done, the app will not automatically display new in-app messages.
However, it will keep the local queue of in-app messages in sync.

> [!TIP]
> While in-app message display has been paused, you can still call the `showMessage` 
> method on `IterableInAppManager` to manually display messages.

To resume the display of in-app messages from your app's queue, call 
`setAutoDisplayPaused(false)`. 

### Re-evaluating pending in-app messages on demand (SDK v3.10.0 and above)

Starting with SDK version 3.10.0, you can call `resumeInAppDisplay()` to prompt
the SDK to re-evaluate pending in-app messages once your app is ready to display
them—for example, after a splash screen is dismissed, or after you deferred a
message by returning `InAppResponse.DEFER` from `onNewInApp` (see
[Deferring an in-app message](#deferring-an-in-app-message-sdk-v3-10-0-and-above)).
Without this call, the SDK re-checks pending messages only on its own triggers
(foreground, sync, or a newly arrived message).

_Kotlin_

```kotlin
IterableApi.getInstance().inAppManager.resumeInAppDisplay()
```

_Java_

```java
IterableApi.getInstance().getInAppManager().resumeInAppDisplay();
```

`resumeInAppDisplay()` is independent of `setAutoDisplayPaused(boolean)`: if
automatic display is paused, this call won't show anything (and logs a warning)
until you also call `setAutoDisplayPaused(false)`.
