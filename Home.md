# Structure, life-cycle, and maintenance of the webpage of the Theoretical Astrophysics Group at the Center for Computational Sciences, University of Tsukuba

## Contents


## Introduction [#p731b77a]

This page is still a skeleton and will be filled in in the near future.

### Rationale for choosing static, blog-aware web page generator
### Maintainability
#### All web-page content, including links, translations,  in human-readable data form: Yaml
#### Automatic post aggregation
#### Bilingual data and layout
#### contrib/dev/workflow
### Design features
#### responsive design with Bootstrap

## A brief description of Jekyll

## Site file layout

## Static pages

## Categories

In total, there are eight categories of posts, which, in Jekyll are treated in the manner of blogs, rather than static pages. The following is a brief description of each category:

- *News*: Each post contains a news article with any number of pictures.
- *Seminars*: Each post contains information about the irregularly held seminar talks by external speakers.
- *Uchu-forum*: Each post contains information about the monthly Uchu-forum talk, and speaker.
- *Conferences*: Each post contains information about a conference, workshop, meeting held here, abroad, or domestically. The Conferences page lists the posts according to where and when they are held.
- *Featured*: Each post is a Featured article, which describes some research achievement in layman's language, using any number of figures.
- *Publications*: Each post is a paper published by our group. These are collected and listed by year in the Publications page.
- *Annual Reports*: Each post is the annual report published annually by our group. These are collected and listed by year in the Annual Reports page.
- *Projects*: Each post is a project led by a member of our group. These are collected and listed by year in the Projects page.
- *Members*: This is a Jekyll collection (rather than posts of a category). Data and information about members. Each post is a member profile, and the posts are collected to construct the Members page.

In addition, each post needs to specify en or ja as a category, e.g.

```yaml
categories:
  - news
  - en
```

The posts in the categories have different data structures which are described below

### News

### Seminars

### Uchu-forum

### Conferences

### Featured

### Publications

### Annual reports

### Projects

### Members


## Version control, Build and Deployment


### Version control with git and github

* TheoreticaAstrophysicsGroup project

* fork and pull requests

### Building on Travis [#f33d8833]

### Deploying with dploy.io [#fc1c3f2c]


## Reference Links [#w50ec273]

- Jekyll: http://jekyllrb.com/
- Liquid: https://github.com/Shopify/liquid/wiki/Liquid-for-Designers
- Liquid Cheat sheet: http://cheat.markdunkley.com/
- OpenMind template: https://wrapbootstrap.com/theme/open-mind-customizable-template-WB0410L74
- Bootstrap: http://getbootstrap.com/
- Fontawesome icons: http://fortawesome.github.io/Font-Awesome/icons/
- Fontawesome advanced use: http://fortawesome.github.io/Font-Awesome/examples/
- CSS3 features: http://tutorialzine.com/2013/10/12-awesome-css3-features-you-can-finally-use/

## Roadmap [#o663ae2f]

+ News
-- Make it like featured
--- layout: ingle_news
--- layout: news.html
-- Items
--- 学振
--- Old news from webpage
+ Conferences
-- 天文学会
-- Alumni
-- BH symposium
-- Tentaikeisei
-- Tanabata
+ Research Achievements page and posts
-- script
-- layout-single
-- layout
-- readmore in Research topics page
--- Use tags? or extra category?
+ Individual member page
-- Make members into a category
-- Use user template from open mind
+ Include link to 日本天文学会 
+ Archives page
-- categories by date
+ Tags page
-- category posts by tags
+ Breadcrumbs
+ Pagination
-- Move folders: _posts under each category
+ View tab with different views
-- Long, medium, short
-- Sort by...
-- Create an aggregation page for each view
+ Astro-Internal?
+ Improve Japanese fonts
-- http://www.wazu.jp/gallery/Fonts_Japanese.html
-- http://mplus-fonts.sourceforge.jp/webfonts/
+ Search (plugin)
+ Category-specific search (?)
+ Fly-through LSS carousel image
+ Continuous integration and collaboration through Trevis and GitHub.
+ Complete this guide
-- Differentiate between contrib/dev/workflow guides
