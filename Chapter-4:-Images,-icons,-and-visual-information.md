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
/>
<h2>User benefits</h2>
```

Alternatively, provide empty string as alt text, e.g. `alt=""`

## Meaningful images - describing content

Some images are specifically there to show content to a user that is supplementary to the text content. A typical example of this would be an image accompanying an article. Here the alt text should describe the content of the image, giving significant details the user:

```html
<img
  alt="Cat sitting on a sofa wearing a cowboy hat"
  src="./article-image"
/>
```

### Writing good alt text

- Should be in the same language as the rest of the web page
- Avoid using the word "Picture of..." or "Image of..." at the start of the text. This information is already included in the `role`
- Don't make the text too long or too short. It should have enough information for the user that
- If text is included in the image, and it's important for the user to read, include the text in the alt image

What an ideal `alt` text will be will depend on the purpose of the image. What's the most relevant information the image is trying to convey?

## Meaningful images - images conveying a functional meaning

Other images are still meaningful, but they're conveying some information beyond the content of the image. This is usually the case for icons:

```html
<i class="eye-icon"></i>
```

Depending on the usage of this image, it's purpose might be to indicate that:

- something is public
- that the user can click to open it
- that the user has already viewed this item

It does not therefore make sense to describe the image as a picture of an eye. Depending on this purpose, the text should be set accordingly:

```html
<i class="eye-icon" aria-label="Viewed by:"></i>
```