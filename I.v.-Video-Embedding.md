
GitHub Wikis do not support direct video embedding (for example, `<iframe>`). Videos must be referenced indirectly. The standard and most reliable approach is to link to external video platforms such as YouTube or Vimeo.

The most common pattern is a clickable thumbnail that opens the video in a new tab. For YouTube, you can use the automatically generated thumbnail image:

```markdown
[![Presentation Video](https://i3.ytimg.com/vi/ZsPrUwcjxEw/maxresdefault.jpg)](https://youtu.be/ZsPrUwcjxEw?si=nmAe7jP24p4WnE1L)
```
[![Presentation Video](https://i3.ytimg.com/vi/ZsPrUwcjxEw/maxresdefault.jpg)](https://youtu.be/ZsPrUwcjxEw?si=nmAe7jP24p4WnE1L)


You can also use the HTML `img` tag as the "text" for the link, to control the displaying dimensions of the video. 
```markdown
[<img 
  src="https://img.youtube.com/vi/B1J6Ou4q8vE/0.jpg"
  width = 200 
  align="left" >](https://youtu.be/B1J6Ou4q8vE)
```
[<img 
  src="https://img.youtube.com/vi/B1J6Ou4q8vE/0.jpg"
  width = 200 
  align="left" >](https://youtu.be/B1J6Ou4q8vE)

This displays a preview image while keeping the wiki page lightweight and compatible with GitHub’s renderer.

Note the VIDEO_ID field is the same for both the image and the link to the video. You just need to change video identifier code. 

If you prefer a simple text link, this is also valid and fully supported:

```markdown
[Watch the video](https://youtu.be/VIDEO_ID)
```

For self-hosted videos, GitHub Wikis do not allow embedded playback. The recommended alternative is to upload the video to a release, repository, or external hosting service and link to it.

In short: no inline playback, thumbnails work well, and external hosting is required.