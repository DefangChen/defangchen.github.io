---
layout: page
permalink: /collabs/
title: ℂollaborators
description: Working together on generative diffusion models # shown in small text under the heading
nav_title: '\(\mathbb{C}\mathrm{ollabs}\)' # navbar label only, typeset by MathJax; "ollabs" sits inside the math so it appears with the ℂ
nav: true
nav_order: 8 # after ℙ (7), before 𝕊cience (9)
_styles: >
  .collab-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1.5rem;
  }
  .collab-row {
    margin-top: 0.75rem; /* a later row of cards: same spacing as the gap between cards */
  }
  .collab-card {
    display: block;
    padding: 0.5rem 1rem;
    border: 1px solid var(--global-divider-color);
    border-left: 3px solid var(--berkeley-gold);
    border-radius: 0.5rem;
    background-color: var(--global-card-bg-color);
    transition: box-shadow 0.2s ease, transform 0.2s ease;
  }
  .collab-card.ub {
    border-left-color: #005bbb; /* University at Buffalo blue; Zhejiang University cards keep the gold */
  }
  .collab-card.berkeley {
    border-left-color: #00a598; /* teal, for UC Berkeley */
  }
  a.collab-card:hover {
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
    transform: translateY(-2px);
    text-decoration: none;
  }
  .collab-name {
    display: block;
    font-size: 1.05rem;
    font-weight: 500;
    color: var(--global-theme-color);
  }
  .collab-info {
    display: block;
    font-size: 0.9rem;
    color: var(--global-text-color-light);
  }
---

<!--
  One card per collaborator, in the order shown, in three rows: Zhejiang University, then
  UC Berkeley, then all other universities. Each university has its own accent color.
  Each card is as wide as its text and links to the collaborator's Google Scholar profile.
  To add someone, copy an <a class="collab-card"> block into the right row.
  A collaborator without a profile link yet gets a <div class="collab-card"> instead of an <a>,
  so the card is not clickable and does not lift on hover.
-->

<!-- Zhejiang University -->
<div class="collab-grid">
  <a class="collab-card" href="https://scholar.google.com/citations?user=PR0YPk4AAAAJ" title="Zhenyu Zhou on Google Scholar">
    <span class="collab-name">Zhenyu Zhou</span>
    <span class="collab-info">PhD at Zhejiang University, 2023–2028</span>
  </a>
  <a class="collab-card" href="https://scholar.google.com/citations?user=odJ72gIAAAAJ&hl=en" title="Zheyuan Zhan on Google Scholar">
    <span class="collab-name">Zheyuan Zhan</span>
    <span class="collab-info">PhD at Zhejiang University, 2023–2028</span>
  </a>
</div>

<!-- UC Berkeley -->
<div class="collab-grid collab-row">
  <div class="collab-card berkeley">
    <span class="collab-name">Yanping Li</span>
    <span class="collab-info">PhD at UC Berkeley</span>
  </div>
</div>

<!-- Other universities -->
<div class="collab-grid collab-row">
  <a class="collab-card ub" href="https://scholar.google.com/citations?user=HcQtx-4AAAAJ" title="Mahesh Bhosale on Google Scholar">
    <span class="collab-name">Mahesh Bhosale</span>
    <span class="collab-info">PhD at University at Buffalo</span>
  </a>
</div>
