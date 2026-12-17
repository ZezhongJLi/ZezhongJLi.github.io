---
title: "Media"
permalink: /media/
author_profile: true
layout: single
# Upload photos to images/media/, then fill in the path and alt text below.
ubc_photo: "P1010308.jpeg"
ubc_photo_alt: ""
ubc_photo_credit: "Charlotte Fisher - UBC FES"
epfl_photo: "A7501051 2.jpg"
epfl_photo_alt: ""
epfl_photo_credit: "Adrien Buttier - EPFL"
---

## Research coverage

<section class="media-story" aria-labelledby="ubc-story-title">
  <div>
    <p class="media-outlet">UBC Forestry</p>
    <h3 id="ubc-story-title"><a href="https://forestry.ubc.ca/news/new-process-could-help-pulp-mills-unlock-more-value-from-wood/">New process could help pulp mills unlock more value from wood</a></h3>
    <p>How borate-assisted pulping could help mills recover lignin and hemicellulose for renewable products while producing strong fibres for papermaking.</p>
  </div>
  <figure>
    {% if page.ubc_photo and page.ubc_photo != "" %}
      <img src="{{ page.ubc_photo | relative_url }}" alt="{{ page.ubc_photo_alt | escape }}" loading="lazy">
      {% if page.ubc_photo_credit and page.ubc_photo_credit != "" %}
        <figcaption>{{ page.ubc_photo_credit | escape }}</figcaption>
      {% endif %}
    {% else %}
      <div class="media-photo-slot">Photo forthcoming</div>
    {% endif %}
  </figure>
</section>

<section class="media-story" aria-labelledby="epfl-story-title">
  <div>
    <p class="media-outlet">EPFL News</p>
    <h3 id="epfl-story-title"><a href="https://actu.epfl.ch/news/a-new-way-to-get-more-valuable-materials-from-wood/">A new way to get more valuable materials from wood</a></h3>
    <p>How temporary borate protection preserves lignin’s chemical reactivity during alkaline pulping, opening up uses in adhesives and other materials.</p>
  </div>
  <figure>
    {% if page.epfl_photo and page.epfl_photo != "" %}
      <img src="{{ page.epfl_photo | relative_url }}" alt="{{ page.epfl_photo_alt | escape }}" loading="lazy">
      {% if page.epfl_photo_credit and page.epfl_photo_credit != "" %}
        <figcaption>{{ page.epfl_photo_credit | escape }}</figcaption>
      {% endif %}
    {% else %}
      <div class="media-photo-slot">Photo forthcoming</div>
    {% endif %}
  </figure>
</section>

<style>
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
