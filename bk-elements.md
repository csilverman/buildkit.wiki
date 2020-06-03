bk-elements gives you access to a set of classes that allow you to:

* specify various widths for elements, ranging from small images to elements that break out of a container
* position elements on the left or right, or outdent them

This page needs more work.


## Default classes

* `$bke--default-padding` - _em value_. This determines the padding around narrow-width figures. 1em by default.
* `$bke--fullsize-selector` - _string_. Write as `'.size-full'`, or whatever. May be necessary to boost the specificity for wide-width figures. Essentially, WordPress's default image sizes don't include anything beyond "full", and I'm using "full" here as 100%. So a figure with a `width-wide` class applied to it (a class created by BKE) already has a `size-full` class applied to it (one of WP's default image classes) and that `size-full` width overrides any widths that would be applied by adding a `width-wide` class to a figure that already has `size-full` applied to it. In that situation, the only way to have the wider width apply—other than `!important`, which I try to avoid when possible—is to boost the specificity by having every wide class have the `size-full` selector tacked onto it. I'd say the idea situation would be to add additional sizes in the WP editor, so the `width-wide` classes are applied by the editor itself without `size-full`, but that involves hacking outside the bounds of CSS. This is basically a switch for boosting the specificity without having to touch WP.