---
layout: page
title: Music
permalink: /music/
description: Where logic meets aesthetics...
nav: true
nav_order: 3
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playwrite+IT+Moderna:wght@200&display=swap" rel="stylesheet">

<style>
  /* Always reserve scrollbar space so the navbar does not shift between short and long pages. */
  html { overflow-y: scroll; }
  /* "Where logic meets aesthetics..." under the page title: same cursive font as the Cooking intro. */
  .post-description { font-family: "Playwrite IT Moderna", cursive; font-weight: 200; font-size: 1.05rem; line-height: 2; }
  /* Layout for the music works: title with a thick line, italic description, videos below. */
  .work { margin-bottom: 3.5rem; }
  .work h2 {
    font-size: 1.6rem;
    font-weight: 400;
    padding-bottom: 0.35rem;
    border-bottom: 3px solid var(--global-text-color);
    margin-bottom: 1rem;
  }
  /* Title extras: <h2>Title <span class="sub">subtitle</span><span class="date">May 2026</span></h2> (date on the far right) */
  .work h2 { display: flex; align-items: baseline; flex-wrap: wrap; column-gap: 0.6rem; }
  .work h2 .sub, .work h2 .date { font-size: 1rem; opacity: 0.6; }
  .work h2 .date { margin-left: auto; }  /* pushes the date to the far right */
  /* Small caption under a video or image */
  .work .caption { font-size: 0.9rem; opacity: 0.7; margin-top: 0.4rem; }
  .work .desc { font-style: italic; opacity: 0.8; margin-bottom: 1rem; }
  /* Video size: change max-width (e.g. 500px smaller, 800px bigger). */
  .work .media { max-width: 600px; margin-bottom: 1.5rem; }
  .work video, .work img { display: block; width: 100%; border-radius: 4px; }
  .work .yt { position: relative; width: 100%; padding-top: 56.25%; }
  .work .yt iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; border-radius: 4px; }
</style>

<!-- ============================== GROUP PHOTO ============================== -->
<div class="work">
  <div class="media">
    <img src="{{ '/assets/img/music/performance_group.jpg' | relative_url }}" alt="Music projects performance group photo" loading="lazy">
  </div>
</div>

<!-- ============================== UNE JOURNÉE ============================== -->
<div class="work">
  <h2>Une Journée <span class="sub">In Collaboration with Distinguished Recorder Artist Toshiya Suzuki</span><span class="date">May 2026</span></h2>
  <p class="desc">Inspired by the Japanese artist Yoko Ono, my work explores how music can be intertwined with daily life. Humans perceive the world through diverse sensory perspectives. In my piece <em>Une journée</em>, I compose five movements that reflect different emotions shaping our experience of the world, capturing how these shifting sensations unfold throughout a day.</p>
  <div class="media">
    <video src="{{ '/assets/video/music/une_journee.mp4' | relative_url }}" poster="{{ '/assets/video/music/une_journee_poster.jpg' | relative_url }}"
      controls playsinline preload="metadata"></video>
    <p class="caption">Performed by Toshiya Suzuki, Wu Hall, UC Berkeley</p>
  </div>
</div>

<!-- ============================== TOUCH ============================== -->
<div class="work">
  <h2>TOUCH</h2>
  <p class="desc">Interactive works drawing inspiration from the TOUCH sense</p>
  <div class="media">
    <div class="yt">
      <iframe src="https://www.youtube-nocookie.com/embed/VfTtdGZ5RKc" title="TOUCH" loading="lazy"
        allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
    </div>
  </div>

  <p class="desc">A composed audio and pre-processed video mixture between hand and water waves by using MaxMSP &amp; Jitter</p>
  <div class="media">
    <video src="{{ '/assets/video/music/touch_water.mp4' | relative_url }}" poster="{{ '/assets/video/music/touch_water_poster.jpg' | relative_url }}"
      controls playsinline preload="metadata"></video>
  </div>
</div>

<!-- ============================== GEOMETRY ============================== -->
<div class="work">
  <h2>GEOMETRY – Six Slices of Pi</h2>
  <p class="desc">
    The audio is using the Math Pi 3.1415926... as notes and doing other audio effects and dancer triggering processing.<br>
    The visual is using the geometry polygon as an interpretation for the abstract geometry feeling.<br>
    The dancer's movements also been choreographed with the 'geometric' feeling with certain rhythms and flows...
  </p>
  <div class="media">
    <video src="{{ '/assets/video/music/geometry.mp4' | relative_url }}" poster="{{ '/assets/video/music/geometry_poster.jpg' | relative_url }}"
      controls playsinline preload="metadata"></video>
  </div>
  <div class="media">
    <div class="yt">
      <iframe src="https://www.youtube-nocookie.com/embed/FnrJZbGUnFI" title="GEOMETRY – Six Slices of Pi" loading="lazy"
        allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
    </div>
  </div>
</div>

<!-- ============================== SATURN ============================== -->
<div class="work">
  <h2>Saturn – Unity Programming with Music</h2>
  <p class="desc">
    Interactive piece with audio and video triggering and processing with Max/MSP, Unity, Kinect Controlled Artistic Sensing System (KiCASS).
    The visual scene has been created with Saturn storm by using Unity Particle Systems.
    The audio and dancer also create the 'Aliens' Saturn atmosphere. This is a Saturn storm adventure!!
  </p>
  <div class="media" style="max-width: 280px;">
    <img src="{{ '/assets/img/music/saturn.jpg' | relative_url }}" alt="Saturn storm" loading="lazy">
  </div>
  <div class="media">
    <video src="{{ '/assets/video/music/saturn.mp4' | relative_url }}" poster="{{ '/assets/video/music/saturn_poster.jpg' | relative_url }}"
      controls playsinline preload="metadata"></video>
  </div>
  <div class="media">
    <div class="yt">
      <iframe src="https://www.youtube-nocookie.com/embed/pTkXEfe7tCI" title="Saturn" loading="lazy"
        allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
    </div>
  </div>
</div>

<!-- ============================== FESTIVAL POSTERS ============================== -->
<div class="work">
  <!-- Festival posters, side by side -->
  <div class="media" style="display: flex; gap: 1rem;">
    <img src="{{ '/assets/img/music/poster_shortfusebang_2022.jpg' | relative_url }}" alt="ShortFuseBANG! Festival poster, April 20, 2022" loading="lazy" style="width: calc(50% - 0.5rem); min-width: 0;">
    <img src="{{ '/assets/img/music/poster_winterbang_2019.jpg' | relative_url }}" alt="WinterBang! Festival poster, December 11, 2019" loading="lazy" style="width: calc(50% - 0.5rem); min-width: 0;">
  </div>
</div>

<!-- ============================== UBC WOMEN'S CHORUS ============================== -->
<div class="work">
  <h2>Soprano 1 Singer – UBC Women's Chorus Concert</h2>
  <p class="desc">Participated in solo performances as well as group performances of a wide variety of music pieces.</p>
  <div class="media">
    <img src="{{ '/assets/img/music/ubc_womens_chorus.jpg' | relative_url }}" alt="UBC Women's Chorus concert" loading="lazy">
  </div>
</div>
