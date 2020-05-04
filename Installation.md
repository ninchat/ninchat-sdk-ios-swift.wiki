# Installation

SDK is available for iOS project running iOS >= 10.0 on Cocoapods. Use the following example to install the SDK.

```
platform :ios, '10.0'
use_frameworks!

source 'https://cdn.cocoapods.org/'
source 'https://github.com/somia/ninchat-podspecs.git'

target 'NinchatClient' do
    pod 'NinchatSDKSwift'
end
```

Then, run the commands in *Terminal*: ```pod update && pod install```

