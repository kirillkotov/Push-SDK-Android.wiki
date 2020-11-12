# Table of contents

1. [Add Firebase cloud messaging to your project](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#add-firebase-cloud-messaging-to-your-project)
2. [Get credentials for your app](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#get-credentials-for-your-app)
3. [Add the SDK to your project](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#Add-the-SDK-to-your-project)
4. [Extend the PushKFirebaseService](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK#Extend-the-PushKFirebaseService)
5. [Start using the SDK](https://github.com/kirillkotov/Push-SDK-Android/wiki/Start-using-the-SDK)

## Add Firebase cloud messaging to your project

You need to connect your app to your firebase project

### Either use official documentation:
https://firebase.google.com/docs/android/learn-more

### Or follow our guide(Recommended):
    
    TODO: Describe

## Get credentials for your app

* Provide your firebase project's cloud messaging server key to the PushSDK representative, and obtain required credentials to work with the SDK

## Add the SDK to your project

Make sure you have declared maven repository in your project (top-level) build.gradle
```
    allprojects {
        repositories {
            maven {
                url 'https://jitpack.io'
            }
        }
    }
```
Add dependency to your module (app-level) build.gradle
```
    dependencies {
        implementation 'com.github.kirillkotov:Push-SDK-Android:1.0.0.47'
    }
```
## Extend the PushKFirebaseService

Create a class that extends PushKFirebaseService

Specify "title" and "text" which may be displayed by the system in the "summary notification". 

Read more about receiving push messages and displaying notifications using the PushSDK [here](https://github.com/kirillkotov/Push-SDK-Android/wiki/Receiving-push-messages-and-showing-notifications)
```
    class MyPushKMessagingService : PushKFirebaseService(
        PARAM_NOTIFICATIONS_SUMMARY_TITLE_AND_TEXT = Pair("title", "text")
    ) {
    
        override fun onReceiveDataPush(appIsInForeground: Boolean, remoteMessage: RemoteMessage) {
            super.onReceiveDataPush(appIsInForeground, remoteMessage)
        }

        override fun onDisplayNotification(appIsInForeground: Boolean, remoteMessage: RemoteMessage) {
            super.onDisplayNotification(appIsInForeground, remoteMessage)
        }

        override fun onUnableToDisplayNotification(
            areNotificationsEnabled: Boolean,
            appIsInForeground: Boolean,
            remoteMessage: RemoteMessage
        ) {
            super.onUnableToDisplayNotification(
                areNotificationsEnabled,
                appIsInForeground,
                remoteMessage
            )
        }
    }
```
Add the service to your AndroidManifest.xml
```
    <service
            android:name=".MyPushKMessagingService"
            android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE"
            android:enabled="true"
            android:exported="true"
            android:stopWithTask="false"
            >
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT"/>
            </intent-filter>
        </service>
```