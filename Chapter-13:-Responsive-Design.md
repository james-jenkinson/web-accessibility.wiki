Responsive design accounts for two potential user accessibility concerns:

- Users who need to zoom in on the page to read text or see images
- Users who have a smaller screen

The minimum requirements for responsive design are defined by by [WCAG Success Criterion 1.4.10: Reflow](https://www.w3.org/WAI/WCAG21/Understanding/reflow.html):

- Either a page at 1280px wide, with a zoom level of 400%
- A page at 320px wide, with a zoom level of 100%

At these viewport sizes, the:

- No text should be truncated
- The user should not have to scroll horizontally

## Testing

To test this, simply reduce the viewport width down to 320px, and check that no horizontal scrollbar appears.
