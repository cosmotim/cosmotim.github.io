---
title: Homepage
home: true
---
<section class="hero">
  <div>
    <div class="hero-profile">
      <img class="hero-portrait" src="{{ '/assets/images/yitian-wang.webp' | relative_url }}" width="96" height="96" alt="" fetchpriority="high">
      <div><strong>Yitian Wang</strong><p class="eyebrow">Postdoctoral Fellow · UT Austin</p></div>
    </div>
    <h1>Understanding heat.<br><span>Advancing materials.</span></h1>
    <p class="lede">I study thermal transport and lattice dynamics in functional oxides and solid-state ionic conductors, connecting crystal growth, neutron scattering, and modeling.</p>
    <div class="button-row"><a class="button button-primary" href="{{ '/research/' | relative_url }}">Explore my research <span aria-hidden="true">→</span></a><a class="button" href="{{ '/CV_Latex/Resume_Semiconductor_General.pdf' | relative_url }}" download>Semiconductor résumé (PDF) <span aria-hidden="true">↓</span></a><a class="text-link" href="https://scholar.google.com/citations?user=IDgt4cwAAAAJ&amp;hl=en">Google Scholar <span aria-hidden="true">↗</span></a></div>
  </div>
</section>
<aside class="impact" aria-label="Research at a glance">
  <div><strong>6 first-author papers</strong><span>Peer-reviewed journal publications.</span></div>
  <div><strong>2 successful beam time proposals</strong><span>Neutron experiments at ORNL’s HFIR and SNS.</span></div>
  <div><strong>~7 research groups</strong><span>Collaborations across universities and national laboratories.</span></div>
</aside>
<section class="home-section" aria-labelledby="research-heading">
  <div class="section-heading"><div><p class="eyebrow">Research highlights</p><h2 id="research-heading">From atomic motion to heat flow</h2></div><a class="text-link" href="{{ '/research/' | relative_url }}">Research details →</a></div>
  <article class="crystal-study" aria-labelledby="crystal-heading">
    <p class="eyebrow">Case study · Crystal growth</p>
    <h3 id="crystal-heading">Growing crystals large enough for neutron measurements</h3>
    <p>Why does a crystalline solid electrolyte conduct heat more like glass? A powder measurement averages over crystal orientations. To track how atomic vibrations travel in different directions, we needed a crystal we could align with the neutron beam.</p>
    <figure class="research-figure">
      <img src="{{ '/assets/images/publications/prx-figure-1.webp' | relative_url }}" loading="lazy" width="768" height="405" style="max-width:100%;height:auto" alt="LLZTO crystal structure, photographs of the grown crystals, and thermal conductivity plotted against temperature.">
      <figcaption>From crystal growth to thermal measurements in LLZTO, a garnet solid electrolyte. Figure 1, Wang et al., <i>PRX Energy</i> (2025), <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</figcaption>
    </figure>
    <p>I built a floating-zone growth process that produced centimeter-scale LLZTO single crystals. At Oak Ridge, I led neutron-scattering experiments to map how the vibration frequencies changed with direction and wavelength. Together with calculations, those measurements helped us explain why heat travels so poorly through this ordered material.</p>
    <a class="text-link" href="https://doi.org/10.1103/6wj2-kzhh">Read the study in <i>PRX Energy</i> →</a>
  </article>
  <div class="research-grid">
    <article class="research-card"><span class="card-number">01 / Transport</span><h3>Heat in solid electrolytes</h3><p>Investigating how phonons and diffusons carry heat in lithium- and sodium-ion conductors.</p></article>
    <article class="research-card"><span class="card-number">02 / Crystal growth</span><h3>Crystals that enable discovery</h3><p>Built a floating-zone growth workflow for centimeter-scale LLZTO single crystals.</p></article>
    <article class="research-card"><span class="card-number">03 / Neutron scattering</span><h3>Resolving lattice dynamics</h3><p>Led experiments at Oak Ridge to map phonon dispersion in a garnet solid electrolyte.</p></article>
    <article class="research-card"><span class="card-number">04 / Modeling</span><h3>Explaining unusual heat flow</h3><p>Developed a phonon–diffuson model to explain thermal conductivity beyond the traditional Debye model.</p></article>
  </div>
</section>
<section class="home-section" aria-labelledby="publications-heading">
  <div class="section-heading"><div><p class="eyebrow">Selected publications</p><h2 id="publications-heading">Recent work & key findings</h2></div><a class="text-link" href="{{ '/publications/' | relative_url }}">All publications →</a></div>
  {% for paper in site.data.publications %}{% if paper.selected %}{% include publication.html paper=paper %}{% endif %}{% endfor %}
</section>
<section class="home-section" aria-labelledby="media-heading">
  <div class="section-heading"><div><p class="eyebrow">Media & recognition</p><h2 id="media-heading">Research in the news</h2></div></div>
  {% include media.html %}
</section>
<section class="home-section documents-strip" aria-labelledby="documents-heading"><p class="eyebrow">Documents</p><h2 id="documents-heading">Background, in brief or in full</h2>{% include documents.html %}</section>
<section class="contact-panel" aria-labelledby="contact-heading"><div><p class="eyebrow">Contact</p><h2 id="contact-heading">Let’s connect.</h2><p>Interested in thermal transport, solid electrolytes, or a research collaboration?</p></div><div class="button-row"><a class="button button-primary" href="https://www.linkedin.com/in/tim-wang-yitian/">LinkedIn <span aria-hidden="true">↗</span></a><a class="button" href="https://scholar.google.com/citations?user=IDgt4cwAAAAJ&amp;hl=en">Google Scholar <span aria-hidden="true">↗</span></a><a class="button" href="https://github.com/cosmotim">GitHub <span aria-hidden="true">↗</span></a></div></section>
