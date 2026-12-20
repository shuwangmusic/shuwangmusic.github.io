---
layout: page
permalink: /Paper/
title: Paper
description:
nav: true
nav_order: 2
---

<style>
  /* Always reserve scrollbar space so the navbar does not shift between short and long pages. */
  html { overflow-y: scroll; }
  /* Hide the empty left column for venue labels (abbr) and let each paper use the full width. */
  .publications .abbr { display: none !important; }
  .publications .col-sm-8 { flex: 0 0 100% !important; max-width: 100% !important; width: 100% !important; }
  /* Sparse Sounds author line: plain text, no underline on my name. */
  #wang2024sparse .author em { border-bottom: none !important; text-decoration: none !important; font-style: normal; }
  /* Master's thesis entry: show the title, the "Supervised by" note and the PDF button (hide author name and year). */
  #wang2024thesis .author, #wang2024thesis > .periodical:nth-child(3) { display: none !important; }
  /* Course projects: show e.g. "University of Oxford, Supervised by Prof. Shiwei Liu, May 2024" on one line
     (the theme puts the note on its own line below the date).
     To add another entry, add its ID (e.g. #wang2026example) to every selector below. */
  #wang2025solaris, #wang2024pegasos, #wang2024westnile { display: flex !important; flex-wrap: wrap; }
  #wang2025solaris > *, #wang2024pegasos > *, #wang2024westnile > * { flex: 0 0 100%; order: 10; }
  #wang2025solaris > .title, #wang2024pegasos > .title, #wang2024westnile > .title { order: 1; }
  #wang2025solaris > .author, #wang2024pegasos > .author, #wang2024westnile > .author { order: 2; }
  #wang2025solaris > .periodical:nth-child(4), #wang2024pegasos > .periodical:nth-child(4), #wang2024westnile > .periodical:nth-child(4) { order: 3; flex: 0 0 auto; }
  #wang2025solaris > .periodical:nth-child(3), #wang2024pegasos > .periodical:nth-child(3), #wang2024westnile > .periodical:nth-child(3) { order: 4; flex: 1 1 auto; }
  #wang2025solaris > .periodical:nth-child(3)::before, #wang2024pegasos > .periodical:nth-child(3)::before, #wang2024westnile > .periodical:nth-child(3)::before { content: ","; }
</style>

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography --group_by none --query @*[author~=Shu,keywords!=project] %}

</div>

<div style="height: 2rem;"></div>

## Project

<div class="publications">

{% bibliography --group_by none --query @*[author~=Shu,keywords=project] %}

</div>

<!-- Mobi project demo video (file: assets/video/mobi.mp4) -->
<!-- To change the size, edit max-width below (e.g. 500px smaller, 800px bigger, 100% full width). -->

<video src="{{ '/assets/video/mobi.mp4' | relative_url }}" poster="{{ '/assets/video/mobi_poster.jpg' | relative_url }}"
  controls muted playsinline preload="metadata"
  style="display: block; width: 100%; max-width: 600px; border-radius: 6px; border: 1px solid rgba(0,0,0,0.1); margin-top: 0.5rem;"></video>
