Problems
----

Back when NUI was the law of the land we had a string of issues:

* NUI didn't have much refactoring ability, resulting to copy-pasting style-declarations all over the file.
 
* No style-master resulted to not having conventions and no one enforced the class-name to be functional instead of view-specific. Design kept changing specifications and not wanting to commit to agreed conventions. We ended up creating a new class name for a font with only a 1 size difference due to ever changing requirements.

* One huge theme file (~2000 lines), difficult to find anything. No one will spend time reading 2000 lines of style. We're left with view-specific class name such as "playlist-save-button" or "profile-bg-view"; which possibly is not a bad thing if properly refactored but that wasn't the case. Each class is a duplication of an existing class due to lack of reusability.

* Since we're using TTF as icons, NUI didn't have such support. We ended up styling images in the code instead of in style file.

Solution
----

NXSS is designed to remedy these issues and take team habits into account by incorporating solutions from SASS.

NXSS has:

* Mixins: similar to functions in programming. We can define a rule-set with parameters. No more copy-pasting. Mixins can also include other mixins.

* @import-file: ability which allows us to break down declarations into individual files. We can now define fonts in fonts.nxss, colors in colors.nxss, and others.  Then the theme file can just include those and the rest of the file will have access to the declarations. 

* "Local" style: since the team likes to name class files according to the view, we can now do this without bloating the theme file.  The idea is to come up with one-style-file-per-xib convention.  Say you have "Home.xib", then we'll have "Home.nxss". Combined with [naming convention](https://github.com/naldikt/NXSS/wiki/Style-Guide:-Declaration-naming-convention), we can map each view to each class, and have that class includes a mixin declared in the theme file.

i.e.

```css
.home-view-background {
  @include color-view-background();   /* color-view-background is declared in theme file. */
}
```

Note that nothing stopping you to declare a class "color-view-background" in theme file (instead of a mixin) and use it directly on the view.

* "string" property in UIImageView / UIButton:  This is specifically designed to load the views with specific string. You can now declare ttf-icon in NXSS.


Check out [NapsterX Style Guide](https://github.com/naldikt/NXSS/wiki/Style-Guide:-NapsterX) to see how we utilize and solve these issues.

