---
title: "Biopolymers: From extraction to applications"
permalink: /research-draft-33/
author_profile: true
layout: single
---

<div class="research-page">
  <div class="research-intro">
    <p class="research-lead">My research connects biomass extraction with the design of renewable chemicals and materials.</p>
    <p>I investigate how fractionation and chemical modification shape the properties of biopolymers, using application requirements to guide process development. By combining experimental chemistry, modelling and sustainability assessment, I aim to develop efficient pathways from plant biomass to useful products.</p>
  </div>

  <section class="research-row" aria-labelledby="biomass-fractionation">
    <div class="research-copy">
      <h2 id="biomass-fractionation">Biomass fractionation</h2>
      <p>We develop flexible extraction strategies that preserve the chemical functionality of lignin and carbohydrates based on the intended use of the products.</p>
    </div>
    <figure>
      <img src="{{ '/images/1%20frac%20fig.png' | relative_url }}" alt="Illustration of biomass fractionation" decoding="async">
    </figure>
  </section>

  <section class="research-row" aria-labelledby="renewable-platform-chemicals">
    <div class="research-copy">
      <h2 id="renewable-platform-chemicals">Renewable platform chemicals</h2>
      <p>We explore selective functionalization and scalable catalytic conversion to produce chemical building blocks from biomass, such as sugar alcohols and non-edible carbohydrates.</p>
    </div>
    <figure>
      <img src="{{ '/images/2%20zeolite%20fig.png' | relative_url }}" alt="Illustration of zeolite catalysis for renewable platform chemicals" loading="lazy" decoding="async">
    </figure>
  </section>

  <section class="research-row" aria-labelledby="cellulosic-materials">
    <div class="research-copy">
      <h2 id="cellulosic-materials">Cellulosic materials</h2>
      <p>We construct process-property correlations to understand how emerging extraction strategies influence cellulose properties and how to exploit them.</p>
    </div>
    <figure>
      <img src="{{ '/images/3%20pulp.png' | relative_url }}" alt="Illustration of pulp and cellulosic materials" loading="lazy" decoding="async">
    </figure>
  </section>

  <section class="research-row" aria-labelledby="functional-lignin-materials">
    <div class="research-copy">
      <h2 id="functional-lignin-materials">Functional lignin materials</h2>
      <p>We give biobased materials additional properties to monetize the preserved lignin functionalities and structures in "lignin-first" fractionation.</p>
    </div>
    <figure>
      <img src="{{ '/images/4%20lignin.png' | relative_url }}" alt="Illustration of lignin and lignin-based materials" loading="lazy" decoding="async">
    </figure>
  </section>

  <section class="research-row" aria-labelledby="process-design-and-sustainability">
    <div class="research-copy">
      <h2 id="process-design-and-sustainability">Process design and sustainability</h2>
      <p>We integrate recyclability, biodegradability, techno-economic analysis and life-cycle assessment to guide product and process development.</p>
    </div>
    <figure>
      <img src="{{ '/images/5%20LCA.png' | relative_url }}" alt="Illustration of life-cycle assessment and sustainable process design" loading="lazy" decoding="async">
    </figure>
  </section>

  <p class="research-credit">Illustrations were partially enhanced with LLM, including ChatGPT.</p>
</div>

<style>
.research-page {
  --research-accent: #54836d;
  --research-rule: color-mix(in srgb, currentColor 16%, transparent);
  container-type: inline-size;
}

.research-page .research-intro {
  background: color-mix(in srgb, var(--research-accent) 10%, transparent);
  border-inline-start: 3px solid var(--research-accent);
  border-radius: 0 0.65rem 0.65rem 0;
  margin-block: 1.4rem 0.5rem;
  padding: clamp(1.1rem, 3vw, 1.65rem) clamp(1.1rem, 4vw, 2rem);
}

.research-page p {
  margin: 0;
  line-height: 1.7;
}

.research-page .research-lead {
  max-width: 48ch;
  margin-bottom: 0.6rem;
  font-size: 1.18em;
  font-weight: 600;
  line-height: 1.4;
}

.research-page .research-row {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(0, 3fr);
  gap: clamp(1.4rem, 4vw, 2.5rem);
  align-items: center;
  padding-block: clamp(1.5rem, 4vw, 2.5rem);
}

.research-page .research-row + .research-row {
  border-top: 1px solid var(--research-rule);
}

.research-page .research-copy h2 {
  margin: 0 0 0.6rem;
  padding: 0;
  border: 0;
  font-size: clamp(1.2rem, 2.1vw, 1.65rem);
  line-height: 1.2;
  text-wrap: balance;
}

.research-page .research-row figure {
  display: block;
  justify-self: center;
  width: 100%;
  max-width: 23.5rem;
  margin: 0;
}

.research-page .research-row img {
  display: block;
  width: 100%;
  height: auto;
  border: 1px solid var(--research-rule);
  border-radius: 0.6rem;
  box-sizing: border-box;
}

.research-page .research-credit {
  padding-top: 0.85rem;
  border-top: 1px solid var(--research-rule);
  font-size: 0.78em;
  opacity: 0.75;
}

@container (max-width: 32rem) {
  .research-page .research-row {
    grid-template-columns: 1fr;
    gap: 0.95rem;
  }

  .research-page .research-row figure {
    justify-self: start;
  }
}
</style>
