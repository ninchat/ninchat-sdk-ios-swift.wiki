## Overriding Image Assets

Using the API delegate method `ninchat(session:overrideImageAssetForKey:)` you may supply your own Image assets as `UIImage` objects. See the table below for explanations on the supported asset keys.

Note that all the buttons may not be available in the UI. All the assets should be transparent where there is no color.

| Asset key                | Related UI control(s)                                  | Notes                                                        | Changes applied since version 0.4.4                          |
| ------------------------ | ------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| .iconLoader              | Progress indicator icon in queue view.                 |                                                              | **renamed** - _ninchatIconLoader_                            |
| .chatWritingIndicator    | User is typing.. Indicator icon in chat bubble         | Should be [animated](https://developer.apple.com/documentation/uikit/uiimage/1624149-animatedimagewithimages). | **renamed** - _ninchatIconChatWritingIndicator_              |
| .chatBackground          | Chat view's repeating texture.                         | Should be repeatable (tiling).                               | **renamed** - _ninchatChatBackground_                        |
| .primaryButton           | Background for the 'primary' button                    |                                                              | **deprecated** - use _CALayerConstant.ninchatPrimaryButton_  |
| .secondaryButton         | Background for the 'secondary' button                  |                                                              | **deprecated** - use _CALayerConstant.ninchatSecondaryButton_ |
| .chatCloseButton         | Background for 'close chat' button if it has title.    | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. | **deprecated** - use _CALayerConstant.ninchatChatCloseButton_ |
| .chatCloseButtonEmpty    | Background for 'close chat' button if it has no title. |                                                              | **deprecated** - use _CALayerConstant.ninchatChatCloseEmptyButton_ |
| .iconChatCloseButton     | Close icon for 'close chat' button.                    |                                                              | **deprecated** - use _CALayerConstant.ninchatChatCloseButton_ |
| .chatBubbleLeft          | Background for left side chat bubble (first message)   | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. | **unavailable** - the item cannot be overridden by images. use _ColorConstants.ninchatColorChatBubbleLeftText_ and _ColorConstants.ninchatColorChatBubbleLeftTint_ |
| .chatBubbleLeftRepeated  | Background for left side chat bubble (serial message)  | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. | **unavailable** - the item cannot be overridden by images. use _ColorConstants.ninchatColorChatBubbleLeftText_ and _ColorConstants.ninchatColorChatBubbleLeftTint_ |
| .chatBubbleRight         | Background for right side chat bubble (first message)  | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. | **unavailable** - the item cannot be overridden by images. use _ColorConstants.ninchatColorChatBubbleRightText_ and _ColorConstants.ninchatColorChatBubbleLeftTint_ |
| .chatBubbleRightRepeated | Background for right side chat bubble (serial message) | Must be [sliced](https://developer.apple.com/documentation/uikit/uiimage/1624102-resizableimagewithcapinsets) as it needs to stretch. | **unavailable** - the item cannot be overridden by images. use _ColorConstants.ninchatColorChatBubbleRightText_ and _ColorConstants.ninchatColorChatBubbleLeftTint_ |
| .chatAvatarLeft          | Placeholder avatar icon for others' messages.          |                                                              | **renamed** - _ninchatChatAvatarLeft_                        |
| .chatAvatarRight         | Placeholder avatar icon for my messages.               |                                                              | **renamed** - _ninchatChatAvatarRight_                       |
| .chatPlayVideo           | Play icon for videos                                   |                                                              | **renamed** - _ninchatChatPlayVideo_                         |
| .iconTextareaCamera      | Start video call button                                |                                                              | **renamed** - _ninchatIconTextareaCamera_                    |
| .iconTextareaAttachment  | Add attachment button                                  |                                                              | **renamed** - _ninchatIconTextareaAttachment_                |
| .iconDownload            | Download button icon                                   |                                                              | **renamed** - _ninchatIconDownload_                          |
| .textareaSubmitButton    | Background for send message button                     | When button title is set                                     | **deprecated** - use _CALayerConstant.ninchatTextareaSubmitButton_ |
| .iconVideoToggleFull     | Expand video to fullscreen                             |                                                              | **renamed** - _ninchatIconVideoToggleFull_                   |
| .iconVideoToggleNormal   | Shrink video to fit a window                           |                                                              | **renamed** - _ninchatIconVideoToggleNormal_                 |
| .iconVideoSoundOn        | Sound is enabled                                       |                                                              | **renamed** - _ninchatIconVideoSoundOn_                      |
| .iconVideoSoundOff       | Sound is muted                                         |                                                              | **renamed** - _ninchatIconVideoSoundOff_                     |
| .iconVideoMicrohoneOn    | Microphone is enabled                                  |                                                              | **renamed** - _ninchatIconVideoMicrophoneOn_                 |
| .iconVideoMicrophoneOff  | Microphone is muted                                    |                                                              | **renamed** - _ninchatIconVideoMicrophoneOff_                |
| .iconVideoCameraOn       | Camera is on                                           |                                                              | **renamed** - _ninchatIconVideoCameraOn_                     |
| .iconVideoCameraOff      | Camera is off                                          |                                                              | **renamed** - _ninchatIconVideoCameraOff_                    |
| .iconVideoHangup         | End the video call                                     |                                                              | **renamed** - _ninchatIconVideoHangup_                       |
| .iconRatingPositive      | Ratings view positive icon                             |                                                              | **renamed** - _ninchatIconRatingPositive_                    |
| .iconRatingNeutral       | Ratings view neutral icon                              |                                                              | **renamed** - _ninchatIconRatingNeutral_                     |
| .iconRatingNegative      | Ratings view negative icon                             |                                                              | **renamed** - _ninchatIconRatingNegative_                    |
| .questionnaireBackground | Questionnaire view's repeating texture.                | Should be repeatable (tiling).                               | **renamed** - _ninchatQuestionnaireBackground_               |

-----------

## Overriding Color Assets

Using the API delegate method `ninchat(session:overrideColorAssetForKey:)` you may supply your own color assets as `UIColor` objects. See the table below for explanations on the supported asset keys.

| Asset key                        | Related UI control(s)                             | Changes applied since version 0.4.4                          |
| -------------------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| .buttonPrimaryText               | Text on 'primary' buttons                         | **renamed** - _ninchatColorButtonPrimaryText_                |
| .buttonSecondaryText             | Text on 'secondary' buttons                       | **renamed** - _ninchatColorButtonSecondaryText_              |
| .infoText                        | Chat view's meta information (eg. 'Chat started') | **renamed** - _ninchatColorInfoText_                         |
| .chatName                        | User name above chat bubbles                      | **renamed** - _ninchatColorChatName_                         |
| .chatTimestamp                   | Timestamp above chat bubbles                      | **renamed** - _ninchatColorChatTimestamp_                    |
| .chatBubbleLeftText              | Text in others' chat messages                     | **renamed** - _ninchatColorChatBubbleLeftText_               |
| .chatBubbleRightText             | Text in my chat messages                          | **renamed** - _ninchatColorChatBubbleRightText_              |
| .chatBubbleLeftTint              | Background color for left side chat bubbles       | **renamed** - _ninchatColorChatBubbleLeftTint_               |
| .chatBubbleRightTint             | Background color for right side chat bubbles      | **renamed** - _ninchatColorChatBubbleRightTint_              |
| .chatCloseButtonBackground       | Background Color for 'Close Chat' button.         | **deprecated** - use _CALayerConstant.ninchatChatCloseButton_ |
| .ninchatColorButtonCloseChatText | Text Color for 'Close Chat' button                |                                                              |
| .textareaText                    | Chat input text                                   | **renamed** - _ninchatColorTextareaText_                     |
| .textareaSubmit                  | Background of the submit button                   | **deprecated** - use _CALayerConstant.ninchatTextareaSubmitButton_ |
| .textareaSubmitText              | Text of the submit button title                   | **renamed** - _ninchatColorTextareaSubmitText_               |
| .textareaPlaceholder             | Chat input placeholder                            | **renamed** - _ninchatColorTextareaPlaceholder_              |
| .chatBubbleLeftLink              | Link color in others' messages                    | **renamed** - _ninchatColorChatBubbleLeftLink_               |
| .chatBubbleRightLink             | Link color in my messages                         | **renamed** - _ninchatColorChatBubbleRightLink_              |
| .modalText                       | Text in 'modal dialogs'                           | **renamed** - _ninchatColorModalTitleText_                   |
| .modalBackground                 | Background in 'modal dialogs'                     | **deprecated** - use _CALayerConstant.ninchatModalTop_ and _CALayerConstant.ninchatModalBottom_ |
| .backgroundTop                   | Background of the top part in some views          | **deprecated** - use _CALayerConstant.ninchatBackgroundTop_  |
| .textTop                         | Text in top parts of some views                   | **renamed** - _ninchatColorTextTop_                          |
| .textBottom                      | Text in bottom parts of some views                | **renamed** - _ninchatColorTextBottom_                       |
| .link                            | Link color (except in chat bubbles)               | **renamed** - _ninchatColorLink_                             |
| .backgroundBottom                | Background of the bottom part in some views       | **deprecated** - use _CALayerConstant.ninchatBackgroundBottom_ |
| .ratingPositiveText              | Text of the positive rating button                | **renamed** - _ninchatColorRatingPositiveText_               |
| .ratingNeutralText               | Text of the neutral rating button                 | **renamed** - _ninchatColorRatingNeutralText_                |
| .ratingNegativeText              | Text of the negative rating button                | **renamed** - _ninchatColorRatingNegativeText_               |

-----------

## Overriding UIKit Layers

Starting version [0.4.0](https://github.com/somia/ninchat-sdk-ios-swift/releases/tag/0.4.0), the SDK introduces `ninchat(session:overrideLayer)` delegate as a more sophisticated approach for overriding UIKit elements. By benefiting from `CALayer `, the application can apply any UI changes including border width and radius, background colors and gradients, and many other options. The below is a list of supported overriding options, which would be extended in a near future.

| Asset Key                            | Related UIControl(s)                     | Added in version           |
| ------------------------------------ | ---------------------------------------- | -------------------------- |
| .ninchatChatCloseButton              | Chat Close Button                        | 0.4.0                      |
| .ninchatTextareaSubmitButton         | Chat Text Area Send Button               | 0.4.0                      |
| .ninchatPrimaryButton                | All Primary Buttons                      | 0.4.4                      |
| .ninchatSecondaryButton              | All Secondary Buttons                    | 0.4.4                      |
| .ninchatChatCloseEmptyButton         | Chat Close Button With No Title          | 0.4.4                      |
| .ninchatModalTop                     | Top Part In Some Views                   | 0.4.4                      |
| .ninchatModalBottom                  | Bottom Part In Some Views                | 0.4.4                      |
| .ninchatBackgroundTop                | Background Of Top Part In Some Views     | 0.4.4                      |
| .ninchatBackgroundBottom             | Background Of Bottom Part In Some Views  | 0.4.4                      |
| .ninchatQuestionnaireRadioSelected   | Questionnaire 'Radio' When Selected      | 0.4.4                      |
| .ninchatQuestionnaireRadioUnselected | Questionnaire 'Radio' When Unselected    | 0.4.4                      |
| .ninchatQuestionnaireNavigationNext  | Questionnaire 'Next' Button              | 0.4.4                      |
| .ninchatQuestionnaireNavigationBack  | Questionnaire 'Back' Button              | 0.4.4                      |

-----------

## Overriding Questionnaire Color Assets

Starting version [0.3.0](https://github.com/somia/ninchat-sdk-ios-swift/releases/tag/0.3.0), the SDK supports questionnaire feature before the chat starts and after the chat is finished. Using the API delegate method `ninchat(session:overrideQuestionnaireColorAssetKey)` you may supply your own color assets as `UIColor` objects. See the table below for explanations on the supported asset keys.

| Asset key                    | Related UI control(s)                                        | Changes applied since version 0.4.4                          |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| .titleTextColor              | Text on _Title_  items                                       | **renamed** - _ninchatQuestionnaireColorTitleText_           |
| .textInputColor              | Text on _Input_ items                                        | **renamed** - _ninchatQuestionnaireColorTextInput_           |
| .radioPrimaryText            | Text on 'primary' _Radio_ buttons                            | **renamed** - _ninchatQuestionnaireColorRadioSelectedText_   |
| .radioSecondaryText          | Text on 'secondary' _Radio_ buttons                          | **renamed** - _ninchatQuestionnaireColorRadioUnselectedText_ |
| .radioPrimaryBackground      | Background of 'primary' _Radio_ buttons                      | **deprecated** - use _CALayerConstant.ninchatQuestionnaireRadioSelected_ |
| .radioSecondaryBackground    | Background of 'secondary' _Radio_ buttons                    | **deprecated** - use _CALayerConstant.ninchatQuestionnaireRadioUnselected_ |
| .checkboxPrimaryText         | Text on 'primary' _Checkbox_ items                           | **renamed** - _ninchatQuestionnaireColorCheckboxSelectedText_ |
| .checkboxSecondaryText       | Text on 'secondary' _Checkbox_ items                         | **renamed** - _ninchatQuestionnaireColorCheckboxUnselectedText_ |
| .checkboxSelectedIndicator   | Tint and border on 'primary' _Checkbox_ items                | **renamed** - _ninchatQuestionnaireCheckboxSelectedIndicator_ |
| .checkboxDeselectedIndicator | Tint and border on 'secondary' _Checkbox_ items              | **renamed** - _ninchatQuestionnaireCheckboxUnselectedIndicator_ |
| .selectSelectedText          | Text, indicator, and border color for 'selected' state on _Select_ items | **renamed** - _ninchatQuestionnaireColorSelectSelectedText_  |
| .selectNormalText            | Text, indicator, and border color for 'normal' state on _Select_ items | **renamed** - _ninchatQuestionnaireColorSelectUnselectText_  |
| .selectSelectedBackground    | Background on 'selected' state on _Select_ items             | **renamed** - _ninchatQuestionnaireSelectSelected_           |
| .selectDeselectedBackground  | Background on 'deselected' state on _Select_ items           | **renamed** - _ninchatQuestionnaireSelectUnselected_         |
| .navigationNextText          | Text and border on _Next_ navigation button                  | **renamed** - _ninchatQuestionnaireColorNavigationNextText_  |
| .navigationBackText          | Text and border on _Back_ navigation button                  | **renamed** - _ninchatQuestionnaireColorNavigationBackText_  |
| .navigationNextBackground    | Background on _Next_ navigation button                       | **deprecated** - use _CALayerConstant.ninchatQuestionnaireNavigationNext_ |
| .navigationBackBackground    | Background on _Back_ navigation button                       | **deprecated** - use _CALayerConstant.ninchatQuestionnaireNavigationBack_ |