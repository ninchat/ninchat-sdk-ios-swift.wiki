The SDK uses a delegate pattern for providing callbacks into the host application over `NINChatSessionDelegate` protocol. See below for implementing these methods. All of these  methods are always called on the main UI thread.



### Session did end

This *required* method is called when the chat session has terminated. The host app should remove the SDK UI from its UI stack and restore the navigation bar if it uses one.

```swift
func ninchatDidEnd(_ ninchat: NINChatSession) {
	  self.navigationController?.popToViewController(self, animated: true)
  	self.ninchatSession.deallocate()
}
```



### Override SDK assets (color, image, CALayer)

These *optional* methods are called when ever loading an overrideable graphics asset. The host app may supply a custom UIImage and UIColor to be shown in the SDK UI. Starting version [0.4.0](https://github.com/somia/ninchat-sdk-ios-swift/releases/tag/0.4.0), the SDK has an additional delegate function for overriding UIKit layers. List of available keys are available [here](https://github.com/somia/ninchat-sdk-ios-swift/wiki/Assets)

```swift
func ninchat(_ session: NINChatSession, overrideColorAssetForKey assetKey: ColorConstants) -> UIColor? {
    switch assetKey {
    case .buttonPrimaryText:
        return .yellow
    default:
        return nil
    }
}

func ninchat(_ session: NINChatSession, overrideImageAssetForKey assetKey: AssetConstants) -> UIImage? {
    switch assetKey {
    case .queueViewProgressIndicator:
        return UIImage(named: "icon_queue_progress_indicator")
    default:
        return nil
    }
}

func ninchat(_ session: NINChatSession, overrideLayer assetKey: CALayerConstant) -> CALayer? {
  switch assetKey {
    case .ninchatChatCloseButton:
      let layer = CALayer()
    	layer.backgroundColor = UIColor.red.cgColor
    	layer.masksToBounds = true
    	layer.cornerRadius = 20.0
    	layer.borderWidth = 1.0
    	return layer
    default:
        return nil
  }
}
```



### Low-level API event

This *optional* method is called when ever a low-level API event is received. The host application may respond to these events by using the exposed low-level library; see NINChatSession.session. To use this delegate method, the host app must import `NinchatLowLevelClient`.

```swift
import NinchatLowLevelClient

func ninchat(_ session: NINChatSession, onLowLevelEvent params: NINLowLevelClientProps, payload: NINLowLevelClientPayload, lastReply: Bool) {
    let eventType = try! params.getString("event")
    switch eventType {
    case "channel_joined":
      print("We joined a channel.");
    case "error":
      print("\(params.ninchatError?.type ?? ""): \(params.ninchatError?.reason ?? "")")
    default:
        break
    }
}
```



### SDK Log output

This *optional* method is called when the SDK emits a log message.

```swift
func ninchat(_ session: NINChatSession, didOutputSDKLog message: String) {
    log.debug("Ninchat session ended; removing the SDK UI")
}
```



### Session resume did fail

This *optional* method is called when the SDK was unable to resume a session using provided credentials. The return value determines if the SDK should initiate a new session or not.

```swift
func ninchatDidFail(toResumeSession session: NINChatSession) -> Bool {
     return true
} 
```