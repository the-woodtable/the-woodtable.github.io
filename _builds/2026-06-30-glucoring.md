---
title: "Non-invasive Glucometer Hardware Design"
excerpt: ""
date: 2026-06-30 00:00:00 +0800
collection: builds
header:
  teaser: "/assets/images/builds/glucoring/1cover photo.jpg"
tags:
  - Fusion360
gallery1:
  - url: "/assets/images/builds/glucoring/CAD.png"
    image_path: "/assets/images/builds/glucoring/CAD.png"
    alt: "CAD"
  - url: "/assets/images/builds/glucoring/CAD parameterised.png"
    image_path: "/assets/images/builds/glucoring/CAD parameterised.png"
    alt: "CAD parameterised"
---

{% include figure image_path="/assets/images/builds/glucoring/1cover photo.jpg" alt="Cover photo" caption="" %}

Working under my academic mentor at SUTD, Prof. Shaoying, I was given the opportunity to help develop and fabricate an antenna-based blood glucose level detector, which removes the need to prick one's finger, as with a traditional glucometer.

{% include figure image_path="/assets/images/builds/glucoring/2descript.png" alt="Descript" caption="" %}

My CAD files were used both by me to fabricate the physical microstrip line antenna, and by other students for simulation in CST. Thus, in my process I focused on parameterising, so that different models could be compared against each other for efficacy in simulation.

{% include gallery id="gallery1" layout="justified" class = "tall" caption="" %}

I also got to tune and study the antenna I made using a VNA, which helped me understand how different design factors affect how strongly the return loss at the target frequency changes when one's blood sugar level changes. We collected such data both from human participants and from using a finger phantom.

{% include figure image_path="/assets/images/builds/glucoring/3vna.jpg" alt="Vna" caption="" %}



