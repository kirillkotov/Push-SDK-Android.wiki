**First of all, read the guide on how to set up your project to work with the SDK** - [Setting up your project to work with the SDK](https://github.com/kirillkotov/Push-SDK-Android/wiki/Setting-up-your-project-to-work-with-the-SDK)

### Init the SDK:
    val pushSDK = PushSDK(
        this, 
        PushSdkParametersPublic.branchMasterValue, 
        "error", 
        "https://yourapilink.com/version/"
    )

### Register your device/application:
    pushSDK.push_register_new(
        "Client_API_Key",
        "App_Fingerprint",
        "UserMsisdn",
        "UserPassword"
    )

### Update registration:
    pushSDK.push_update_registration()

**Your application should now be able to receive push messages**

For more usage information - please see the [SDK method reference page](https://github.com/kirillkotov/Push-SDK-Android/wiki/SDK-method-reference)