# Forms

Forms are a very common source of accessibility issues. At the same time, forms often represent some of the most crucial parts of the application that the user has to interact with, performing actions such as logging in, making a purchase, updating settings.

For this reason it's crucial that extra care be paid when creating forms, and it's worth taking time to look at issues with forms in detail.

Some of the common major issues with forms are:

1. inputs not labelled, or not labelled correctly
2. use of custom widgets that don't behave as expected
3. bad, or absent, error feedback

## 1. Labelling inputs

Take the following html:

```html
<div>
  Username:
</div>
<input type="text" >

<div>
   Password:
</div>
<input type="text" >
```

Initially this appears okay. The inputs have a clear text associated with them, however the screen reader doesn't know what text belongs to which input. For this reason it's important to always link labels to inputs:

```html
<label for="username-input">Username:</label>
<input id="username-input" type="text">

<label>Password:
  <input type="text">
</label>
```

An additional benefit of this is clicking on the label text will cause a pointer device user to focus on the text input, or, in the case or radio or checkbox inputs, will toggle the input.

Note that it's possible to get around this use of labels by using the `aria-label` attribute, but it's better to avoid this, as it may be that the visible label gets updated, but the aria-label gets forgotten, and the screen reader then hears a different label name than a sighted user.

## 2. Use of custom widgets

Similar to the chapter on usage of semantic HTML, a common source of issues on forms is the use of custom widgets in the place of native ones. Often this is done simply because styling native elements is annoying or difficult, other times this is done because native widgets just aren't very good (see the native datetime input)

Take the example of a select dropdown as part of a form:

```html
<label>Name: <input type="text"></label>

<label>Favorite color</label>
<div class="dropdown" onclick="showDropdownOptions()"></div>
```

This custom widget may be correctly implemented so that a mouse user is able to use it without problems, however:

- a screen reader user isn't told what the widget is, or how to interact with it
- a keyboard user isn't able to tab to it, or interact with it via the keyboard

### Solution 1 (preffered): Use the correct native widget

If possible, based on the design of the page, it's always better to use the correct native components instead of creating your own custom ones. These will behave in a typical way that the user is used to, and you won't have to worry about implementing accessibility interfaces.

```html
<label>Name: <input type="text"></label>

<label for="favorite-color-select">Favorite color</label>
<select id="favorite-color-select">
  <option>Orange</option>
  <option>Red</option>
</select>
```

### Solution 2: Implementing the correct accessibility interface.

The website [w3.org](https://www.w3.org/WAI/ARIA/apg/patterns/) offers an easy to follow guide on how to correctly implement a variety of custom widgets.

Alternatively, [mdn](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/combobox_role) offers lots of detailed information about element roles, and how they should behave. Here however it's necessary to first find out what role is actually needed in your case.

## 3. Form error

It's not uncommon for forms to simply show invalid user input by adding a red border with no additional information, e.g.

```html
<label>Name: <input class="error-border"></label>
```

This is problematic for several reasons:

- users with impaired color vision may not be able to distinguish the invalid input from a non-invalid one
- user with cognitive disabilities may not be able to understand _what_ the error is
- screen reader users will have no information indicating the input is invalid

What we instead need is something like this:

```html
<label>Name:
  <input
    class="error-border error-background error-underline"
    aria-invalid="true"
    aria-errormessage="name-errormessage"
  >
</label>
<span id="name-errormessage">This name is too long, must be less than 200 characters</span>
```

This provides multiple visual indicators that the input is in an invalid states, is marked as invalid for the screen reader, and has an associated error message that tells the user what the error is, and/or how the error can be fixed.

## Additional minor requirements

The above issues are the most crucial issues that need to be taken care of when creating a form, however there are additional accessibility requirements / nice-to-haves, that while not necessarily completely breaking for a user, ought still to be implemented.

- **Use of `autocomplete` attributes**, these are required by [WCAG 1.3.5](https://www.w3.org/WAI/WCAG21/Understanding/identify-input-purpose), however their usage in some instances is a bit open for debate, such as when using with payment information
- **Use of `<fieldset>`**, particularly when used together with radio groups, `<fieldset>` + `<legend>` elements help name coherent groups of a form, such as address details, or payment details