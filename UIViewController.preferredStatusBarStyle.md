This property (preferred-status-bar-style) only works if the VC's preferredStatusBarStyle is called (aside from other [basic configs](http://stackoverflow.com/questions/19013975/ios-7-and-later-set-status-bar-style-per-view-controller))

In most cases you'll need to do a little configuration to ensure it is called, by propagating the call properly from rootViewController to the view controller.

i.e.  

Say this is your hierarchy is RootViewController contains a UINavigationController which contains your VC.  

You'll need to ensure:
- RootViewController.childViewControllerForStatusBarStyle is set to the UINavigationController
- UINavigationController.childViewControllerForStatusBarStyle is set to the active view controller  (NXSSNavigationController already does this).

Specifying this property will override your code-level return value of preferredStatusBarStyle.