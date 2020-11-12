# PushSDK class

Main class, used for initialization

```kotlin
class PushSDK(
    context: Context,
    platform_branch: UrlsPlatformList = PushSdkParametersPublic.branchMasterValue,
    log_level: String = "error",
    basePushURL: String
){
...
}
```
Params:
* `context` - the context you would like to use
* `platform_branch` - 
* `log_level` - 
* `basePushURL` - base URL path to the API

Usage example:
```kotlin
val pushSDK = PushSDK(
    context = this,
    basePushURL = "https://yourapilink.com/version/"
)
```

## push_register_new

Register the device

Params:
* `X_Push_Client_API_Key` - API key that you would be provided with
* `X_Push_App_Fingerprint` - APP fingerprint that you would be provided with
* `user_msisdn` - Device's phone number
* `user_password` - password, associated with Device's phone number
* `X_FCM_token` - your firebase cloud messaging token

Usage examples:

```kotlin
pushSDK.push_register_new(
    "Client_API_Key",  //API key that you would be provided with
    "App_Fingerprint", //APP fingerprint that you would be provided with
    "88002000600", //Device's phone number
    "UserPassword" //password, associated with Device's phone number
)
```
```kotlin
pushSDK.push_register_new(
    "Client_API_Key",  //API key that you would be provided with
    "App_Fingerprint", //APP fingerprint that you would be provided with
    "UserMsisdn", //Device's phone number
    "UserPassword", //password, associated with Device's phone number
    "FCM token" //your firebase cloud messaging token
)
```

## push_update_registration

Update registration

Params:

Usage example:
```kotlin

```

## push_clear_current_device

Remove the current device from database (if registered)

Params:

Usage example:
```kotlin

```

## push_clear_all_device

Remove all devices registered with the current phone number from database

Params:

Usage example:
```kotlin

```

## push_get_device_all_from_server

Get a list of all devices registered with the current phone number

Params:

Usage example:
```kotlin

```

## push_get_message_history

Get message history

Params:

Usage example:
```kotlin

```

## push_check_queue

Checks undelivered message queue and sends delivery report for the messages

Params:

Usage example:
```kotlin

```

## push_send_message_callback

Send a message to the server and receive a callback

Params:

Usage example:
```kotlin

```

## push_message_delivery_report

Send a delivery report for a specific message

Params:

Usage example:
```kotlin

```

## rewrite_msisdn

Change phone number

Params:

Usage example:
```kotlin

```

## rewrite_password

Change password

Params:

Usage example:
```kotlin

```