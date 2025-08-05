In order to make to make web pages more easily navigable, it's important to use the features to help navigating more quickly.

## Skip links

Keyboard users often have access to a skip link at the start of a page.
This is usually implemented as a hidden `<button>` or `<a>` element that only because visible once it receives focus.
This is not strictly necessary if the page contains no repetitive content (e.g. a header with navigation links that is common across all pages).
Upon clicking the button/link, the user should be moved to the main content of the page.
When the user tabs further they should continue tabbing through the main content.

## Landmarks

The screen reader allows the user to navigate quickly through the most important parts of the page.

### Most important: main, banner, contentinfo, nav

#### `<header>` - banner

The `<header>` element creates a `banner` landmark. This should usually be at the top of the page, and contain repeated content across pages, or content that is not relevant to the main content.

Things often contained within a `<header>`:

- The website brand logo
- The main site navigation
- Login / logout controls, or account controls
- search bar

#### `<footer>` - contentinfo

The `<footer>` element creates a `contentinfo` landmark.
This generally appears at the bottom of the page and contains information or links about the site or its owners.

Things often contained with a `<footer>`:

- external / social media links
- legal disclaimers
- data protection information 

#### `<main>` - main

This should usually be the biggest content on a given page, appearing between the header and footer.
It should not contain any repeated information.

Note that the above three landmarks (main, banner and contentinfo) should be unique with a sectioning root. i.e. there should not be two headers at the base of a page.

#### `<nav>` - navigation

A `<nav>` element provides a `navigation` landmark that tells the user this contains a collection of navigation links for the site.
It's not uncommon to have more than one `navigation` on the page, e.g. there may be a main `navigation` in the header, an external site `navigation` in the footer, and a supplementary `navigation` at the side of the page.
However it's important that if there are more than one `navigation` landmarks on the page, that they be given names.
Otherwise a screen reader user will only see "navigation, navigation, navigation", and not be able to understand which is which without jumping to them first.

### Less important, but still useful: complementary, region, search

#### `<aside>` - complementary

The `<aside>` element creates a `complementary` landmark.
This is usually contained within a `main` landmark, but can be rendered outside of it.
This landmark contains supplementary content, such as a side bar, or extra information to the content it's next to.

#### `<section>` - region

The `<section>` element creates a `region` landmark.

Like a `<nav>` sections should be given names to distinguish them from other sections.
Unlike a `<nav>` however, a section won't show up at all as a landmark if it does not have an aria-label, so if it's intended to show up as a landmark it should be given one.

### Not overdoing it

While landmarks are useful for a screen reader to navigate a page more quickly, it's possible to have too many landmarks on a page.
Having a single header, main, footer, as well as having named `<nav>` elements, and possibly a few important named regions may be enough.

## Headings

Headings are another important way for a screen reader to navigate a page.

There's a couple of important principles to follow when creating headings:

- Headings should be sequential, not skipping levels (e.g. h1 > h2 > h3 etc.)
- Headings should be functional, describing the content that comes after them. Text that is purely decorative (e.g. a slogan, or promotion) should not be a heading
- Ideally, heading styling should be consistent. `h1`s, `h2`s should look consistent across pages etc. Unfortunately this is often made difficult by the designer. In this case having the correct level in the tree is more important than making the heading level match its styling, so it's better to do something like `<h2 class="h3">This is a heading level 2, but it looks like a heading level 3</h2>`, or `<h3 aria-level="2">Same here</h3>`
- It's okay for there to be hidden headings on a page, if there is no room for them in the design, but would be helpful for a screen reader, e.g. `<h1 class="hidden">Secret heading</h1>`
