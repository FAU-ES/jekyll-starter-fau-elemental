---
layout: home
title: "FAU-Elemental Jekyll starter"  
hero:
  type: "chair"
  title: "FAU-Elemental Jekyll starter"
  description: "Template for an FAU-Elemental jekyll site"
  button_text: "About this site..."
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

The description of the usage of this theme can be found at <https://fau-es.github.io/jekyll-theme-fau-elemental/>.


{% include elements/alert.html
   style="info"
   content="**Information:** Note that this page, and theme's files are hosted on GitHub and not on the FAU's servers!"
%}

## Posts

{% include components/teaser-grid.html items=site.posts variant="post" layout="3m" limit=3 heading_level="h3" %}

## Events 

{% include events/events.html
   display="teaser"
   number=5
   page_link="/events/"
   page_link_label="Show All Events"
%}
