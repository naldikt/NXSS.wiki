# Comments

Comments starts with "/\*" and ends with "\*/"

```css

/* Here is comment. */

/* It can span multiple 
lines too. */

RuleSet {
   key : /* or in-line */ value;
}

```

# Class (NXSS-class)

Rule sets which start with a period (.)

```css

.MyAwesomeClassName {
  background-color: red;
}

```

# Element  (UIKit-class)

Rule sets to be applied to all UIKit base classes.  See Supported Declarations for supported elements.

```css

/* To be applied to all UIViews. */
UIView {
  background-color: red;
}

/* To be applied to all UILabels. */
UILabel {
  font-color: blue;
}

```

# Mixin / Import

Mixins are functions which can take arguments. To use them, call the function name using "@import" statement.

```css

@mixin RoundedButton($radius) {
  corner-radius: $radius;
}

.BlueButton {
  @import RoundedButton(2);
}

```

# Extend

You can extend Classes and Elements. This is similar concept to inheritance in OOP.

Nothing stopping you to extend multiple classes/elements as you wish, even mix it with imports.

```css

.BaseClass {
  background-color:blue;
}

.ChildClass {
  @extend .BaseClass;
}

UIView {
  /* Element extends from a Class */
  @extend .BaseClass;   
}

.MyView {
  /* Class extends from an Element */
  @extend UIView; 
}

@mixin foo() {

}

.RedView {
  background-color:red;
}

.ComplicatedView {
  @extend UIView;
  @extend .RedView;
  @import foo();
}

```

# Import

Import other files. You just need to specify the file name (without extension) in the same bundle.  

Nothing stopping you to import many files.

```css

/* FileB.nxss */

.BackButton {
  background-color:red;
}

```

```css
/* FileA.nxss */

@import FileB;  /* This file now contains .BackButton */

```

# Control State

NXSS has the ability to specify different styles for different UIControlState (e.g. for UIButton).  You will need to add a colon followed by the state name.  Valid values are :normal,  :highlighted,  :selected,  :disabled. Note that ":normal" is the same as specifying nothing at all.

On the UIKit element (e.g. UIButton), all you need is just to assign the nxss class name to the instance. NXSS detects the state changes and applies the style accordingly.

```css

.home-button-heart:normal {
  /* this could also be defined as just ".home-button-heart" */
  @include icon-heart();
}

.home-button-heart:selected {
  @include icon-heart-filled();
}
```


# Assignment

Similar to NUI, you can specify the rule sets to use two different ways:
- In xib, goto the view's "User Defined Runtime Attributes", and specify "nxssClass" (String) with the class name.  Note that when specifying nxssClass assignment you just need to put in the name without the period in the front.
- In-line, by assigning view.nxssClass = "className"
