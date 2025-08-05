Being able to navigate the page via keyboard (or other input device than a mouse) is crucial for many users:

- users with tremors
- users with fewer than two hands
- users reliant on other input mechanisms (e.g. foot keyboard, eye tracking)
- swipe controls on mobile

It's important then that whenever testing a page, you as a developer always test with the keyboard first, then the mouse second.

Keyboard accessibility issues usually have three major errors:

1. The user is not able to navigate to a particular element, or is not able to interact with it
2. While focussed on a particular element, the user does not know where they are, as there is no sufficient visual indicator
3. The user is able to navigate through content that is supposed to be hidden (creating an additional cognitive accessibility issue)

## Not able to navigate to elements / not able to interact with it

Here following the advice on [using semantic html](https://github.com/james-jenkinson/web-accessibility/wiki/Chapter-1:-Semantic-HTML) should cover most of the issues with not navigating to elements / not being able to interact. e.g. using `<button>` instead of `<div>`. There are some additional ways elements could be not arrived at:

- Adding `tabindex="-1"` (should rarely be used)
- Custom widgets missing a `tabindex="0"`
- Native elements hidden by `display: none;` ([see previous chapter](https://github.com/james-jenkinson/web-accessibility/wiki/Chapter-6:-Hiding-content))
- `<a>` anchor elements missing a `href` attribute (usually because the button should actually be a button, or the route change was handled in a click handler)

## Missing focus indicator

The most common cause of this is websites adding a default `* { outline: none; }` or `outline: 0` in their CSS (pro-tip: don't ever do this), usually because someone found the default focus indicator ugly.

If in doubt, always just use the default `outline: auto;`

It is possible however to have elements using the default outline that are not accessible, purely because the styling of the element itself looks to similar to the outline, and as such the user can't tell that the element is under focus. This latter case is tricky, as different browsers and different operating systems may have a different focus outline style. This is why it's important to test the content thoroughly, ideally in different browsers.

An easy solution in these cases is to just increase the outline with `outline-offset`, e.g. `outline-offset: 1rem;`

## Navigating through hidden items

Another common issue is that hidden content on the page was not correctly hidden with `display: none;`, so that both screen reader and keyboard users still navigate through the content even though it's hidden ([see previous chapter](https://github.com/james-jenkinson/web-accessibility/wiki/Chapter-6:-Hiding-content)). 

Here a few solutions are possible:

- hiding the content with `display: none;`
- using the html attribute `inert`
- using tabindex="-1" everywhere (better browser support than inert, but more annoying to use)