---
layout: page
permalink: /beyond-math/
title: beyond math
description: Places I have been and moments I have enjoyed outside the office. Click a photo to enlarge it.
nav: true
nav_order: 5
---

<!-- Photos and captions are listed in _data/gallery.yml. Edit that file to add or remove photos. -->

<style>
  .g-grid { display: grid; gap: 0.75rem; margin-bottom: 2rem; }
  .g-people { grid-template-columns: repeat(auto-fill, minmax(170px, 1fr)); }
  .g-places { grid-template-columns: repeat(auto-fill, minmax(110px, 1fr)); gap: 0.4rem; }
  .g-item { margin: 0; }
  .g-item img { width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 6px; cursor: zoom-in; display: block;
    transition: transform .15s, box-shadow .15s; }
  .g-item img:hover { transform: scale(1.02); box-shadow: 0 4px 12px rgba(0,0,0,.25); }
  .g-item figcaption { font-size: 0.8rem; line-height: 1.35; margin-top: 0.35rem; color: var(--global-text-color-light); }
  #g-view { border: 0; padding: 0; background: transparent; max-width: 95vw; max-height: 95vh; }
  #g-view::backdrop { background: rgba(0,0,0,.85); }
  #g-view img { max-width: 92vw; max-height: 82vh; display: block; margin: auto; border-radius: 6px; }
  #g-view .g-cap { color: #eee; text-align: center; font-size: 0.9rem; margin-top: 0.5rem; max-width: 92vw; }
  #g-view .g-cap a { color: #9cf; }
  #g-close { position: fixed; top: 12px; right: 18px; font-size: 2rem; color: #fff; background: none; border: 0; cursor: pointer; }
</style>

{% assign base = '/assets/img/gallery/' %}

### People and Conferences

<div class="g-grid g-people">
{% for p in site.data.gallery.people %}
  {% assign small = p.file | split: '.' | first | append: '-480.webp' %}
  <figure class="g-item">
    <img src="{{ base | append: small | relative_url }}" data-full="{{ base | append: p.file | relative_url }}" alt="{{ p.caption | markdownify | strip_html | strip }}" loading="lazy" onerror="this.onerror=null;this.src=this.dataset.full">
    <figcaption>{{ p.caption | markdownify | remove: '<p>' | remove: '</p>' }}</figcaption>
  </figure>
{% endfor %}
</div>

### Places

<div class="g-grid g-places">
{% for p in site.data.gallery.places %}
  {% assign small = p.file | split: '.' | first | append: '-480.webp' %}
  <figure class="g-item" title="{{ p.caption | markdownify | strip_html | strip }}">
    <img src="{{ base | append: small | relative_url }}" data-full="{{ base | append: p.file | relative_url }}" alt="{{ p.caption | markdownify | strip_html | strip }}" loading="lazy" onerror="this.onerror=null;this.src=this.dataset.full" data-cap="{{ p.caption | markdownify | remove: '<p>' | remove: '</p>' | escape }}">
  </figure>
{% endfor %}
</div>

<dialog id="g-view">
  <button id="g-close" aria-label="Close">&times;</button>
  <img alt="">
  <div class="g-cap"></div>
</dialog>

<script>
  (function () {
    const d = document.getElementById("g-view"), im = d.querySelector("img"), cap = d.querySelector(".g-cap");
    document.querySelectorAll(".g-item img").forEach((t) => {
      t.addEventListener("click", () => {
        im.src = t.dataset.full;
        im.alt = t.alt;
        const fc = t.parentElement.querySelector("figcaption");
        cap.innerHTML = fc ? fc.innerHTML : t.dataset.cap || "";
        d.showModal();
      });
    });
    document.getElementById("g-close").onclick = () => d.close();
    d.addEventListener("click", (e) => { if (e.target === d) d.close(); });
  })();
</script>
