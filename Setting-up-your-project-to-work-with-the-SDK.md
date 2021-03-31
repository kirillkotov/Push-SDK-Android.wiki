## Table of contents

1. [Add Firebase cloud messaging to your project](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#add-firebase-cloud-messaging-to-your-project)
1. [Get credentials for your app](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#get-credentials-for-your-app)
1. [Add the SDK to your project](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#Add-the-SDK-to-your-project)
1. [Extend the PushKFirebaseService](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#Extend-the-PushKFirebaseService)
1. [Start using the SDK](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#start-using-the-sdk)
1. [More](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#for-more-usage-information---please-see)

## Add Firebase cloud messaging to your project

### You need to connect your app to your firebase project

* Create a project at https://console.firebase.google.com/ (or use an existing one)

![image](https://user-images.githubusercontent.com/34152018/98972757-7290de80-2545-11eb-88f7-ae3a7d6fbba4.png)

* Add required dependencies to your android studio project (either manually or use Firebase Assistant plugin for Android Studio)

![image](https://user-images.githubusercontent.com/34152018/98976148-96eeba00-2549-11eb-867e-62414db0d88f.png)

![image](https://user-images.githubusercontent.com/34152018/98973644-930d6880-2546-11eb-9a4d-cf2c1437d815.png)

![image](https://user-images.githubusercontent.com/34152018/98973858-d9fb5e00-2546-11eb-89c5-8bf3b8b22806.png)

Recommended dependency versions to use within your app (or use whatever would be compatible with what is used within the SDK):
- Project (top-level) `build.gradle`:
```
buildscript {
    dependencies {
        ...
        classpath 'com.google.gms:google-services:4.3.4'
    }
}
```
- Module (app-level) `build.gradle`:
```
plugins {
    ...
    id 'com.google.gms.google-services'
}

dependencies {
    ...
    implementation 'com.google.firebase:firebase-messaging:21.0.0'
}
```
- Make sure you add proper `google-services.json` file to the root of your app module

Read more at:
https://firebase.google.com/docs/android/learn-more

## Get credentials for your app

* Provide your firebase project's cloud messaging server key to the PushSDK representative, and obtain required credentials to work with the SDK

![image](https://user-images.githubusercontent.com/34152018/98975470-b9cc9e80-2548-11eb-8b94-8f0175fd5b29.png)

![image](https://user-images.githubusercontent.com/34152018/98975102-49258200-2548-11eb-9296-8dd1582d512d.png)

## Add the SDK to your project

Make sure you have declared maven repository in your project (top-level) `build.gradle`
```
allprojects {
    repositories {
        ...
        maven {
            url 'https://jitpack.io'
        }
    }
}
```
Add dependency to your module (app-level) `build.gradle`
```
dependencies {
    ...
    //or use a newer version if available
    implementation 'com.github.kirillkotov:Push-SDK-Android:v1.0.0.55-RELEASE'
}
```

>v1.0.0.50 and higher now supports http protocol (in case your remote api is using http)

To use http protocol instead of https, add `android:usesCleartextTraffic="true"` to your application tag inside android manifest
```
<application
        ...

        android:usesCleartextTraffic="true"
        >
```

## Extend the PushKFirebaseService

Create a class that extends `PushKFirebaseService`

Specify `title` and `text` which may be displayed by the system in the "summary notification". 

Read more about receiving push messages and displaying notifications using the PushSDK [here](https://github.com/kirillkotov/Push-SDK-Android/wiki/Receiving-push-messages-and-showing-notifications)
```kotlin
class MyPushKFirebaseService : PushKFirebaseService(
    summaryNotificationTitleAndText = Pair("title", "text")
) {

    override fun setNotificationStyle(
        notificationConstruct: NotificationCompat.Builder,
        data: Map<String, String>,
        notificationStyle: NotificationStyle
    ) {
        super.setNotificationStyle(notificationConstruct, data, notificationStyle)
    }

    /**
     * Called when data push is received from the Messaging Hub
     */
    override fun onReceiveDataPush(
        appIsInForeground: Boolean,
        isDoNotDisturbModeActive: Boolean,
        areNotificationsEnabled: Boolean,
        isNotificationChannelMuted: Boolean,
        remoteMessage: RemoteMessage
    ) {
        super.onReceiveDataPush(
            appIsInForeground,
            isDoNotDisturbModeActive,
            areNotificationsEnabled,
            isNotificationChannelMuted,
            remoteMessage
        )

        //can be used to configure, for example set "isDoNotDisturbModeActive" to false,
        // to send notifications in "Do not disturb mode" anyways
//        super.onReceiveDataPush(
//            appIsInForeground = appIsInForeground,
//            isDoNotDisturbModeActive = false,
//            areNotificationsEnabled = areNotificationsEnabled,
//            isNotificationChannelMuted = isNotificationChannelMuted,
//            remoteMessage = remoteMessage
//        )
    }

    /**
     * Callback - when notification is sent
     */
    override fun onNotificationSent(
        appIsInForeground: Boolean,
        isDoNotDisturbModeActive: Boolean,
        areNotificationsEnabled: Boolean,
        isNotificationChannelMuted: Boolean,
        remoteMessage: RemoteMessage
    ) {
        super.onNotificationSent(
            appIsInForeground,
            isDoNotDisturbModeActive,
            areNotificationsEnabled,
            isNotificationChannelMuted,
            remoteMessage
        )
    }

    /**
     * Callback - when notification will not be sent
     */
    override fun onNotificationWontBeSent(
        appIsInForeground: Boolean,
        isDoNotDisturbModeActive: Boolean,
        areNotificationsEnabled: Boolean,
        isNotificationChannelMuted: Boolean,
        remoteMessage: RemoteMessage
    ) {
        super.onNotificationWontBeSent(
            appIsInForeground,
            isDoNotDisturbModeActive,
            areNotificationsEnabled,
            isNotificationChannelMuted,
            remoteMessage
        )
    }

    /**
     * Prepares NotificationCompat.Builder object for showing
     */
    override fun prepareNotification(data: Map<String, String>): NotificationCompat.Builder? {
        return super.prepareNotification(data)
        //can customize NotificationCompat.Builder object here, e.g.:
//        val notificationConstruct = pushSdkNotificationManager.constructNotification(data, PushSdkNotificationManager.NotificationStyle.BIG_TEXT)
//        notificationConstruct?.apply {
//            setContentText("some new text")
//        }
//        return notificationConstruct
    }

}
```
Add the service to your `AndroidManifest.xml`
```xml
<application
...>

<service
    android:name=".MyPushKFirebaseService"
    android:enabled="true"
    android:exported="true"
    android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE"
    android:stopWithTask="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>

</application>
```

## Start using the SDK

Make sure you have extended the `PushKFirebaseService` and added it to the `AndroidManifest.xml`

### Init the SDK with the following basic parameters:
* `context` - the context you would like to use
* `baseApiUrl ` - base URL path to the API

```kotlin
val pushSDK = PushSDK(
    context = this,
    baseApiUrl = "https://yourapilink.com/version" //e.g. https://yourapilink.com/3.0
)
```

### Register your device/application:

* **Either register your device by using:**
```kotlin
val answer1 = pushSDK.registerNewDevice(
    "clientAPIKey",  //API key that you would be provided with
    "appFingerprint", //APP fingerprint that you would be provided with
    "88002000600", //Device's phone number
    "UserPassword" //password, associated with Device's phone number (legacy - it is unused, you can put any value)
)
Log.d("TAG", answer1.toString())
```
Which would produce a similar output if successful:
```
D/TAG: PushKFunAnswerRegister(code=200, result=Ok, description=Success, deviceId=1066, token=c71b4bc05ee24f8eac007cc63d8ff2c4, userId=82, userPhone=88002000600, createdAt=2020-10-29T08:12:33.194942+00)
```
Then update registration:
```kotlin
val answer2 = pushSDK.updateRegistration()
Log.d("TAG", answer2.toString())
```
Which would produce a similar output if successful:
```
D/TAG: PushKFunAnswerGeneral(code=200, result=OK, description=Success, body={"deviceId": 1066})
```
This will register the device within the system and automatically pick up your current firebase cloud messaging token

* **Or register your device by manually specifying your firebase cloud messaging token:**
```kotlin
val answer1 = pushSDK.registerNewDevice(
    "clientAPIKey",  //API key that you would be provided with
    "appFingerprint", //APP fingerprint that you would be provided with
    "userMsisdn", //Device's phone number
    "userPassword", //password, associated with Device's phone number (legacy - it is unused, you can put any value)
    "firebaseToken" //your firebase cloud messaging token  (Optional)
)
Log.d("TAG", answer1.toString())
```

This will register the device within the system and use the specified firebase cloud messaging token

`Note:`
In case you are trying out this code for the first time, you may want to unregister all devices before registering a new one, so that registration would pass every time. You may do so by adding the following code before registering a device:
```kotlin
val answer0 = pushSDK.unregisterAllDevices()
Log.d("TAG", answer0.toString())
```

## Your application should now be able to receive push messages from the api
`Note:` By default, notifications would only appear when your application is in background.

## For more usage information - please see:
* [Receiving push messages and showing notifications](https://github.com/kirillkotov/Push-SDK-Android/wiki/Receiving-push-messages-and-showing-notifications)