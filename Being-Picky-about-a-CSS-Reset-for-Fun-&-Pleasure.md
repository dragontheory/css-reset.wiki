[https://chriscoyier.net/2023/10/03/being-picky-about-a-css-reset-for-fun-pleasure/](https://chriscoyier.net/2023/10/03/being-picky-about-a-css-reset-for-fun-pleasure/)

[CHRIS COYIER](https://chriscoyier.net/)<br />
OCTOBER 3, 2023

Just days before [Andy revamped his (more) Modern CSS Reset](https://andy-bell.co.uk/a-more-modern-css-reset/), [Dave and I were line-by-lining it](https://shoptalkshow.com/582/#t=43:01) on ShopTalk Show. Mouthblogging is fun and all, but so is Writemouthblogging, known colloquially as “blogging”.

Allow me to do it again with my fingers on this new version.

> _Obviously this is all subjective and you can and should do whatever you want with your life._

---

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

You gotta do it. This is one of the things that makes me wish we could do a CSS version of `"use strict";` at the top to opt into a version of CSS with all the [mistakes](https://wiki.csswg.org/ideas/mistakes) fixed. The pseudos make that selector so ugly, don’t they? Ughghk. Since setting `width` and `height` is getting rarer in a world of flexbox and grid anyway (which is what `box-sizing` “fixes”), and the pseudo usage rarer still, it makes me want to start omitting this entirely, but every time I try it, I regret it, and put it back.

This was a popular alternative for a minute, I think credit to Jon Neal for thinking it through:

```css
html {
  box-sizing: border-box;
}
*, *:before, *:after {
  box-sizing: inherit;
}
```

The idea is that on any given element you could set a _**different**_ `box-sizing` value and it would change it not only for that DOM node but all its descendants, which is maybe what you want. But it didn’t seem to catch on, probably because it’s _**so**_ niche. I also don’t like looking at the slightly incorrect single colons, even though they will work fine forever.

---

```css
html {
  -moz-text-size-adjust: none;
  -webkit-text-size-adjust: none;
  text-size-adjust: none;
}
```

This makes it so iPhones don’t dork up the font size in landscape mode, [as Kilian documented](https://kilianvalkhof.com/2022/css-html/your-css-reset-needs-text-size-adjust-probably/). Dumb. Apple should ditch that behavior. But for now, _**fine**_.

---

```css
body, h1, h2, h3, h4, p,
figure, blockquote, dl, dd {
  margin: 0;
}
```

I like the idea of nuking margins. Definitely on the `body`. That one is extra annoying. `8px` lol go to bed. Why? [why.](https://www.miriamsuzanne.com/2022/07/04/body-margin-8px/#:~:text=All%20browsers%20add%20an%208px,own%20'user%20agent'%20styles.) But I get it. We can’t have text touching the edge of the browser window that would be worse. I think `1rem` would be a heck of a lot nicer, if not some exotic `max()` calculation with viewport units so large screens get more than small screens. But you can’t just _**change things**_ on the web, lest it descent into chaos (cats/dogs/living together/etc).

I’d probably be a little more comprehensive here though. The list sisters ol and ul for sure, and pre, just to pick one more. And clearly Andy hates h5 and h6 👀. _**personally**_.

---

```css
ul[role='list'],
ol[role='list'] {
  list-style: none;
}
```


This was a head-scratcher to me, but Andy explains it’s to make sure Safari doesn’t wipe out the correct accessible role:

> … to make sure that a role is added, I remove the list styling by default for it as a little reward.

lol that is so weird that now I like it again. It reminds me of those selectors [like Adrian likes](https://adrianroselli.com/2020/11/under-engineered-responsive-tables.html#CSS) where you are only awarded the correct styles if you use all the correct attributes…

… like this beauty.

```css
[role="region"][aria-labelledby][tabindex] {
  overflow: auto;
}

[role="region"][aria-labelledby][tabindex]:focus {
  outline: .1em solid rgba(0,0,0,.1);
}
```

A more sober me might do something like this instead:

```css
ul[class],
ol[class] {
  margin: 0;
  padding: 0;
  list-style: none;
}
```

… where I’m like: hey if you’re adding a class to this list, you’re probably doing something fancy to it, so boot it back to normal town first.

Maybe we need “JavaScript resets”? Like if we’re worried about roles getting wiped out, let’s force the issue.

```js
document
  .querySelectorAll("ul, ol")
  .forEach(list => list.setAttribute("role", "list"));
```

I can foresee no problems with that — ship it.

---

```css
body {
  min-height: 100vh;
  line-height: 1.5;
}
```

First of all I’d smash that `line-height` on the `html` element instead, mostly because I think that high-level “inherit me!!” typography stuff should happen there. The `r` in `rem` means “root” and only responds to changes in size there. Likewise there is new units like `rlh` that mean “root line height” and it makes sense to me to just use the root in case we want to use that value.

Every part of me wants to use `dvh` instead of `vh` on that `min-height` because when browser chrome and crap comes up it makes sense to me that that size shrinks to the new area. But apparently it [can be a performance issue](https://ishadeed.com/article/new-viewport-units/#:~:text=Be%20careful%20with%20the%20dvh,is%20scrolling%20up%20or%20down.) (??) so maybe not. Would like to see some testing there. Although I might just need to adjust my thinking and [embrace the svh](https://mastodon.social/@simevidas/111088262361593466).

---

```css
h1, h2, h3, h4,
button, input, label {
  line-height: 1.1;
}
```

Heck yeah, if you’re going to go with that luxuriously tall `line-height` for the page, you gotta suck it back down for headers. Except `h5` and `h6` who can apparently suck it. Makes sense on the inputs too, I’ve never seen that in a reset before and I like it.

---

```css
h1, h2,
h3, h4 {
  text-wrap: balance;
}
```

Hell yeah. This makes me think we should also be putting `text-wrap: pretty;` on all the Small But Long Text elements like `p`, `li`, `.intro-text`, `dd`, and whatnot. But that makes me feel like that’s maybe over-reaching? Doesn’t it bail out on elements over 4 lines or something anyway?

---

```css
a:not([class]) {
  text-decoration-skip-ink: auto;
  color: currentColor;
}
```

`auto` is already the default on `text-decoration-skip-ink` so I’m not sure how useful that is. I _**kinda**_ like the `currentColor` idea, but it means you _**really**_ need to keep the underlines then or have some other really obvious link style. “Links are supposed to be blue” and all that.

---

```css
input,
button,
textarea,
select {
  font: inherit;
}
```

Love it. I like that that even works on select now, I could have sworn it didn’t. I wonder if we should add `selectmenu` now too? Isn’t that getting close? I bet it would even cascade down into the `option`s then, maybe?

```css
textarea:not([rows]) {
  min-height: 10em;
}
```

Fair. A rare case I like the `em` instead of `rem`. My optimistically chuck on `form-sizing: normal;` also.

---

```css
:target {
  scroll-margin-block: 5ex;
}
```

Like it. Browsers butt targets too high. The `ex` unit is showing off a little lol. I vote for `1rlh`.

---

### 5 Responses to “Being Picky About A CSS Reset for Fun & Pleasure”

[KEV BONETT](http://basher.biz/) 10/04/2023 AT 12:25 AM

> ```css
> a:not([class]) {
> text-decoration-skip-ink: auto;
> color: currentColor;
> }
> ```
>
> I also leave out `text-decoration-skip-ink` as it’s the default.<br />
And I use `inherit` rather than `currentColor`. Can’t fathom what the difference is, if any.
>
> ```css 
> input,
> button,
> textarea,
> select {
> font: inherit;
> }
> ```
>
> I’ve added datalist to this, as per [Adrian Roselli’s suggestion](https://adrianroselli.com/2023/06/under-engineered-comboboxen.html#Styling).

---

ADAM OVERSTREET 10/11/2023 at 12:50 PM

> Chris Coyier,
> 1) What are your thoughts about adding fluid images to the css reset?
[https://css-tricks.com/barebones-css-for-fluid-images/](https://css-tricks.com/barebones-css-for-fluid-images/)
> 
> 2) And what about adding this to the css reset for accessibility?
> 
> ```css
> /* Remove all animations and transitions for people that prefer not to see them */
> @media (prefers-reduced-motion: reduce) {
>   *,
>   *::before,
>   *::after {
>     animation-duration: 0.01ms !important;
>     animation-iteration-count: 1 !important;
>     transition-duration: 0.01ms !important;
>     scroll-behavior: auto !important;
>   }
> 
>   html {
>     scroll-behavior: initial;
>   }
> }
> ```
> [CHRIS COYIER](https://chriscoyier.net/) 10/11/2023 at 2:08 PM
> >
> > I think they are both fine ideas for a reset.

---

DOUG[11/02/2023 AT 9:20 AM](https://chriscoyier.net/2023/10/03/being-picky-about-a-css-reset-for-fun-pleasure/#comment-54688)

> Why set `line-height`s at `1.1`? Why not `1.0` or `1.25`? Assuming a `16px` base size, `1.25` gives the non-headings a `20px` line height. `1.1` pretty much makes vertical rhythm impossible with sub-pixel values.
> 
> [CHRIS COYIER](https://chriscoyier.net/) 11/02/2023 at 10:13 AM
> >
> > Do it! Seems smart.

