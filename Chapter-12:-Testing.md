The first step in testing a website for accessibility is to think in terms of accessibility.
The vast majority of accessibility issues are caused in the first place simply because the developer was not considering how different users will interact with the website.

When creating a web page, or part of a web page, consider:

- Can I navigate this page using only the keyboard?
- Were I to remove all images, would it still make sense?
  - If not, do I have screen reader text in the form of `alt` text or `aria-label`?
- Are any parts of the design confusing or distracting?
- Have I used semantic HTML elements where possible?
- Is the lang attribute of the page set, and set to the correct displayed language?

## Testing Tools

- [Accessibility insights for web](https://accessibilityinsights.io/docs/web/overview/): Chrome, edge and Windows
- [Wave](https://wave.webaim.org/): Chrome, Firefox, Edge
- [axe](https://www.deque.com/axe/): Chrome, Firefox, Edge. Costs money. Free version Chrome only.
- [Lighthouse](https://developers.google.com/web/tools/lighthouse): Chrome, Edge. Built into the browser.
