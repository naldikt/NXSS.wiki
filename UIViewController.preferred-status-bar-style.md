This property only works if the VC's preferredStatusBarStyle is called (aside from other [http://stackoverflow.com/questions/19013975/ios-7-and-later-set-status-bar-style-per-view-controller](basic configs))

In most cases you'll need to do a little configuration to ensure it is called, by propagating the call properly from rootViewController to the view controller.

i.e.  Say this is your hierarchy:  RootViewController contains a UINavigationController which contains your VC.  You'll need to ensure RootViewController.childViewControllerForStatusBarStyle is set to the UINavigationController, and UINavigationController.childViewControllerForStatusBarStyle is set to the active view controller  (note that NXSSNavigationController already does this).