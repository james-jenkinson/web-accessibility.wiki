# Semantic HTML

Using semantic markup is usually the first tip in enhancing web accessibility, as it is an easy way to improve the accessibility interface of the components on your site.

## What's the problem with non-semantic HTML

Here below is an example of a common source of accessibility bugs on websites, using non `<button>` or `<input type="button">` elements for things that, semantically, should be considered buttons:

```html
<div class="button" onclick="myClickEvent()">
  Click me!
</div>
```

Why is this non-accessible? For several reasons:

### 1. It's not reachable via the tab key on a keyboard

Buttons and links on a web page need to be reachable with not just a pointer device, but also with other control devices, such as a keyboard. We can solve this by giving the element `tabindex="0"`:

```html
<div class="button" onclick="myClickEvent()" tabindex="0">
  Click me!
</div>
```

The user is now able to focus on the button by pressing the tab key on the keyboard, or, for example, using swipe controls on a mobile device with accessibility features enabled.

### 2. Once reached via keyboard, the user is not able to click it

It's not enough to just be able focus on the button, we also need to be able to press it. The click event on a generic element only refers to click actions triggered by a pointer device, yet on a keyboard, we're "clicking" via the Enter or Space keys.

```html
<div class="button" onclick="myClickEvent()" tabindex="0" onkeydown="handleKeyDown(event)">
  Click me!
</div>
```

Now the user is able to execute the action via the keyboard as well.

### 3. The element needs to be announced as a button

Even though a keyboard user is able to navigate to the button, a screen reader user will not currently be informed that the element is a button. To do this we need to add the appropriate role to the element:

```html
<div
  role="button"
  class="button" onclick="myClickEvent()" tabindex="0" onkeydown="handleKeyDown(event)"
>
  Click me!
</div>
```

Now, when a screen reader navigates to this item, they will be informed that this is a button, and as such will know how to interact with it.

### The alternative, using a semantic element

A button is a relatively simple element, and yet even here we have several steps that we need to take to ensure that it's accessible. Our life would be significantly easier if we just used the correct element:

```html
<button class="button" onclick="myClickEvent()">
  Click me!
</button>
```

- The button is automatically included in the tab order
- The button automatically handles keyboard input click events
- The button is implicitly given the "button" role

This same principle goes for many other elements:

- `<button>`
- `<a>` - the anchor element, used for links
- `<ul>` / `<ol>` / `<li>` - for lists
- `<table>` / `<tr>` / `<th>` / `<td>`
- `<label>`
- `<input>` - especially with type `"radio"` or `"checkbox"`
- `<select>`
- `<form>`
- `<img>`

And many others.

All of these elements have hidden accessibility features that can easily be forgotten if implementing from scratch with generic elements like `<div>` or `<span>`
