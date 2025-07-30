# Images/icons

While largely a text-based medium, web pages also often include visual information in the form of images, icons or usage of color

These images are often a common source of accessibility concerns, however it's important to recognize that not all images should have text.

Images can be:

- **presentational**, used purely for decorative purposes
- **meaningful**, where the content of the image should be portrayed to the user
- **meaningful**, where the image serves a commonly meaning outside of its contents

## Presentational images

Presentational images are those whose purpose is only there as decoration to sighted users, example:

<img width="462" height="149" alt="Screenshot showing a website with a smiling image next to some text" src="https://github.com/user-attachments/assets/9282c667-5a9c-4cfa-ac7d-45279678575e" />

Here it does not make sense to indicate to the user what is in the image, as it's not relevant, however it's also important, if using the `<img>` tag, to explicitly hide the image from the screen reader, otherwise the user will be informed there is an image there, but that it has no alt text

```html
<img
  role="presentation"
  src="smiley.png"
>
<h2>User benefits</h2>
```

Alternatively, provide empty string as alt text, e.g. `alt=""`