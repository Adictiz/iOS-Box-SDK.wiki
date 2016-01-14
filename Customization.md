## Customization options 

Customization options list : 

* Show/hide the navigation bar
* Show/hide the campaign name as title in the navigation bar
* Change the title font color 
* Change the navigation bar background color
* Tint the navigation bar buttons color
* Replace the back & action buttons with a bitmap image
* Show/hide the back button (only if the navigation bar is hidden)

## Implementation

Right after you initialized the SDK, you can instantiate a `BWebviewOptions` object and set your customization options by calling the Box class method `setWebviewOptions`.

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

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    [Box initialize:@"1234abcd"];
    
    BWebviewOptions *options = [[BWebviewOptions alloc] init];
    [options setNavigationBarHidden:false];
    [options setNavigationBarTitleVisible:true];
    [options setNavigationBarBackgroundColor:[UIColor whiteColor]];
    [options setNavigationBarButtonsColor:[UIColor darkGrayColor]];
    [options setNavigationBarTitleColor:[UIColor darkGrayColor]];    
    [options setNavigationBarBackButton:[UIImage imageNamed:@"my_back_button.png"]];
    
    [Box setWebviewOptions:options];
    
    return YES;
}
```