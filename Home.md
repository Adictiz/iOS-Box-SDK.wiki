## Getting Started

This documentation assumes that you have at least one live Box campaign, a Box broadcasting platform registered in your Box account, and that you retrieved your associated `mediaKey`.

The basic integration steps are :

* Download the Box iOS SDK
* Add the Box iOS SDK in your iOS application
* Initialize the Box iOS
* Retrieve your Box campaigns list
* Display the Box campaign of your choice
* Handle the Box campaign deep linking

---

## Download the Box iOS SDK

The Box iOS is distributed as a compiled iOS framework and a resources bundle.

We provided an archive containing them :

* [Box iOS SDK 1.0.1.zip][archive]

Includes `Box.framework`

---
## Integrate the Box iOS SDK

These instructions assume that you have downloaded [the Box iOS SDK archive][archive].

1. Unzip the Box iOS SDK archive
2. Drag the `Box.framework` into your Xcode project folder (be sure to check the *Copy items into destination group's folder* option)
![cap0.gif](https://s3-eu-west-1.amazonaws.com/adictizbox/data/ios-sdk/images/cap0.gif)
3. Add the following frameworks to your project : `MobileCoreService.framework`, `UIKit.framework`, `SystemConfiguration.framework`, `webkit.framework` 
![cap2.gif](https://s3-eu-west-1.amazonaws.com/adictizbox/data/ios-sdk/images/cap1.gif) 
4. Add the `-ObjC` value to the *Other Linker Flags* option in your Xcode project Build Settings
![cap3.gif](https://s3-eu-west-1.amazonaws.com/adictizbox/data/ios-sdk/images/cap3.gif)
5. Add the key `View controller-based status bar appearance` with the value 'No' in the file Info.plist
![cap4.gif](https://bitbucket-assetroot.s3.amazonaws.com/repository/dez588/2495632112-cap2.gif?Signature=rQn3p6b9zD1WfB7k3eD%2F%2FqtrmWM%3D&Expires=1452524475&AWSAccessKeyId=AKIAIWY5XSVPZPDQYRQQ)

---
## Display a Box campaign in your iOS application

Once you have integrated the Box iOS SDK into your Xcode project, you just have to follow these steps to start displaying your Box campaign :

* In your application delegate's header file

1. Import the `Box/Box.h` header file

* In your application delegate's implementation file

1. Identify the `application:didFinishLaunchingWithOptions` method
2. Call the `Box` class method `initialize` passing your `mediaKey`

* In your view controller's header file

1. Import the `Box/Box.h` header file
2. Adopt the `BBoxRequestDelegate` protocol

* In your view controller's implementation file

1. Implement the `BBoxRequestDelegate` protocol by adding at least `onGetCampaignsListSuccess`
2. Call the `Box` class method `getCampaignsList`, passing the delegate reference. This is typically done in the `viewDidLoad` method.
3. In the `onGetCampaignsListSuccess` method, parse the response and call the `Box` class method `showCampaign` passing a campaign ID

**Integration example**

AppDelegate.h
```
#import <UIKit/UIKit.h>
#import <Box/Box.h>

@interface AppDelegate : UIResponder <UIApplicationDelegate>

@property (strong, nonatomic) UIWindow *window;

@end
```

AppDelegate.m
```
#import "AppDelegate.h"
#import "Box.h"

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    [Box initialize:@"1234abcd"];
    
    return YES;
}

```

ViewController.h
```
#import <UIKit/UIKit.h>
#import <Box/Box.h>

@interface ViewController : UIViewController <BBoxRequestDelegate>

@end
```

ViewController.m
```
#import "ViewController.h"

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    [Box getCampaignsList:self];
}

#pragma mark - BBoxRequestListener

- (void)onGetCampaignsListSuccess:(NSString *)response {
    NSData *dataResponse = [response dataUsingEncoding:NSUTF8StringEncoding];
    NSArray *arrayResponse = [NSJSONSerialization JSONObjectWithData:dataResponse 
                                                  options:NSJSONReadingMutableContainers
                                                  error:nil];
    
    NSDictionary *operation = arrayResponse[0];
    NSString *operationID = [operation objectForKey:@"id"];
    
    [Box showCampaign:operationID];
}

- (void)onGetCampaignsListFailure:(NSString *)error {
    // Your code to handle the error
}
@end
```

---
## Handle Box campaign deep linking

To handle the Box campaign deep linking, you have to follow those steps :

1. Add the scheme `adbx{YourMediaKey}`, where `{YourMediaKey}` is replaced by the `mediaKey` you retrieved from the Adictiz Box interface. For example if your `mediaKey` is `1234abcd`, the scheme to add will be `adbx1234abcd`. (For more information about adding a custom URL scheme read [this article][customURL]).
2. In your application delegate implementation call Box class method `handleOpenURL` inside the `application:openURL:sourceApplication:annotation:` method

**Integration example**

AppDelegate.m
```
#import "AppDelegate.h"
#import <Box/Box.h>

@implementation AppDelegate
...
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
 
    [Box handleOpenURL:url];
    
    return YES;
}

@end
```

## Getting More

If you want to customize the webview navigation bar you can read [this article][customization].

The SDK provides two fast integration methods :

* The integrated banner view method, which allows to automatically display a simple banner. For more informations read [this article][BannerView].
* The integrated campaigns list method, which allows to automatically display a scrollview containing all your live campaigns banners. For more informations read [this article][ScrollViewBanners].


You can download a sample application which regroups the box methods. [Click here to download the project][sampleApp].


[sampleApp]: https://github.com/Adictiz/iOS-Box-SDK/blob/master/Box-SampleProject-1.0.1.zip?raw=true
[customization]: https://github.com/Adictiz/iOS-Box-SDK/wiki/Customization
[customURL]: https://github.com/Adictiz/iOS-Box-SDK/wiki/Custom-URL
[archive]: https://github.com/Adictiz/iOS-Box-SDK/raw/master/Box-IOS-SDK-1.0.1.zip?raw=true "Box iOS SDK archive"
[BannerView]: https://github.com/Adictiz/iOS-Box-SDK/wiki/Banner-view
[ScrollViewBanners]: https://github.com/Adictiz/iOS-Box-SDK/wiki/Display-the-banners