# Structure, life-cycle, and maintenance of the webpage of the Theoretical Astrophysics Group at the Center for Computational Sciences, University of Tsukuba

## Contents


## Introduction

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

## Categories - an overview

In total, there are seven categories of posts, which, in Jekyll are treated in the manner of blogs, rather than static pages. There is also one collection (members).

Every category has a static page at `<category_name>/en/` and `<category_name>/ja/` that lists all posts of that category. The layout for that category is called `<category_name>.html`. The individual posts of a category are rendered through the layout `single_<category_name>.html`. 

The members collection is rendered as a table of members through the `members.html` layout.

The following is a brief description of each category:

- **Achievements**: Each post is a paper published by our group. These are collected and listed by year in the Publications page. There is a helper script in the [`TAG_papers`](https://github.com/TheoreticalAstrophysicsGroup/TAG_papers/) repository that can generate posts from ADS and arXiv automatically. It is recommended to run this at least once a year.
- **Colloquia**: Each post contains information about the irregularly held colloquium talks by external speakers. They are also referred in our group as 「臨時コロキウム」. These posts can be created automatically, if the speaker can fill in the the [`speaker_form`](https://www2.ccs.tsukuba.ac.jp/Astro/events/speakers_form/) in our webpage. It is highly recommended to do request speakers to fill in this form.
- **Conferences**: Each post contains information about a conference, workshop, meeting held here, abroad, or domestically. The Conferences page lists the posts according to where and when they are held. The Tentaikeisei pages feature here, but in recent years, this category has been difficult to maintain so may become deprecated soon.
- **Featured**: Each post is a Featured article, which describes some research achievement in layman's language, using any number of figures. Posts should be regularly written by postdocs, PhD students, and Master students who have authored papers.
- **Members**: This is a Jekyll collection (rather than posts of a category). Data and information about members. Each post is a member profile, and the posts are collected to construct the Members page. The data is collected through a form in `members/membersform/`, which is processed with a script in the [`TAG_members`](https://github.com/TheoreticalAstrophysicsGroup/TAG_members/) repository.
- **News**: Each post contains a news article with any number of pictures. Posts should be created regularly whenever there is something to share.
- **Projects**: Each post is a project led by a member of our group. These are collected and listed by year in the Projects page. Every member of staff, post-docs, and PhD students should write a few posts about ongoing projects.
- **Uchu-forum**: Each post contains information about the monthly Uchu-forum talk, and speaker. These posts can be created automatically, if the speaker can fill in the the [`speaker_form`](https://www2.ccs.tsukuba.ac.jp/Astro/events/speakers_form/) in our webpage. It is highly recommended to do request speakers to fill in this form.

## Categories - yaml frontmatter

The posts in the categories have different data structures which are described below. However, one part common in all in the yaml frontmatter is the following:

```yaml
title: The big news of today
lang: en

categories:
  - news
  - en
```

Note how `en` is both contained in the `lang` variable and as a category. Other than this, the categories for which there are posts, vary substantially in what can be or is required in their yaml frontmatter. The body of the files are written in html, and the extention of the post files, should, therefore also be `.html`.


### News

### Colloquia

### Uchu-forum

### Conferences

### Featured

### Publications

### Projects

### Members

Members are a collection stored in `_members/ja/` and `_members/en/`. The yaml keys are:

```yaml
name: 
position: 
order: 
email: 
tel: 
homepage: ""
research: 
roles: 
profile_pic: 
footnote: 
```

* Use a single space between first and last name under `name`
* Remember to enclose the `homepage` url in ` " ` otherwise the colon will mess things up.
* `position` is one of `professor`, `associate_professor`, `lecturer`, `assistant_professor`, `postdoc`, `postdoc_student`, `admin_assistant`, `d5`, `d4`, `d3`, `d2`, `d1`, `research_student`, `m3`, `m2`, `m1`, `y4`
* `order` is required for staff who have the same position, so that the webpage compiler knows which person to put first. Simply use integer numbers to set order.
* `roles` is not used yet in the webpage

Every year in April, the data of all members (not just new members) can be collected through a form in `members/membersform/`, which is processed with a script in the [`TAG_members`](https://github.com/TheoreticalAstrophysicsGroup/TAG_members/) repository.

## A note on annual reports

PDF of annual reports by our group are collected in `assets/doc/annual_reports/` and listed on the `achievements/` page. We also collect them in our internal group Puki wiki (see bottom of main group wiki page).

## Version control, Build and Deployment


### Version control with git and github

* TheoreticaAstrophysicsGroup project

* fork and pull requests

### Building on Travis

### Deploying with dploy.io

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
