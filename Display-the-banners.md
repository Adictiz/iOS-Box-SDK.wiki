## Get started 

You have the possibility to display a view which contains all live campaign banners.
You just need to call the method  `getCampaignsListView'.

**example**

```

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    UIView * v = [Box getCampaignsListView];
    [self.view addSubview:v];
}
```

## Get more 

Optionally you can set the scroll container view width and height. For more informations see the classes references.


The banner is always resized proportionally to its original size. In the case of the view is too short to display all the live campaign banners, users can scroll the view. 