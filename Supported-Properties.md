Here is the list of supported properties.  If what you're looking for is not here, then it doesn't exist and we'll need to support it.

IF you can't get it to work, please contact Naldi. There's a good chance it's because the update hasn't made it to develop yet.

Special Instructions
----

#### Fonts
There are 3 properties related to fonts:  *font-family, font-style, font-size*.  In General you must specify *font-family* for NXSS to work with and the rest can be inferred from current font. Exception may apply for some UIKit classes (e.g. UINavigationBar) where we could not infer at all; if so it'll be mentioned in Properties section below. Internally NXSS combines *font-family* and *font-style* together into one string and asks iOS to return the UIFont associated with the string. This is intentional as to allow better refactoring on your style guide in case you have situation where the only difference between fonts is the style.  
e.g. You can do this:

Example 1
```css
$fontFamily: Helvetica
.small-font {
  font-family: $fontFamily;
}
.big-font {
  font-family: $fontFamily;
  font-style: Bold
}
```

Example 2
```css
.big-font {
  font-family: Helvetica-Bold;
}
.big-font-alt {
  font-family: Helvetica;
  font-style: Bold;
}
```

Properties
----

#### UIView

* background-color *(Color) or (GradientColor)*
* border-color *(Color)*
* border-width *(Number)*
* corner-radius *(Number) or circle*

#### UILabel

* font-family *(FontFamilyString)*
* font-style *(FontSizeString)*
* font-size *(Number)*
* color *(Color)* - Text Color
* string *(String)* - Intended for image string.

#### UIButton
 
* font-family *(FontFamilyString)*
* font-style *(FontSizeString)*
* font-size *(Number)*
* color *(Color)* - Text Color
* string *(String)* - Intended for image string.

#### UINavigationBar

* bar-tint-color *(Color)* - Color of the navigation bar and status bar.
* tint-color *(Color)* - Color of bar items.
* font-family *(FontFamilyString)*
* font-style *(FontSizeString)*
* font-size *(Number)* - Required.
* bar-style *(BarStyle)*
* color *(Color)* - Text Color
* translucent *(Boolean)*
* background-image *(Image)* - For Default metric.
* shadown-image *(Image)*

#### UINavigationItem

Same as UINavigationBar. For how to use this, see [NXSSNavigationController](https://github.com/naldikt/NXSS/wiki/NXSSNavigationController).

#### UIViewController

* preferred-status-bar-style *(PreferredStatusBarStyle)* - See [more](https://github.com/naldikt/NXSS/wiki/UIViewController.preferredStatusBarStyle)

Values
----

* **Color** - A color, can be rgb/a, hex, UIColor.
   * Sample:  rgba(255,255,255,1)
   * Sample:  #A43211 
   * Sample:  cyan
* **GradientColor** - only supports linear-gradient to-bottom and to-right. At least requires 2 colors, can theoretically take in unlimited numbers.
   * Top to Bottom linear gradient e.g. linear-gradient( to bottom , #AB1212 , cyan , grey, yellow )
   * Left to Right linear gradient e.g. linear-gradient( to right , rgba(255,255,255,1) , $somePredefinedColorVariable )
   * Top Left to Bottom Right e.g. linear-gradient( to bottom right , ... )
   * Top Right to Bottom Left e.g. linear-gradient( to bottom left , ... )
* **FontFamilyString** - Camel-cased base font name e.g. Helvetica, AmericanTypewriter, AvenirNext, Bakersville.
* **FontSizeString** - This is the part that comes after hypen in a font name e.g. Italic, Bold.
* **Number** - A number, can be Int or Float.
* **Hex** - The compacted hex string
* **BarStyle** - UIStatusBarStyle. Valid values are either (case insensitive):  Default or Black or BlackTranslucent
* **Image** - Specify the image to load.
   * The string of the image name on your project
   * Specify underscore "_" to load empty image
* **PreferredStatusBarStyle** - Specify the value for UIStatusBarStyle i.e. either  Default or LightContent
