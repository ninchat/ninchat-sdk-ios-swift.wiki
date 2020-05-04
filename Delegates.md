The SDK uses a delegate pattern for providing callbacks into the host application over `NINChatSessionDelegate` protocol. See below for implementing these methods. All of these  methods are always called on the main UI thread.



### Session did end

```swift
/// This method is called when the chat session has terminated.
/// The host app should remove the SDK UI from its UI stack and restore
/// the navigation bar if it uses one.
func ninchatDidEnd(_ ninchat: NINChatSession) {
	  self.navigationController?.popToViewController(self, animated: true)
  	self.ninchatSession.deallocate()
}
```



### Override SDK assets (color, image)

```swift
/// This method is called when ever loading an overrideable graphics asset;
/// the host app may supply a custom UIImage and UIColor to be shown in the SDK UI.
/// For any asset it does NOT wish to override, return nil.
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
```



### Low-level API event

```swift
/// This method is called when ever a low-level API event is received.
/// The host application may respond to these events by using the exposed
/// low-level library; see NINChatSession.session. Optional method.
func ninchat(_ session: NINChatSession, onLowLevelEvent params: NINLowLevelClientProps, payload: NINLowLevelClientPayload, lastReply: Bool) {
    let eventType = try! params.getString("event")
    switch eventType {
    case "channel_joined":
        log.debug("We joined a channel.");
    default:
        break
    }
}
```



### SDK Log output

```swift
/// This method is called when the SDK emits a log message. Optional method.
func ninchat(_ session: NINChatSession, didOutputSDKLog message: String) {
    log.debug("Ninchat session ended; removing the SDK UI")
}

```



### Session resume did fail

```swift
/// This method is called when the SDK was unable to resume a session using provided credentials.
/// The return value determines if the SDK should initiate a new session or not.
func ninchatDidFail(toResumeSession session: NINChatSession) -> Bool {
     return true
} 
```