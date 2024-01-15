[https://www.joshwcomeau.com/css/custom-css-reset/](https://www.joshwcomeau.com/css/custom-css-reset/)

Posted: [Josh W. Comeau](https://www.joshwcomeau.com/) | 2023.9.18

Whenever I start a new project, the first order of business is to sand down some of the rough edges in the CSS language. I do this with a functional set of custom baseline styles.

For a long time, I used Eric Meyer's famous [CSS Reset](https://meyerweb.com/eric/tools/css/reset). It's a solid chunk of CSS, but it's a bit long in the tooth at this point; it hasn't been updated in more than a decade, and a lot has changed since then!

Recently, I've been using my own custom CSS reset. It includes all of the little tricks I've discovered to improve both the user experience and the CSS authoring experience.

Like other CSS resets, it's unopinionated when it comes to design / cosmetics. You can use this reset for any project, no matter the aesthetic you're going for.

In this tutorial, we'll go on a tour of my custom CSS reset. We'll dig into each rule, and you'll learn what it does and why you might want to use it!

# The CSS Reset

Without further ado, here it is:

```css
/* 1. Use a more-intuitive box-sizing model. */
*, *::before, *::after {
  box-sizing: border-box;
}

/* 2. Remove default margin */
* {
  margin: 0;
}

/* Typographic tweaks!
   3. Add accessible line-height
   4. Improve text rendering
*/
body {
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

/* 5. Improve media defaults */
img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

/* 6. Remove built-in form typography styles */
input, button, textarea, select {
  font: inherit;
}

/* 7. Avoid text overflows */
p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}

/* 8. Create a root stacking context */
#root, #__next {
  isolation: isolate;
}
```

It's relatively short, but there's a lot of stuff packed into this small stylesheet. Let's get into it!

> ## A pedantic note
> 
> Historically, the main goal of a CSS reset has been to ensure consistency between browsers, and to undo all default styles, creating a blank slate. My CSS reset doesn't really do either of these things.
> 
> These days, browsers don't have massive discrepancies when it comes to layout or spacing. By and large, browsers implement the CSS specification faithfully, and things behave as you'd expect. So it isn't as necessary anymore.
> 
> I also don't believe it's necessary to strip away all of the browser defaults. I probably do want <em> tags to set font-style: italic, for example! I can always make different design decisions in the individual project styles, but I see no point in stripping away common-sense defaults.
> 
> My CSS reset may not fit the classical definition of a “CSS reset”, but I'm taking that creative liberty.

Our `.box` element has `width: 100%`. Because its parent is `200px` wide, that `100%` will resolve to `200px`.

But where does it apply that `200px` width? By default, it will apply that size to the content box.

If you're not familiar, the “content box” is the rectangle in the box model that actually holds the content, inside the border and the padding:

The `width: 100%` declaration will set the `.box`'s `content-box` to `200px`. The padding will add an extra `40px` (`20px` on each side). The border adds a final `4px` (`2px` on each side). When we do the math, the visible pink rectangle will be `244px` wide.

When we try and cram a `244px` box into a `200px`-wide parent, it overflows:

This behavior is weird, right? Fortunately, we can change it, by setting the following rule:

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

With this rule applied, percentages will resolve based on the `border-box`. In the example above, our pink box would be `200px`, and the inner `content-box` would shrink down to 156px (200px - 40px - 4px).

This is a must-have rule, in my opinion. It makes CSS significantly nicer to work with.

We apply it to all elements and pseudo-elements using the wildcard selector (*). Contrary to popular belief, this is [not bad for performance](https://www.paulirish.com/2012/box-sizing-border-box-ftw/).

## Inheriting box-sizing

I've seen some recommendations online to do this instead:

```css
html {
  box-sizing: border-box;
}
*, *:before, *:after {
  box-sizing: inherit;
}
```

This can be a helpful strategy if you're trying to migrate a large pre-existing project to use border-box. It isn't necessary if you're starting a brand new project from scratch. To keep things simple, I've omitted it from my CSS reset.

Expand to see an example of when this might be helpful.

First, we can create a "legacy" selector that will flip the box-sizing to content-box, the default value for the box-sizing property:

```css
.legacy {
  box-sizing: content-box;
}
```

Then, whenever we have a slice of our app that hasn't been migrated to use border-box, we can slap the class on:

```html
<body>
  <header class="legacy">
    <nav>
      <!-- Legacy stuff here -->
    </nav>
  </header>
  <main>
    <section>
      <!-- Modern stuff here -->
    </section>
    <aside class="legacy">
      <!-- Legacy stuff here -->
    </aside>
  </main>
</body>
```

Why does this work? Well, let's think about how the elements in this snippet are evaluated.

`<header>` is given the legacy class, so it uses `box-sizing: content-box`.

Its child, `<nav>`, has `box-sizing: inherit`. Because its parent is set to content-box, nav will be set to content-box as well.

The `<main>` tag doesn't have the legacy class, and so it inherits from its parent, `<body>`. `<body>` inherits from `<html>`. And `<html>` is set to `border-box`.

Essentially, every element will now figure out its box-sizing behavior from its parent. If it has an ancestor that sets the legacy class, it'll be content-box. Otherwise, it'll ultimately inherit from the html tag, and use border-box.

# 2. Remove default margin

```css
* {
  margin: 0;
}
```

Browsers make common-sense assumptions around margin. For example, an h1 will include more margin by default than a paragraph.

These assumptions are reasonable within the context of a word-processing document, but they might not be accurate for a modern web application.

Margin is a [tricky devil](https://www.joshwcomeau.com/css/rules-of-margin-collapse/), and more often than not, I find myself wishing elements didn't have any by default. So I've decided to remove it all. 🔥

If/when I do want to add some margin to specific tags, I can do so in my custom project styles. The wildcard selector (*) has extremely low specificity, so it'll be easy to override this rule.

# 3. Tweaking line-height

```css
body {
  line-height: 1.5;
}
```

`line-height` controls the vertical spacing between each line of text in a paragraph. The default value varies between browsers, but it tends to be around 1.2.

This unitless number is a ratio based on the font size. It functions just like the em unit. With a `line-height` of 1.2, each line will be 20% larger than the element's font size.

Here's the problem: for those who are dyslexic, these lines are packed too closely together, making it harder to read. The WCAG criteria states that [line-height should be at least 1.5](https://www.w3.org/WAI/WCAG21/Understanding/text-spacing.html).

Now, this number does tend to produce quite-large lines on headings and other elements with large type:

You may wish to override this value on headings. My understanding is that the WCAG criteria is meant for "body" text, not headings.

## Smarter line-heights with “calc”

I've been experimenting with an alternative way to manage line-heights. Here it is:

```css
* {
  line-height: calc(1em + 0.5rem);
}
```

This is a pretty advanced little snippet, and it's beyond the scope of this blog post, but here's a quick explanation.

Instead of calculating the line height by multiplying the font-size with a number like 1.5, this alternative uses the font-size as a base, and adds a fixed amount of space to each line.

For body text like paragraphs, this declaration has no effect; either way, each line will resolve to `24px` (assuming a default browser font size).

On larger text, though, this declaration produces tighter lines.

You can play with this idea here:

Proceed with caution. I'm still in the process of experimenting with this one.

One downside is that we have to set it on all elements with * instead of applying it to the body. This is because the em unit doesn't inherit well; it won't recalculate the value of 1em for every element.

On this blog, for example, it broke my code playgrounds, because the third-party code assumed that `line-height` was inheritable, as it usually is.

For more information on this technique, check out this awesome blog post by Jesús Ricarte: [Using calc to figure out optimal line-height](https://kittygiraudel.com/2020/05/18/using-calc-to-figure-out-optimal-line-height/).

# 4. Font smoothing

```css
body {
  -webkit-font-smoothing: antialiased;
}
```

Alright, so this one is a bit controversial.

On MacOS computers, the browser will use “subpixel antialiasing” by default. This is a technique that aims to make text easier to read, by leveraging the R/G/B lights within each pixel.

In the past, this was seen as an accessibility win, because it improved text contrast. You may have read a popular blog post, [Stop “Fixing” Font Smoothing](https://usabilitypost.com/2012/11/05/stop-fixing-font-smoothing/), that advocates against switching to “antialiased”.

Here's the problem: that article was written in 2012, before the era of high-DPI “retina” displays. Today's pixels are much smaller, invisible to the naked eye.

The physical arrangement of pixel LEDs has changed as well. If you look at a modern monitor under a microscope, you won't see an orderly grid of R/G/B lines anymore.

In MacOS Mojave, released in 2018, **Apple disabled subpixel antialiasing across the operating system**. I'm guessing they realized that it was doing more harm than good on modern hardware.

Confusingly, MacOS browsers like Chrome and Safari still use subpixel antialiasing by default. We need to explicitly turn it off, by setting `-webkit-font-smoothing` to `antialiased`.

Here's the difference:

MacOS is the only operating system to use `subpixel-antialiasing`, and so this rule has no effect on Windows, Linux, or mobile devices. If you're on a MacOS computer, you can experiment with a live render:

# 5. Sensible media defaults

```
img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}
```

So here's a weird thing: images are considered "inline" elements. This implies that they should be used in the middle of paragraphs, like `<em>` or `<strong>`.

This doesn't jive with how I use images most of the time. Typically, I treat images the same way I treat paragraphs or headers or sidebars; they're layout elements.

If we try to use an inline element in our layout, though, weird things happen. If you've ever had a mysterious 4px gap that wasn't margin or padding or border, it was probably the “inline magic space” that browsers add with line-height.

By setting `display: block` on all images by default, we sidestep a whole category of funky issues.

I also set `max-width: 100%`. This is done to keep large images from overflowing, if they're placed in a container that isn't wide enough to contain them.

Most block-level elements will automatically grow/shrink to fit their parent, but media elements like `<img>` are special: they're known as replaced elements, and they don't follow the same rules.

If an image has a "native" size of 800×600, the <img> element will also be 800px wide, even if we plop it into a 500px-wide parent.

This rule will prevent that image from growing beyond its container, which feels like much more sensible default behavior to me.

# 6. Inherit fonts for form controls

```css
input, button, textarea, select {
  font: inherit;
}
```

Here's another weird thing: by default, buttons and inputs don't inherit typographical styles from their parents. Instead, they have their own weird styles.

For example, `<textarea>` will use the system-default monospace font. Text inputs will use the system-default sans-serif font. And both will choose a microscopically-small font size (13.333px in Chrome).

As you might imagine, it's very hard to read 13px text on a mobile device. When we focus an input with a small font size, the browser will automatically zoom in, so that the text is easier to read.

Unfortunately, this is not a good experience:

If we want to avoid this auto-zoom behavior, the inputs need to have a font-size of at least 1rem / 16px. Here's one way to address the issue:

```css
input, button, textarea, select {
  font-size: 1rem;
}
```

This fixes the auto-zoom issue, but it's a band-aid. Let's address the root cause instead: form inputs shouldn't have their own typographical styles!

```css
input, button, textarea, select {
  font: inherit;
}
```

`font` is a rarely-used shorthand that sets a bunch of font-related properties, like `font-size`, `font-weight`, and `font-family`. By setting it to inherit, we instruct these elements to match the typography in their surrounding environment.

As long as we don't choose an obnoxiously small font size for our body text, this solves all of our issues at once. 🎉

# 7. Word wrapping

```css
p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}
```

In CSS, text will automatically line-wrap if there isn't enough space to fit all of the characters on a single line.

By default, the algorithm will look for “soft wrap” opportunities; these are the characters that the algorithm can split on. In English, the only soft wrap opportunities are whitespace and hyphens, but this varies from language to language.

If a line doesn't have any soft wrap opportunities, and it doesn't fit, it will cause the text to overflow:

This can cause some annoying layout issues. Here, it adds a horizontal scrollbar. In other situations, it might cause text to overlap other elements, or slip behind an image/video.

The overflow-wrap property lets us tweak the line-wrapping algorithm, and give it permission to use hard wraps when no soft wrap opportunities can be found:

Neither solution is perfect, but at least hard wrapping won't mess with the layout!

Thanks to Sophie Alpert for [suggesting a similar rule](https://twitter.com/sophiebits/status/1462921205359386628)! She suggests applying it to all elements, which is probably a good idea, but not something I've personally tested.

You can also try adding the `hyphens` property:

```css
p {
  overflow-wrap: break-word;
  hyphens: auto;
}
```

`hyphens: auto` uses hyphens (in languages that support them) to indicate hard wraps. It also makes hard wraps much more common.

It can be worthwhile if you have very-narrow columns of text, but it can also be a bit distracting. I chose not to include it in the reset, but it's worth experimenting with!

# 8. Root stacking context

```css
#root, #__next {
  isolation: isolate;
}
```

This last one is optional. It's generally only needed if you use a JS framework like React.

As we saw in [“What The Heck, z-index??”](https://www.joshwcomeau.com/css/stacking-contexts/), the `isolation` property allows us to create a new stacking context without needing to set a `z-index`.

This is beneficial since it allows us to guarantee that certain high-priority elements (modals, dropdowns, tooltips) will always show up above the other elements in our application. No weird stacking context bugs, no z-index arms race.

You should tweak the selector to match your framework. We want to select the top-level element that your application is rendered within. For example, create-react-app uses a `<div id="root">`, so the correct selector is `#root`.

# Our finished product

Here's the CSS reset again, in a condensed copy-friendly format:

```css
/*
  Josh's Custom CSS Reset
  https://www.joshwcomeau.com/css/custom-css-reset/
*/
*, *::before, *::after {
  box-sizing: border-box;
}
* {
  margin: 0;
}
body {
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}
img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}
input, button, textarea, select {
  font: inherit;
}
p, h1, h2, h3, h4, h5, h6 {
  overflow-wrap: break-word;
}
#root, #__next {
  isolation: isolate;
}
```

Feel free to copy/paste this into your own projects! It's released without any restrictions, into the public domain (though if you wanted to keep the link to this blog post, I'd appreciate it!).

I chose not to release this CSS reset as an NPM package because I feel like _**you should own your reset**_. Bring this into your project, and tweak it over time as you learn new things or discover new tricks. You can always make your own NPM package to facilitate reuse across your projects, if you want. Just keep in mind: **you own this code, and it should grow along with you**.

Thanks to Andy Bell for sharing his [Modern CSS Reset](https://piccalil.li/blog/a-modern-css-reset/). It helped tune some of my thinking, and inspired this blog post!

# Going deeper

My CSS reset is quite short (only 11 declarations!), and yet I've managed to spend an entire blog post talking about them. And honestly, there's _so much more_ I want to say! We only scratched the surface in a bunch of places.

CSS is a deceptively complex language. Unless you pop the hood and learn what's _really_ going on under there, the language will always feel a bit unpredictable and inconsistent. When your mental model is incomplete, you're bound to run into some problems.

If you take a bit of time to learn how the language _really_ works, though, everything becomes so much more intuitive and predictable. I love writing CSS these days!

For the past year and a half, I've been focused on helping JS developers change their relationship with CSS. I recently launched a comprehensive, interactive online course called [CSS for JavaScript Developers](https://css-for-js.dev/).

If you wish you were one of those people who liked/understood CSS, I made this course specifically for you! You can learn all about it on the course homepage:
[https://css-for-js.dev/](https://css-for-js.dev/)

# Changelog

June 2023 — I removed the `height: 100%` from html and body. This rule was added to make it possible to use percentage-based heights within the application. Now that [dynamic viewport units](https://web.dev/viewport-units/) are well-supported, however, this hacky fix is no longer required.

