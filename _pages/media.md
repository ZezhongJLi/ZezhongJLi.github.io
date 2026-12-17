---
title: "Media"
permalink: /media/
author_profile: true
layout: single
# Upload photos to images/media/, then fill in the path and alt text below.
ubc_photo: "P1010308.jpeg"
ubc_photo_alt: ""
ubc_photo_credit: "Credit: Charlotte Fisher - UBC FES CC BY-SA 4.0"
epfl_photo: "A7501051 2.jpg"
epfl_photo_alt: ""
epfl_photo_credit: "Credit: Adrien Buttier - EPFL CC BY-SA 4.0"
---

## Research coverage

<section class="media-story" aria-labelledby="ubc-story-title">
  <div>
    <p class="media-outlet">UBC Forestry</p>
    <h3 id="ubc-story-title"><a href="https://forestry.ubc.ca/news/new-process-could-help-pulp-mills-unlock-more-value-from-wood/">New process could help pulp mills unlock more value from wood</a></h3>
    <p>How our research could help the forest industry diversify beyond traditional pulp and paper production and create more value from every tree.</p>
  </div>
  <figure>
    <img src="/images/P1010308.jpeg">
    <figcaption>{{ page.ubc_photo_credit | escape }}</figcaption>
  </figure>
</section>

<section class="media-story" aria-labelledby="epfl-story-title">
  <div>
    <p class="media-outlet">EPFL News</p>
    <h3 id="epfl-story-title"><a href="https://actu.epfl.ch/news/a-new-way-to-get-more-valuable-materials-from-wood/">A new way to get more valuable materials from wood</a></h3>
    <p>How a simple chemical modification using borax can preserve lignin during conventional pulping and unlock its potential for renewable chemicals and materials.</p>
  </div>
  <figure>
    <img src="/images/A7501051 2.jpg">
    <figcaption>{{ page.epfl_photo_credit | escape }}</figcaption>
  </figure>
</section>

## Video
<p><strong>Every carbon in biomass is sacred.</strong> This is how my research uses protection chemistry to preserve the value of all three major components of wood.</p>
<div class="media-video">
  <iframe
    src="https://www.youtube-nocookie.com/embed/agkNZyOj_cc?start=2"
    title="YouTube video"
    loading="lazy"
    allow="encrypted-media; picture-in-picture; fullscreen"
    allowfullscreen></iframe>
</div>

[Watch on YouTube](https://www.youtube.com/watch?v=agkNZyOj_cc&t=2s)

<style>
.media-video {
  max-width: 44rem;
  margin: 0.75rem 0;
}

.media-video iframe {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}

.media-story {
  display: grid;
  grid-template-columns: minmax(0, 3fr) minmax(0, 2fr);
  gap: 1.5rem;
  align-items: start;
  margin: 1.5rem 0 2rem;
}

.media-story .media-outlet {
  margin: 0 0 0.25rem;
  font-size: 0.85em;
  font-weight: 600;
}

.media-story h3 {
  margin: 0 0 0.6rem;
}

.media-story figure {
  display: block;
  margin: 0;
}

.media-story img {
  display: block;
  width: 100%;
  height: auto;
}

.media-photo-slot {
  display: grid;
  place-items: center;
  aspect-ratio: 4 / 3;
  border: 1px dashed currentColor;
  border-radius: 0.25rem;
  font-size: 0.8em;
  opacity: 0.6;
}

@media (max-width: 650px) {
  .media-story {
    grid-template-columns: 1fr;
    gap: 0.75rem;
  }

  .media-story figure {
    max-width: 20rem;
  }
}
</style>
