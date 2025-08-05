When using color on a page, it's important to consider users who have difficulty perceiving color (e.g. color blind users).

Decisions of use of color are often provided by a designer, however it's important to be able to give feedback about the design when it fails to meet accessibility requirements.

## Use of color

Color should never be used as the sole visual indicator to convey meaning.

Ideally there should be multiple vectors of information:

- color
- icons
- text
- style

## Color contrast

Elements that need to be perceived by a visual user require having sufficient contrast between the foreground and background.

This includes icons as well as text, as long as the icon is required to understand the purpose of the content. An example would be a login button that only uses the icon to suggest its meaning. If the element requires an `aria-label`, it likely also requires sufficient contrast.

The rules on sufficient contrast vary depending on font size and what level of accessibility is needed. For our cases we generally need level AA (not AAA):

-  Large scale text requires a contrast of 3:1. Font is considered large scale when it is either:
  - regular weight > 18pt (24px)
  - bold weight > 14pt (19px)
- Non large scale text requires a contrast of 4.5:1
- Icons require a contrast of 3:1
- Decorative text or icons, as well as disabled content, have no contrast requirements

Color contrast can usually easily be tested through automated tools.

### Images of text

If images contain text (e.g. logos), the contrast requirements apply just as if they were text on the page.
Here special attention needs to paid, because these are unlikely to show up in automated color contrast checker tools.

### Image background / gradient background

Non solid color backgrounds are usually difficult to test automatically, so it's important to also pay more attention here, and manually test the contrast. The easiest way is to test the part of the background with the worst contrast (i.e. if it's dark text on light background, take the darkest part of the background), and test it in a color contrast calculator.
