---
layout: home
title: "FAU-Elemental Jekyll starter"  
hero:
  type: "chair"
  title: "FAU-Elemental Jekyll starter"
  description: "Template for an English FAU-Elemental Jekyll site. "
  button_text: "About this site"
  button_url: "/about/"
  image: "images/earth.png"
  image_alt: "Earth as seen from Apollo 17"
image_credits:
  - text: "NASA (public domain)"
    url: "https://commons.wikimedia.org/wiki/File:The_Earth_seen_from_Apollo_17_with_white_background.jpg"
---

## Welcome

This is a template website for the FAU-Elemental Jekyll port. See the GitHub repository for the site's source files:
<https://github.com/FAU-ES/jekyll-starter-fau-elemental>. 


{% include elements/alert.html
   style="info"
   content="**Information:** Note that this page, and theme's files are hosted on GitHub and not on the FAU's servers!"
%}

The description of the usage of this theme can be found at <https://fau-es.github.io/jekyll-theme-fau-elemental/>.

## Posts

Posts are listed here in a [Teaser grid](https://fau-es.github.io/jekyll-theme-fau-elemental/includes/teaser-grid/).

{% include components/teaser-grid.html items=site.posts variant="post" layout="3m" limit=3 heading_level="h3" %}

## Events 

Posts are listed here in an [Events list](https://fau-es.github.io/jekyll-theme-fau-elemental/includes/events/).

{% include events/events.html
   display="teaser"
   number=5
   page_link="/events/"
   page_link_label="Show All Events"
%}
