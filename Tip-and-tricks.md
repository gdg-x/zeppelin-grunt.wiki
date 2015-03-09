# Pages
If you have included `top-section.html` into your page, you can customize it in several ways.
By default, it's using the main color (defined in `_base.scss`). Just like on the [logistics page](http://gdg-x.github.io/zeppelin-grunt/logistics/).

To the **change color** of the top-section just add color definition `color: value` at the top of the page. [Team page](http://gdg-x.github.io/zeppelin-grunt/team/) is using the next settings:
```
---
layout: default
title: Team
permalink: /team/
color: "#00bcd4"
modal: team
---

 {% include general/top-section.html %}

 {% include team/team.html %}
```

Also, you can use an **image on the background** instead of plain color. Add `image: value` to the front matter. Let's consider [blog page](http://gdg-x.github.io/zeppelin-grunt/blog/):
```
---
layout: default
title: Blog
permalink: /blog/
image: blog.jpg
---

 {% include general/top-section.html %}

 {% include blog/blog.html %}
```
**NOTE:** image should be in the `app/img/sections-background` folder.