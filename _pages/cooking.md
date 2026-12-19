---
layout: page
title: Cooking
permalink: /cooking/
description:
nav: true
nav_order: 4
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playwrite+IT+Moderna:wght@200&display=swap" rel="stylesheet">

<style>
  /* Always reserve scrollbar space so the navbar does not shift between short and long pages. */
  html { overflow-y: scroll; }
  /* Intro text under the page title: Playwrite IT Moderna (light), a simple cursive with even stroke width. */
  .cooking-intro { font-family: "Playwrite IT Moderna", cursive; font-weight: 200; font-size: 1.05rem; line-height: 2; opacity: 0.9; margin-bottom: 2rem; }
  /* Same section style as the Music page: title with a thick line, italic description. */
  .work { margin-bottom: 3.5rem; }
  .work h2 {
    font-size: 1.6rem;
    font-weight: 400;
    padding-bottom: 0.35rem;
    border-bottom: 3px solid var(--global-text-color);
    margin-bottom: 1rem;
  }
  .work .desc { font-style: italic; opacity: 0.8; margin-bottom: 1rem; }
  /* Photo grid: 3 per row on wide screens, 2 on narrow screens. */
  .dish-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.25rem; }
  @media (max-width: 576px) { .dish-grid { grid-template-columns: repeat(2, 1fr); } }
  .dish { margin: 0; }
  .dish img { width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 4px; display: block; }
  .dish figcaption { margin-top: 0.4rem; font-size: 0.95rem; text-align: center; }
</style>

<p class="cooking-intro">
  Cooking can be viewed as experimenting with various materials or elements that can randomly sparkle with each other, and then they are flavored and chemical actioned harmoniously.
</p>

<div class="work">
  <div class="dish-grid">
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/braised_pork_belly.jpg' | relative_url }}" alt="Braised Pork Belly" loading="lazy">
    <figcaption>Braised Pork Belly</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/braised_ribbonfish.jpg' | relative_url }}" alt="Braised Ribbonfish" loading="lazy">
    <figcaption>Braised Ribbonfish</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/pork_rib_lotus_corn_soup.jpg' | relative_url }}" alt="Pork Rib Lotus Corn Soup" loading="lazy">
    <figcaption>Pork Rib Lotus Corn Soup</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/fried_basa.jpg' | relative_url }}" alt="Fried Basa" loading="lazy">
    <figcaption>Fried Basa</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/fried_black_peper_salmon.jpg' | relative_url }}" alt="Fried Black Peper Salmon" loading="lazy">
    <figcaption>Fried Black Peper Salmon</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/shrimp_tofu_soup.jpg' | relative_url }}" alt="Shrimp Tofu Soup" loading="lazy">
    <figcaption>Shrimp Tofu Soup</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/brasied_pork_knuckle.jpg' | relative_url }}" alt="Brasied Pork Knuckle" loading="lazy">
    <figcaption>Brasied Pork Knuckle</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/korean_hot_pot.jpg' | relative_url }}" alt="Korean Hot Pot" loading="lazy">
    <figcaption>Korean Hot Pot</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/butter_chicken.jpg' | relative_url }}" alt="Butter Chicken" loading="lazy">
    <figcaption>Butter Chicken</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/onion_beef_combo.jpg' | relative_url }}" alt="Onion Beef Combo" loading="lazy">
    <figcaption>Onion Beef Combo</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/garlic_shrimp.jpg' | relative_url }}" alt="Garlic Shrimp" loading="lazy">
    <figcaption>Garlic Shrimp</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/bbq_octopus.jpg' | relative_url }}" alt="BBQ Octopus" loading="lazy">
    <figcaption>BBQ Octopus</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/chicken_soup.jpg' | relative_url }}" alt="Chicken Soup" loading="lazy">
    <figcaption>Chicken Soup</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/vegetable_pasta.jpg' | relative_url }}" alt="Vegetable Pasta" loading="lazy">
    <figcaption>Vegetable Pasta</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/elgplant_noodles.jpg' | relative_url }}" alt="Elgplant Noodles" loading="lazy">
    <figcaption>Elgplant Noodles</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/steam_mussel.jpg' | relative_url }}" alt="Steam Mussel" loading="lazy">
    <figcaption>Steam Mussel</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/zhajiangmian.jpg' | relative_url }}" alt="Zhajiangmian" loading="lazy">
    <figcaption>Zhajiangmian</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/green_onion_lamb.jpg' | relative_url }}" alt="Green Onion Lamb" loading="lazy">
    <figcaption>Green Onion Lamb</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/beef_back_pepper_pasta.jpg' | relative_url }}" alt="Beef Back Pepper Pasta" loading="lazy">
    <figcaption>Beef Back Pepper Pasta</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/cauliflower_with_meat.jpg' | relative_url }}" alt="Cauliflower with meat" loading="lazy">
    <figcaption>Cauliflower with meat</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/creamy_garlic_black_tiger_shrimp.jpg' | relative_url }}" alt="Creamy Garlic Black Tiger Shrimp" loading="lazy">
    <figcaption>Creamy Garlic Black Tiger Shrimp</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/stew_beef_with_tomatoes.jpg' | relative_url }}" alt="Stew Beef with Tomatoes" loading="lazy">
    <figcaption>Stew Beef with Tomatoes</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/miso_soup.jpg' | relative_url }}" alt="Miso Soup" loading="lazy">
    <figcaption>Miso Soup</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/lamb_scorpion_soup.jpg' | relative_url }}" alt="Lamb Scorpion Soup" loading="lazy">
    <figcaption>Lamb Scorpion Soup</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/lemon_cod.jpg' | relative_url }}" alt="Lemon Cod" loading="lazy">
    <figcaption>Lemon Cod</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/spicy_fried_clam.jpg' | relative_url }}" alt="Spicy Fried Clam" loading="lazy">
    <figcaption>Spicy Fried Clam</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/chicken_noodles_soup.jpg' | relative_url }}" alt="Chicken Noodles Soup" loading="lazy">
    <figcaption>Chicken Noodles Soup</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/diy_sandwiches.jpg' | relative_url }}" alt="DIY Sandwiches" loading="lazy">
    <figcaption>DIY Sandwiches</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/spinach_shrimp.jpg' | relative_url }}" alt="Spinach Shrimp" loading="lazy">
    <figcaption>Spinach Shrimp</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/garlic_cod.jpg' | relative_url }}" alt="Garlic Cod" loading="lazy">
    <figcaption>Garlic Cod</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/roast_beef.jpg' | relative_url }}" alt="Roast Beef" loading="lazy">
    <figcaption>Roast Beef</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/new_zealand_lamb.jpg' | relative_url }}" alt="New Zealand Lamb" loading="lazy">
    <figcaption>New Zealand Lamb</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/korean_korn_cheese.jpg' | relative_url }}" alt="Korean Korn Cheese" loading="lazy">
    <figcaption>Korean Korn Cheese</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/bbq_rib.jpg' | relative_url }}" alt="BBQ rib" loading="lazy">
    <figcaption>BBQ rib</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/chorizo_pepper_pasta.jpg' | relative_url }}" alt="Chorizo Pepper Pasta" loading="lazy">
    <figcaption>Chorizo Pepper Pasta</figcaption>
  </figure>
  <figure class="dish">
    <img src="{{ '/assets/img/cooking/fried_tomatoes_and_eggs.jpg' | relative_url }}" alt="Fried Tomatoes and Eggs" loading="lazy">
    <figcaption>Fried Tomatoes and Eggs</figcaption>
  </figure>
  </div>
</div>
