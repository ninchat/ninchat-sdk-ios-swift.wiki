# Ninchat iOS Swift SDK
Welcome to the Swift iOS SDK wiki! This wiki contains useful guides and how to use the new SDK properly for your iOS projects. Choose the topic from the pages on the right panel or the table of content below according to your needs.



### Table of Contents

* [Installation](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Installation)
* [How to use the SDK](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage)
    * [Create the API client](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#creating-the-api-client)
        * [Configuration](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#configuration)
          * [Username](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#username)
        * [Optional parameters](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#optional-parameters)
        * [User agent header](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#user-agent-header-optional)
    * [Start the API client](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#start-the-api-client)
    * [Resume a session](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#resume-a-session)
        * [Metadata on session resume](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#metadata-on-a-session-resume)
    * [Showing the SDK UI](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#showing-the-sdk-ui)
    * [Catch errors](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#catch-errors)
    * [Deallocate SDK](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#deallocate-sdk)
    * [Limitations imposed by the SDK](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Usage#limitations-imposed-by-the-sdk)
* [SDK delegate methods](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Delegates)
    * [Session did end](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Delegates#session-did-end)
    * [Override SDK assets](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Delegates#override-sdk-assets-color-image)
    * [Low-level API event](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Delegates#low-level-api-event)
    * [SDK Log output](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Delegates#sdk-log-output)
    * [Session resume did fail](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Delegates#session-resume-did-fail)
* [Assets](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Assets)
    * [Overriding Image Assets](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Assets#overriding-image-assets)
    * [Overriding Color Assets](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Assets#overriding-color-assets)
    * [Overriding Questionnaire Color Assets](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Assets#overriding-questionnaire-color-assets)

 Use the following document to migrate your application to the new SDK if you are currently using [legacy objective-c SDK](https://github.com/somia/ninchat-sdk-ios)

* [How to migrate](https://github.com/somia/ninchat-sdk-ios-swift/wiki/how-to-migrate)



### Low level API

The SDK exposes the low-level communications interface as `NINChatSession.session`. The host app may use this object to communicate to the server, bypassing the SDK logic. See [Ninchat API Reference](https://github.com/ninchat/ninchat-api/blob/v2/api.md) for information about the API's outbound Actions and inbound Events.



### Questionnaire (Lightbot)

Starting version [0.3.0](https://github.com/somia/ninchat-sdk-ios-swift/releases/tag/0.3.0) the SDK supports Ninchat's _Lightbot_ or _Questionnaire_ feature. For more information about how to design your _questionnaire_ follow the instruction at the wiki: https://github.com/somia/customer/wiki/Questionnaires



### Contact

If you have any questions, feel free to contact me:

- Hassan Shahbazi / Ninchat [hassan@ninchat.com](mailto:hassan@ninchat.com)