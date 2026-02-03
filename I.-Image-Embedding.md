Integrating images into GitHub Wikis using Markdown is straightforward, but there are a few important details and limitations worth understanding. This page focuses specifically on Markdown, which is the most commonly used format in GitHub Wikis.

The simplest way to embed an image in Markdown is using the standard image syntax. It consists of an exclamation mark, followed by alt text in square brackets, and the image URL in parentheses.

Example:

```markdown
![magic card](https://cards.scryfall.io/large/front/7/a/7a056a33-7b7a-4a5e-94e9-7a581652885c.jpg)
```

![magic card](https://cards.scryfall.io/large/front/7/a/7a056a33-7b7a-4a5e-94e9-7a581652885c.jpg)



This method works reliably in GitHub Wikis and is the recommended default. The alt text is important for accessibility and is shown if the image cannot be loaded.

Markdown images are always rendered inline and centered-left by default. Markdown itself does not support resizing, alignment, or floating images.

If you need more control (for example, resizing or aligning an image to the right), GitHub Wikis allow limited use of raw HTML inside Markdown pages. You can embed an image using the `<img>` tag.

Example:
```html
<img src="https://upload.wikimedia.org/wikipedia/commons/9/91/Head_of_Ptolemy_II_or_III_MET_EG66.99.134.jpeg" 
  width="150" 
  align="right"
  alt="Head of Ptolemy The Second or Third">
```

<img src="https://upload.wikimedia.org/wikipedia/commons/9/91/Head_of_Ptolemy_II_or_III_MET_EG66.99.134.jpeg" 
width="150" 
align="right"
alt="Head of Ptolemy The Second or Third">

This allows you to control attributes such as width and alignment. However, this is no longer pure Markdown, and behavior depends on GitHub’s HTML sanitization rules. Most basic attributes (`src`, `width`, `height`, `align`, `alt`) are supported. Dynamic code is not.


This approach is especially helpful in a wiki meant for learning or reference.

There are several common image source strategies in GitHub Wikis. External URLs (Wikimedia, Scryfall, Imgur, etc.) are the simplest and require no repository setup. Images committed directly to the wiki repository can also be used, typically by referencing them with a relative path. Finally, images uploaded via drag-and-drop in the editor are stored by GitHub and automatically linked.

A few practical caveats are worth keeping in mind. Markdown does not support image sizing or alignment by itself. HTML gives more control but slightly reduces portability. Large images should be resized beforehand to avoid layout issues. Always include alt text when possible, especially for diagrams or educational material.

In short: use pure Markdown for simplicity and consistency, and fall back to HTML `<img>` tags when you need layout control.


