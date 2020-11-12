**First of all, read the guide on how to set up your project to work with the SDK** - [Setting up your project to work with the SDK](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK)

### Init the SDK:

Make sure you have extended the `PushKFirebaseService` and added it to the `AndroidManifest.xml`

Init the SDK with the following basic parameters:
* `context` - the context you would like to use
* `basePushURL` - base URL path to the API

    val pushSDK = PushSDK(
        context = this,
        basePushURL = "https://yourapilink.com/version/"
    )

### Register your device/application:

* Either register your device by using:
    pushSDK.push_register_new(
        "Client_API_Key",  //API key that you would be provided with
        "App_Fingerprint", //APP fingerprint that you would be provided with
        "UserMsisdn", //Device's phone number
        "UserPassword" //password, associated with Device's phone number
    )

    pushSDK.push_update_registration()

This will register the device withing the system and automatically pick up your current firebase cloud messaging token

* Or register your device by manually specifying your firebase cloud messaging token:
    pushSDK.push_register_new(
        "Client_API_Key",  //API key that you would be provided with
        "App_Fingerprint", //APP fingerprint that you would be provided with
        "UserMsisdn", //Device's phone number
        "UserPassword", //password, associated with Device's phone number
        "FCM token" //your firebase cloud messaging token
    )

This will register the device withing the system and use the specified firebase cloud messaging token

**Your application should now be able to receive push messages**

For more usage information - please see the [SDK method reference page](https://github.com/kirillkotov/Push-SDK-Android/wiki/SDK-method-reference)