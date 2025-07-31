# Menus

Menus and dialogs are a common feature of modern web design, and a common source of accessibility errors.

## Hamburger menus

Hamburger menus are typically blocking, meaning that the user can't interact with the rest of the site while they're open. Normally clicking elsewhere on the page causes them to close. It's important then that a keyboard user have the same experience while using them, and that they aren't able to navigate through the rest of the site while they're open.

There's a couple of ways of achieving this:

- using the html `inert` attribute on the elements on the rest of the page while the menu is open
- using the native `<dialog>` element for the menu in its modal form
- using javascript to implement a tab trap

## Dropdown menus

These are menus that aren't necessarily blocking the usage of the app while opened. Often they may appear at the top of the page. These should be implemented to support keyboard controls, that they can be navigated with arrow keys.

## Dialogs

Dialogs behave similarly to the hamburger menu, in that they block the usage of the app while open. These should ideally be implemented with the native `<dialog>` element, as it covers a lot of the accessibility requirements.