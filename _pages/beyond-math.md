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
  #g-view img { max-width: 92vw; max-height: 78vh; display: block; margin: auto; border-radius: 6px; }
  #g-view .g-cap { color: #eee; text-align: center; font-size: 0.9rem; margin-top: 0.5rem; max-width: 92vw; }
  #g-view .g-cap a { color: #9cf; }
  #g-close { position: fixed; top: 10px; right: 14px; font-size: 1.6rem; color: #fff; background: rgba(0,0,0,.45); border: 0; cursor: pointer; z-index: 10; width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px); transition: background .2s; }
  #g-close:hover { background: rgba(255,255,255,.2); }
  .g-nav { position: fixed; top: 50%; transform: translateY(-50%); border: 0; cursor: pointer; z-index: 10; background: rgba(0,0,0,.35); backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px); border-radius: 50%; width: 48px; height: 48px; display: flex; align-items: center; justify-content: center; transition: background .2s, transform .2s; padding: 0; }
  .g-nav:hover { background: rgba(255,255,255,.18); }
  .g-nav:active { transform: translateY(-50%) scale(.9); }
  .g-nav svg { width: 22px; height: 22px; stroke: #fff; fill: none; stroke-width: 2.5; stroke-linecap: round; stroke-linejoin: round; }
  #g-prev { left: 10px; }
  #g-next { right: 10px; }
  @media (max-width: 600px) {
    .g-nav { width: 42px; height: 42px; background: rgba(0,0,0,.5); }
    .g-nav svg { width: 20px; height: 20px; }
    #g-prev { left: 6px; }
    #g-next { right: 6px; }
    #g-close { top: 8px; right: 8px; width: 36px; height: 36px; font-size: 1.4rem; }
  }
  #g-counter { position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%); color: rgba(255,255,255,.6); font-size: 0.8rem; z-index: 10; }
</style>

{% assign base = '/assets/img/gallery/' %}

### People and Conferences

<div class="g-grid g-people">
{% for p in site.data.gallery.people %}
  {% assign small = p.file | split: '.' | first | append: '-480.webp' %}
  {% assign cap_text = p.caption | strip %}
  <figure class="g-item">
    <img src="{{ base | append: small | relative_url }}" data-full="{{ base | append: p.file | relative_url }}" alt="{{ cap_text }}" loading="lazy" onerror="this.onerror=null;this.src=this.dataset.full">
    {% if cap_text != "" %}<figcaption>{{ p.caption | markdownify | remove: '<p>' | remove: '</p>' }}</figcaption>{% endif %}
  </figure>
{% endfor %}
</div>

### Adventures with Friends

<div class="g-grid g-people">
{% for p in site.data.gallery.smoky_mountain_trip %}
  {% assign small = p.file | split: '.' | first | append: '-480.webp' %}
  {% assign cap_text = p.caption | strip %}
  <figure class="g-item">
    <img src="{{ base | append: small | relative_url }}" data-full="{{ base | append: p.file | relative_url }}" alt="{{ cap_text }}" loading="lazy" onerror="this.onerror=null;this.src=this.dataset.full">
    {% if cap_text != "" %}<figcaption>{{ p.caption | markdownify | remove: '<p>' | remove: '</p>' }}</figcaption>{% endif %}
  </figure>
{% endfor %}
</div>

### Near and Dear

<div class="g-grid g-people">
{% for p in site.data.gallery.near_and_dear %}
  {% assign small = p.file | split: '.' | first | append: '-480.webp' %}
  {% assign cap_text = p.caption | strip %}
  <figure class="g-item">
    <img src="{{ base | append: small | relative_url }}" data-full="{{ base | append: p.file | relative_url }}" alt="{{ cap_text }}" loading="lazy" onerror="this.onerror=null;this.src=this.dataset.full">
    {% if cap_text != "" %}<figcaption>{{ p.caption | markdownify | remove: '<p>' | remove: '</p>' }}</figcaption>{% endif %}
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
  <button id="g-prev" class="g-nav" aria-label="Previous"><svg viewBox="0 0 24 24"><polyline points="15 18 9 12 15 6"/></svg></button>
  <button id="g-next" class="g-nav" aria-label="Next"><svg viewBox="0 0 24 24"><polyline points="9 6 15 12 9 18"/></svg></button>
  <img alt="">
  <div class="g-cap"></div>
  <div id="g-counter"></div>
</dialog>

<script>
  (function () {
    const d = document.getElementById("g-view"), im = d.querySelector("img"), cap = d.querySelector(".g-cap"), ctr = document.getElementById("g-counter");
    const all = Array.from(document.querySelectorAll(".g-item img"));
    let cur = 0;
    function show(i) {
      cur = i;
      const t = all[i];
      im.src = t.dataset.full;
      im.alt = t.alt;
      const fc = t.parentElement.querySelector("figcaption");
      cap.innerHTML = fc ? fc.innerHTML : t.dataset.cap || "";
      ctr.textContent = (i + 1) + " / " + all.length;
    }
    function prev() { show((cur - 1 + all.length) % all.length); }
    function next() { show((cur + 1) % all.length); }
    all.forEach((t, i) => { t.addEventListener("click", () => { show(i); d.showModal(); }); });
    document.getElementById("g-prev").onclick = (e) => { e.stopPropagation(); prev(); };
    document.getElementById("g-next").onclick = (e) => { e.stopPropagation(); next(); };
    document.getElementById("g-close").onclick = () => d.close();
    d.addEventListener("click", (e) => { if (e.target === d) d.close(); });
    d.addEventListener("keydown", (e) => {
      if (e.key === "ArrowLeft") prev();
      else if (e.key === "ArrowRight") next();
      else if (e.key === "Escape") d.close();
    });
    let tx = 0;
    d.addEventListener("touchstart", (e) => { tx = e.changedTouches[0].clientX; }, { passive: true });
    d.addEventListener("touchend", (e) => {
      const dx = e.changedTouches[0].clientX - tx;
      if (dx > 50) prev();
      else if (dx < -50) next();
    }, { passive: true });
  })();
</script>
