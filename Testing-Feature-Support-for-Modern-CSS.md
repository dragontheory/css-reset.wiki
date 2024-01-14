Posted on: May 1, 2023<br />
Written by [Stephanie Eckles](https://front-end.social/@5t3ph)

> This is episode #31 in a series examining modern CSS solutions to problems Stephanie Eckles has been solving over the last 15+ years as a front-end dev.

The pace of the CSS language can be challenging to keep up with! Browsers release features and fixes monthly, and the CSS Working Group is constantly working on specifications. So, how do you know using a new feature is "safe" to use? And what are the considerations around making that choice?

## Finding Out About New CSS Features

Here is a list of ways you can find out about new and upcoming CSS features:

* following the developer relations folks from various browser makers, like [Una Kravets](https://twitter.com/Una) and [Jen Simmons](https://front-end.social/@jensimmons)
* reviewing and starring issues you're interested in being added to CSS in [the public GitHub](https://github.com/w3c/csswg-drafts)
* subscribe to the CSS Working Group (CSSWG) blog feed
* check the release notes and feature blogs from browser engines
  * [Webkit](https://webkit.org/) (Safari)
  * [Firefox](https://www.mozilla.org/en-US/firefox/releases/)
  * [Chrome](https://developer.chrome.com/blog/)
* consume materials from publications and individuals who focus a lot on CSS
  * [CSS IRL](https://css-irl.info/) by Michelle Barker
  * [Miriam Suzanne](https://www.miriamsuzanne.com/)
  * [Bramus Van Damme](https://www.bram.us/)
  * [Chen Hui Jing](https://chenhuijing.com/)
  * [Andy Bell](https://piccalil.li/)
  * [Kevin Powell](https://www.kevinpowell.co/)
* subscribe to newsletters
  * [Frontend Focus](https://frontendfoc.us/)
  * [CSS Layout News](https://csslayout.news/)
  * [The CodePen Spark](https://codepen.io/spark)
  * [Smashing Magazine Newsletter](https://www.smashingmagazine.com/the-smashing-newsletter/)
  * [CSS Weekly](https://css-weekly.com/)

Additionally, browser makers have started an annual effort to improve the interoperability of the web, which means striving to make features work consistently cross-browser. You can review the list and progress on those efforts on the [Interop Dashboard](https://wpt.fyi/interop-2023).

As you absorb all that's possible in CSS now, remember: it's not about learning everything right now; it's about being aware of what's possible to help you develop a solution when needed!

## Testing for CSS

Testing for CSS support - also called "feature detection" - can be done directly in your stylesheets using `@supports`.

This at-rule allows testing:

* properties
* values
* selectors

Within `@supports`, the test condition will return positive if the browser understands the property and the value.

```CSS
@supports (accent-color: red) {
  /* styles when accent-color is supported */
}
```

You can also test for selectors such as `:is()`, `:where()`, `:focus-visible`, and more. When using the `selector` condition with a function like `:is()`, a value must also be provided to the selector.

```css
@supports selector(:is(a)) {
  /* styles when :is() is supported */
}
```

Like media queries, you can combine tests with `and` as well as `or`, and negate tests with `not`.

```css
@supports (leading-trim: both) or (text-box-trim: both) {
  /* Styles when either property is supported */
}

@supports (transform: scale(1)) and (scroll-timeline-name: a) {
  /* Styles when both properties are supported */
}

@supports not selector(:focus-visible) {
  /* Styles when :focus-visible is not supported */
}
```



