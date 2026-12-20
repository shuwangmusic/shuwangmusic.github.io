---
layout: about
title: About
permalink: /

profile:
  align: right
  image: shu_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >

# news / selected publications are placed manually in the body below,
# so that "Interests" can come after them. Keep these switched off here.
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

<style>
  /* Always reserve scrollbar space so the navbar does not shift between short and long pages. */
  html { overflow-y: scroll; }
  /* Show the first name in the page title at normal weight (the theme makes it bold). */
  .post-title .font-weight-bold { font-weight: inherit !important; }
  /* Size of the social icons (email, LinkedIn) at the bottom. The theme default is 4rem. */
  .social .contact-icons { font-size: 2.5rem !important; }
</style>

<!-- Tells search engines this page is about a person (Shu Wang at UC Berkeley). Not shown on the page. -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Shu Wang",
  "url": "https://shuwangmusic.github.io/",
  "image": "https://shuwangmusic.github.io/assets/img/shu_pic.jpg",
  "jobTitle": "Ph.D. Student in Music Composition",
  "description": "Shu Wang is a Ph.D. student in Music Composition at UC Berkeley, affiliated with CNMAT, working on music style transfer, spatial audio, and music technology.",
  "email": "mailto:shuwang@berkeley.edu",
  "affiliation": [
    { "@type": "CollegeOrUniversity", "name": "University of California, Berkeley", "alternateName": "UC Berkeley", "url": "https://www.berkeley.edu" },
    { "@type": "ResearchOrganization", "name": "Center for New Music and Audio Technologies (CNMAT)", "url": "https://cnmat.berkeley.edu" }
  ],
  "alumniOf": [
    { "@type": "CollegeOrUniversity", "name": "University of Oxford", "url": "https://www.ox.ac.uk" },
    { "@type": "CollegeOrUniversity", "name": "University of British Columbia", "url": "https://www.ubc.ca" }
  ],
  "knowsAbout": ["Music composition", "Music style transfer", "Spatial audio", "Computer music", "Music AI"],
  "sameAs": ["https://www.linkedin.com/in/shu-wang-ab906819a", "https://www.instagram.com/shu_ww_/"]
}
</script>

Hello! I'm Shu🌲, a Ph.D. student in Music Composition at UC Berkeley, affiliated with the <a href="https://cnmat.berkeley.edu" target="_blank" rel="noopener">Center for New Music and Audio Technologies (CNMAT)</a>. I am fortunate to be working under the supervision of <a href="https://music.berkeley.edu/people/carmine-emanuele-cella" target="_blank" rel="noopener">Prof. Carmine Cella</a>. Previously, I studied at the University of Oxford and the University of British Columbia with <a href="https://music.ubc.ca/profile/keith-hamel/" target="_blank" rel="noopener">Prof. Keith Hamel</a> and <a href="https://music.ubc.ca/profile/robert-pritchard/" target="_blank" rel="noopener">Prof. Bob Pritchard</a> (Dr.Bob!).

My research interests include music style transfer, spatial audio design, creative music composition, immersive music technology, and artistic collaborations. I play the violin, piano, and bongo drums, and I am also a traditional Chinese soprano singer. Additionally, I love collecting musical instruments! If you share similar research interests, feel free to reach out via email (shuwang@berkeley.edu) or Instagram (@shu_ww_). I'd love to connect!

{% comment %} News and selected publications are turned off for now.
To show them again, delete this line and the matching "endcomment" line below.

<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">news</a></h2>
{% include news.liquid limit=true %}

<h2><a href="{{ '/Paper/' | relative_url }}" style="color: inherit">selected publications</a></h2>
{% include selected_papers.liquid %}
{% endcomment %}

<div style="height: 6rem;"></div>

## Education

<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>Ph.D. in Music Composition</strong><br>University of California, Berkeley · Berkeley, CA</div>
  <div style="white-space: nowrap; opacity: 0.7;">2025 – Present</div>
</div>
<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>M.Sc. in Mathematical Modelling and Scientific Computing</strong><br>University of Oxford, Kellogg College · Oxford, UK</div>
  <div style="white-space: nowrap; opacity: 0.7;">2023 – 2024</div>
</div>
<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>B.Sc., Major in Mathematics and Major in Computer Science; Minor in Music Technology</strong><br>University of British Columbia · Vancouver, BC</div>
  <div style="white-space: nowrap; opacity: 0.7;">2018 – 2023</div>
</div>

<div style="height: 3rem;"></div>

## Work Experience

<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>Graduate Student Researcher</strong><br>University of California, Berkeley · Berkeley, CA<br><span style="opacity: 0.85;">Supervising undergraduate student research projects</span></div>
  <div style="white-space: nowrap; opacity: 0.7;">Aug 2026 – Present</div>
</div>
<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>Undergraduate Research Assistant, Computer Science</strong><br>Optimization Lab, University of British Columbia · Supervisor: <a href="https://www.cs.ubc.ca/~schmidtm/" target="_blank" rel="noopener">Prof. Mark Schmidt</a></div>
  <div style="white-space: nowrap; opacity: 0.7;">May 2023 – Aug 2023</div>
</div>
<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>Undergraduate Research Assistant, Computer Science</strong><br>Generative AI Lab, University of British Columbia · Supervisor: <a href="https://www.cs.ubc.ca/~fwood/" target="_blank" rel="noopener">Prof. Frank Wood</a></div>
  <div style="white-space: nowrap; opacity: 0.7;">May 2023 – Aug 2023</div>
</div>
<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>Data Scientist Intern</strong><br><a href="https://jobs.rbc.com/ca/en/amplify" target="_blank" rel="noopener">Amplify</a>, Royal Bank of Canada · Toronto, ON<br><span style="opacity: 0.85;">Co-inventor, U.S. Patent <em>US12541577B2</em>: <em>Systems and Methods for Facilitating Client Authentication</em></span></div>
  <div style="white-space: nowrap; opacity: 0.7;">May 2022 – Aug 2022</div>
</div>
<div style="display: flex; justify-content: space-between; gap: 1rem; margin-bottom: 0.9rem;">
  <div><strong>Data Scientist Intern</strong><br>DNA Group, Royal Bank of Canada · Toronto, ON</div>
  <div style="white-space: nowrap; opacity: 0.7;">Jan 2021 – Aug 2021</div>
</div>

<div style="height: 3rem;"></div>

## Interests

Beyond my academic work, I enjoy cooking, exercising (yoga, Pilates, swimming, running, etc.), and exploring interesting philosophical ideas! I also like playing chess and other strategy board games (Go, Xiangqi, Chinese military chess, etc.). If you share any of these interests, let's play together sometime!
