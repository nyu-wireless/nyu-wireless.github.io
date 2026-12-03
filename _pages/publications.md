---
title: "Publications & Software"
permalink: /publications/
eyebrow: "NYU WIRELESS"
intro: "Papers, simulation tools and research resources from NYU WIRELESS."
wide: true
# Each tile: title, summary, url, link text, image (in assets/images/publications/) and alt text.
tiles:
  - title: "Publications"
    summary: "A searchable library of NYU WIRELESS publications, with filters by research area and year and links to each paper."
    url: https://nyupublication-frosty-lake-3743.fly.dev/library
    link: "Browse publications"
    image: /assets/images/publications/publications.svg
    alt: "Illustration of a stack of research papers with a magnifying glass"
  - title: "NYUSIM"
    summary: "The NYU WIRELESS channel simulator. NYUSIM 4.0 in MATLAB covers 0.5&ndash;150 GHz, and NYUSIM 1.0 is available for ns-3."
    url: https://wireless.engineering.nyu.edu/nyusim/
    link: "Download NYUSIM"
    image: /assets/images/publications/nyusim.svg
    alt: "Illustration of an antenna sending out radio signals"
  - title: "WirelessNerd"
    summary: "A project of NYU WIRELESS that answers wireless technology questions based on scientific articles and 3GPP technical documents."
    url: https://wirelessnerd.org/
    link: "Ask WirelessNerd"
    image: /assets/images/publications/wirelessnerd.svg
    alt: "Illustration of a question and an answer with references"
---

<div class="project-grid">
  {% for t in page.tiles %}
  <a class="project-card" href="{{ t.url }}">
    <img class="project-thumb resource-shot" src="{{ t.image | relative_url }}" alt="{{ t.alt }}">
    <div class="project-body">
      <h3>{{ t.title }}</h3>
      <p>{{ t.summary }}</p>
      <span class="more">{{ t.link }} &#8599;</span>
    </div>
  </a>
  {% endfor %}
</div>
