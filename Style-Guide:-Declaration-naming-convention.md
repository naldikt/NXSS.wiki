Declaration naming convention as of Feb 2016:  "_domainName_-_kind_-_purpose_"

* DomainName: Usually the name of the xib, but can be anything to indicate that the style corresponds to the view/xib in context.
*  Kind:  The kind of the view it's going to be attached to i.e.  If it's a button, then the kind is button.
*  Purpose:  To give additional context to the className, if applicable.
*  If you need to put space, you can achieve that with camel-casing. All we ask is that you only have _at most_ 2 dashes to separate the DomainName from Kind from Purpose. Note that global declarations may only have 2 components, such as "color-black" or "font-primary" and that's fine.

Example:
*  home-view-bg
*  home-button-submit
*  playlist-icon-edit
*  profile-imageView-avatar
*  profile-imageView-coverImage

Global declaration example:
*  color-navigationbar-white
*  color-view-background
*  icon-settings
* color-badge