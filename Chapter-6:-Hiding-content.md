# Hiding content

In some instances it may be necessary to hide content, often this will be done with `display: none;` or `visibility: hidden;`.

While these aren't necessarily incorrect, it's important to recognize that these will _also_ be hidden to a screen reader user.

It's important to consider, when hiding content, from whom we're hiding it, in certain circumstances we might want to hide content from a sighted user, a screen reader user, or both

## Hiding from both sighted users and screen reader users

Here it's safe to use `display: none;` or `visibility: hidden;`.

Instances where we might want to use `display: none;`:

- For content that will be conditionally revealed (e.g. a content disclosure button)
- For duplicated content that is rendered differently based on mobile or desktop responsive sizes

## Hiding from a screen reader user, but not a sighted user

Here we still want the content rendered on the page, but not to be read aloud, for this we can use the html attribute `aria-hidden="true"`

It's important to only use this sparingly. Normally if content is visible on the page, it should be read to the user as well.

Instances where we might want to use `aria-hidden="true"`:

- Content that is positioned off-screen, for example for a transitional animation (here it's also important that the content be inert)
- Content that is rendered unusually, causing it to be read in an unintuitive fashion to a screen reader (here some equivalent screen reader text should be provided)

## Hiding from a sighted user, but not a screen reader user

Here we want the content to still technically be rendered onto the page, but not in a style that a sighted user would notice. Here there's unfortunately currently no native way of hiding content, so we need to declare our own class for this purpose. The css suggested by [the A11y Project](https://www.a11yproject.com/posts/how-to-hide-content/) is as follows:

```css
.visually-hidden {
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  height: 1px;
  overflow: hidden;
  position: absolute;
  white-space: nowrap;
  width: 1px;
}
```

Instances where we might want to use `visually-hidden`:

- Using native elements that we want to hide to give better custom styling
- An alternative way of providing labels to icon buttons / links (the benefit here being if the css doesn't load, the button still has text content)
- Providing hidden headings for easier page navigation

Again though, for many instances of this, it's worth asking whether it would not just be better to show the content to a sighted user as well.

An alternative way of giving information to the screen reader would be to set either `aria-label` or `aria-description` on an element.

