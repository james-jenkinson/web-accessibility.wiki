Custom widgets refer to interactive elements that are not natively supported by HTML, such as custom dropdowns, sliders, or date pickers.
These are usually implemented using javascript, using aria attributes, roles, and css to make them accessible.
It's important to use these sparingly, usually if you can implement the same functionality using a native HTML element combined with some css for the desired styling, then it's preferable to do so.
It's important to test these widgets with both keyboard navigation and a screen reader, as well as a mouse, and if possible using accessibility controls on a mobile device.

[W3.org](https://www.w3.org/WAI/ARIA/apg/patterns/) has a good source on common custom widgets and how they could be implemented.
