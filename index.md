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

Replace this section with your chair's overview, featured research highlights, and news.

## Posts

{% include components/teaser-grid.html items=site.posts variant="post" layout="3m" limit=3 heading_level="h3" %}

## Events 

{% include events/events.html
   display="teaser"
   number=5
   page_link="/events/"
   page_link_label="Show All Events"
%}
