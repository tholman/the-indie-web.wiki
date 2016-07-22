Every post must start with a front matter containing some useful and required metadata.

Example:

```yml
---
layout: post
type: Beautiful
title: Example
link: https://example.com
date: 2011-01-01 11:11
image: example.png
authorName: John Appleseed
authorGithub: John
authorUrl: https://johnswebsite.com
---
```

You can find more information about `type` [here](https://github.com/tholman/inspiring-online/wiki/Types-of-Posts).

You can also embed CodePens, YouTube videos, and Vimeo videos. So if the post you're working on would make more sense with something other than an image at the top, replace `image: example.png` with one of the below examples.

```yml
codepen-slug: PwLXXP # the characters in the pen's link
youtube-id: Y7dpJ0oseIA # the characters in the video's link
vimeo-id: 158050352 # the numbers in the video's link
```

If you're afraid that the video/pen that you're embedding might be deleted then you can also include the `image` tag as a backup.