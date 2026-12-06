---
layout: page
permalink: /turning-pages/
title: 𝕊cience
nav_title: '\(\mathbb{S}\mathrm{cience}\)' # navbar label only, typeset by MathJax; "cience" sits inside the math so it appears with the 𝕊
nav: true
nav_order: 9
_styles: >
  .tp-timeline {
    list-style: none;
    margin: 2rem 0 0 0.4rem;
    padding: 0 0 0 1.6rem;
    border-left: 2px solid var(--global-divider-color);
  }
  .tp-episode {
    position: relative;
    margin-bottom: 2rem;
  }
  .tp-episode::before {
    content: "";
    position: absolute;
    left: calc(-1.6rem - 7px);
    top: 1.15rem;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: var(--berkeley-gold);
    box-shadow: 0 0 0 3px var(--global-bg-color);
  }
  .tp-card {
    border: 1px solid var(--global-divider-color);
    border-left: 3px solid var(--berkeley-gold);
    border-radius: 0.5rem;
    padding: 0.85rem 1.1rem 0.95rem;
    background-color: var(--global-card-bg-color);
    transition: box-shadow 0.2s ease, transform 0.2s ease;
  }
  .tp-card:hover {
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
    transform: translateY(-2px);
  }
  .tp-head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 1rem;
    font-size: 0.85rem;
    letter-spacing: 0.08em;
    color: var(--global-text-color-light);
  }
  .tp-year {
    font-size: 1.35rem;
    font-weight: 500;
    letter-spacing: 0.04em;
    color: var(--global-text-color);
  }
  .tp-card h2 {
    font-size: 1.25rem;
    font-weight: 500;
    margin: 0.2rem 0 0.1rem;
  }
  .tp-card p {
    margin-bottom: 0.4rem;
  }
  .tp-original {
    font-style: italic;
    color: var(--global-text-color-light);
  }
  .tp-meta {
    font-size: 0.9rem;
    color: var(--global-text-color-light);
  }
  .tp-watch {
    display: inline-block;
    margin-top: 0.3rem;
    padding: 0.15rem 0.85rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    font-size: 0.85rem;
  }
---

<!--
  Turning Pages series index. Episodes come from _data/turning_pages.yml, a copy of
  episodes.yml in the series folder; each episode page is copied unchanged into turning-pages/.
-->

<ol class="tp-timeline">
{%- assign episodes = site.data.turning_pages | sort: "year" -%}
{%- for ep in episodes %}
  <li class="tp-episode">
    <article class="tp-card">
      <div class="tp-head">
        <span class="tp-year">{{ ep.year }}</span>
        <span class="tp-duration">running time {{ ep.duration }}</span>
      </div>
      <h2><a href="{{ ep.url | relative_url }}">{{ ep.title }}</a></h2>
      <p class="tp-original">{{ ep.original_title }}</p>
      <p class="tp-meta">{{ ep.author }} · {{ ep.place }} · {{ ep.field }}</p>
      <p>{{ ep.summary }}</p>
      <a class="tp-watch" href="{{ ep.url | relative_url }}">Watch the film →</a>
    </article>
  </li>
{%- endfor %}
</ol>
