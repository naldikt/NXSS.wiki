NXSSNavigationController is a subclass of UINavigationController, intended to help style your UINavigationBar specific for the needs of current UIViewController. All methods in this class shall be public so container app can further subclass / extend its capability, to put custom implementation and propagate its delegate.

NXSS extends UINavigationItem to add "nxssClass" property which is read by NXSSNavigationController when active viewController changes and used to style the UINavigationBar.

To be specific: On viewController changes, it sees if the new viewController.navigationItem.nxssClass exits. If it is, use it to style the UINavigationBar.  Otherwise, use global "UINavigationBar" rule-set to style the UINavigationBar.