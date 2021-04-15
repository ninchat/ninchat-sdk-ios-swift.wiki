## Overriding Image Assets

Using the API delegate method `ninchat(session:overrideImageAssetForKey:)` you may supply your own Image assets as `UIImage` objects. See the table below for explanations on the supported asset keys.

Note that all the buttons may not be available in the UI. All the assets should be transparent where there is no color.

| Asset key                | Related UI control(s)                                  | Notes                                                        |
| ------------------------ | ------------------------------------------------------ | ------------------------------------------------------------ |
| .primaryButton           | Background for the 'primary' button                    |                                                              |
| .secondaryButton         | Background for the 'secondary' button                  |                                                              |
| .iconDownload            | Download button icon                                   |                                                              |
| .iconLoader              | Progress indicator icon in queue view.                 |                                                              |
| .chatWritingIndicator    | User is typing.. Indicator icon in chat bubble         | Should be [animated](https://developer.apple.com/documentation/uikit/uiimage/1624149-animatedimagewithimages). |
| .chatBackground          | Chat view's repeating texture.                         | Should be repeatable (tiling).                               |
| .chatCloseButton         | Background for 'close chat' button if it has title.    | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. |
| .chatCloseButtonEmpty    | Background for 'close chat' button if it has no title. |                                                              |
| .iconChatCloseButton     | Close icon for 'close chat' button.                    |                                                              |
| .chatBubbleLeft          | Background for left side chat bubble (first message)   | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. |
| .chatBubbleLeftRepeated  | Background for left side chat bubble (serial message)  | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. |
| .chatBubbleRight         | Background for right side chat bubble (first message)  | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. |
| .chatBubbleRightRepeated | Background for right side chat bubble (serial message) | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. |
| .iconRatingPositive      | Ratings view positive icon                             |                                                              |
| .iconRatingNeutral       | Ratings view neutral icon                              |                                                              |
| .iconRatingNegative      | Ratings view negative icon                             |                                                              |
| .chatAvatarRight         | Placeholder avatar icon for my messages.               |                                                              |
| .chatAvatarLeft          | Placeholder avatar icon for others' messages.          |                                                              |
| .chatPlayVideo           | Play icon for videos                                   |                                                              |
| .iconTextareaCamera      | Start video call button                                |                                                              |
| .iconTextareaAttachment  | Add attachment button                                  |                                                              |
| .textareaSubmitButton    | Background for send message button                     | When button title is set                                     |
| .iconVideoToggleFull     | Expand video to fullscreen                             |                                                              |
| .iconVideoToggleNormal   | Shrink video to fit a window                           |                                                              |
| .iconVideoSoundOn        | Sound is enabled                                       |                                                              |
| .iconVideoSoundOff       | Sound is muted                                         |                                                              |
| .iconVideoMicrohoneOn    | Microphone is enabled                                  |                                                              |
| .iconVideoMicrophoneOff  | Microphone is muted                                    |                                                              |
| .iconVideoCameraOn       | Camera is on                                           |                                                              |
| .iconVideoCameraOff      | Camera is off                                          |                                                              |
| .iconVideoHangup         | End the video call                                     |                                                              |


-----------

## Overriding Color Assets

Using the API delegate method `ninchat(session:overrideColorAssetForKey:)` you may supply your own color assets as `UIColor` objects. See the table below for explanations on the supported asset keys.

| Asset key                  | Related UI control(s)                             |
| -------------------------- | ------------------------------------------------- |
| .buttonPrimaryText         | Text on 'primary' buttons                         |
| .buttonSecondaryText       | Text on 'secondary' buttons                       |
| .infoText                  | Chat view's meta information (eg. 'Chat started') |
| .chatName                  | User name above chat bubbles                      |
| .chatTimestamp             | Timestamp above chat bubbles                      |
| .chatBubbleLeftText        | Text in others' chat messages                     |
| .chatBubbleLeftTint        | Background color for left side chat bubbles       |
| .chatBubbleRightText       | Text in my chat messages                          |
| .chatBubbleRightTint       | Background color for right side chat bubbles      |
| .chatCloseButtonBackground | Background Color for 'Close Chat' button.         |
| .textareaText              | Chat input text                                   |
| .textareaPlaceholder       | Chat input placeholder                            |
| .textareaSubmit            | Background of the submit button                   |
| .textareaSubmitText        | Text of the submit button title                   |
| .chatBubbleLeftLink        | Link color in others' messages                    |
| .chatBubbleRightLink       | Link color in my messages                         |
| .modalBackground           | Background in 'modal dialogs'                     |
| .modalText                 | Text in 'modal dialogs'                           |
| .backgroundTop             | Background of the top part in some views          |
| .textTop                   | Text in top parts of some views                   |
| .link                      | Link color (except in chat bubbles)               |
| .backgroundBottom          | Background of the bottom part in some views       |
| .textBottom                | Text in bottom parts of some views                |
| .ratingPositiveText        | Text of the positive rating button                |
| .ratingNeutralText         | Text of the neutral rating button                 |
| .ratingNegativeText        | Text of the negative rating button                |


-----------

## Overriding UIKit Layers

Starting version [0.4.0](https://github.com/somia/ninchat-sdk-ios-swift/releases/tag/0.4.0), the SDK introduces `ninchat(session:overrideLayer)` delegate as a more sophisticated approach for overriding UIKit elements. By benefiting from `CALayer `, the application can apply any UI changes including border width and radius, background colors and gradients, and many other options.   The below is a list of supported overriding options, which would be extended in a near future. 

| Asset Key                    | Related UIControl(s)       |
| ---------------------------- | -------------------------- |
| .ninchatChatCloseButton      | Chat Close Button          |
| .ninchatTextareaSubmitButton | Chat Text Area Send Button |


-----------

## Overriding Questionnaire Color Assets

Starting version [0.3.0](https://github.com/somia/ninchat-sdk-ios-swift/releases/tag/0.3.0), the SDK supports questionnaire feature before the chat starts and after the chat is finished. Using the API delegate method `ninchat(session:overrideQuestionnaireColorAssetKey)` you may supply your own color assets as `UIColor` objects. See the table below for explanations on the supported asset keys.

| Asset key                    | Related UI control(s)                                        |
| ---------------------------- | ------------------------------------------------------------ |
| .titleTextColor              | Text on _Title_  items                                       |
| .textInputColor              | Text on _Input_ items                                        |
| .radioPrimaryText            | Text on 'primary' _Radio_ buttons                            |
| .radioSecondaryText          | Text on 'secondary' _Radio_ buttons                          |
| .radioPrimaryBackground      | Background of 'primary' _Radio_ buttons                      |
| .radioSecondaryBackground    | Background of 'secondary' _Radio_ buttons                    |
| .checkboxPrimaryText         | Text on 'primary' _Checkbox_ items                           |
| .checkboxSecondaryText       | Text on 'secondary' _Checkbox_ items                         |
| .checkboxSelectedIndicator   | Tint and border on 'primary' _Checkbox_ items                |
| .checkboxDeselectedIndicator | Tint and border on 'secondary' _Checkbox_ items              |
| .selectSelectedText          | Text, indicator, and border color for 'selected' state on _Select_ items |
| .selectNormalText            | Text, indicator, and border color for 'normal' state on _Select_ items |
| .selectSelectedBackground    | Background on 'selected' state on _Select_ items             |
| .selectDeselectedBackground  | Background on 'deselected' state on _Select_ items           |
| .navigationNextText          | Text and border on _Next_ navigation button                  |
| .navigationBackText          | Text and border on _Back_ navigation button                  |
| .navigationNextBackground    | Background on _Next_ navigation button                       |
| .navigationBackBackground    | Background on _Back_ navigation button                       |

