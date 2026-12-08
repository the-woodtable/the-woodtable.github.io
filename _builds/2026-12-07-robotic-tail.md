---
title: "Animatronic \"Fishy\" Tail"
excerpt: ""
featured: true
date: 2026-12-07 00:00:00 +0800
collection: builds
header:
  teaser: "/assets/images/builds/tail/tail cover.png"
tags:
  - Animatronics
  - Fusion360
videos:
  - "/assets/videos/builds/tail/initial test.mp4"
  - "/assets/videos/builds/tail/initial test 2.mp4"
  - "/assets/videos/builds/tail/video6104918926020322731.mp4"
  - "/assets/videos/builds/tail/video6104918926020322732.mp4"
videos_wag:
  - "/assets/videos/builds/tail/tail wag.mp4"
  - "/assets/videos/builds/tail/video6107125684511974128.mp4"
videos_pololu:
  - "/assets/videos/builds/tail/pololu.mp4"
---

{% include figure image_path="/assets/images/builds/tail/tail cover.png" alt="Robotic tail" caption="" %}


{% include video-gallery.html id="videos_wag" %}

This tail was part of my job scope during my internship. I referenced the well-established two-stage tentacle mechanism from online sources, and designed it in a way that optimised for being lightweight.

{% include figure image_path="/assets/images/builds/tail/CAD isometric.png" alt="CAD isometric" caption="" width="60%" %}

All the cables used are bicycle cables. My logic is that they shouldn't be able to break, or else the makers would have been sued out of existence already.

A lot of my own testing went into making it work before we printed it for the final assembly. I am particularly happy with this giving me the opportunity to design some fun pulleys for attaching to the servo.

{% include video-gallery.html id="videos" %}



I was also given the opportunity to write a programme to animate the tail, which I did with Pololu's Maestro servo controller.
{% include video-gallery.html id="videos_pololu" %}


This really feels like a full-circle moment, as the kid that once made a dragon puppet for Halloween:
{% include video id="mG4EjtAGX78" provider="youtube" %}