Animations are often used to enhance the visual design of a website.
Some users however may suffer from vestibular disorders, or other conditions that make animations difficult to use.
For this reason it's important to honor the user's preference for reduced motion.

On an operating system the user can set a preference for reduced motion.
This is handled in CSS using the `@media (prefers-reduced-motion)` media query.

## Example

```css
.animated-element {
    animation: slide-in 0.5s ease-in-out;
}

@media (prefers-reduced-motion: reduce) {
    .animated-element {
        animation: none;
    }
}
```
