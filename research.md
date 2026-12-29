---
layout: page
title: "Research"
permalink: /Research/
---

<style>
  /* Page wrapper */
  .research-page{max-width:980px;margin:0 auto;padding:0.5rem 0;}

  /* Top tagline */
  .research-tagline{margin:0 0 0.45rem 0;font-size:0.85rem;line-height:1.5}

  /* Quick nav */
  .research-nav{display:flex;flex-wrap:wrap;gap:.5rem;margin:.25rem 0 1.25rem 0}
  .research-nav a{
    display:inline-block;
    padding:.35rem .6rem;
    border:1px solid rgba(0,0,0,.15);
    border-radius:999px;
    text-decoration:none;
    font-size:.75rem;
    color: rgba(255,95,5,.92);
    background: rgba(128,128,128,.08);
    border-color: rgba(128,128,128,.4);
  }
  .research-nav a:hover{
    color: inherit;
    border-color: rgba(128,128,128,.75);
    border:1.5px;
  }
  .research-nav a:visited{ color: rgba(255,95,5,.92); }

  /* Section titles */
  .research-section{margin:1.25rem 0}
  .research-section h1{ color: rgba(255,95,5,.92); }
  .research-section h2,
  .research-section h3{ color:#7aa6ff; margin:.3rem 0 .6rem 0; }
  .research-section h4{ color:inherit; margin:.85rem 0 .45rem 0; font-weight:600; }

  /* Divider */
  .research-divider{margin:1.25rem 0;border:none;border-top:1px solid rgba(0,0,0,.15)}

  /* Lists -> cards */
  ol.bibliography{list-style:none;padding:0;margin:0;display:grid;gap:.45rem;}
  ol.bibliography > li{margin:0;}

  .paper-card{
    border:0.8px solid rgba(0,0,0,.15);
    border-radius:11px;
    padding:.85rem .9rem;
    background:rgba(0,0,0,.01);
    font-size:.8rem;
  }
  .paper-title{margin:0;font-size:.9rem;font-weight:500;line-height:1.35}

  /* ACTION ROW (Abstract + Manuscript on same line) */
  .paper-meta{margin:.25rem 0 0 0;opacity:.9;line-height:1.35}
  .paper-actions{margin:.55rem 0 0 0;display:flex;flex-wrap:wrap;gap:.45rem;align-items:center;}

  .pill{
    display:inline-flex;
    align-items:center;
    padding:.28rem .6rem;
    border:1px solid rgba(128,128,128,.4);
    border-radius:999px;
    text-decoration:none;
    font-size:.9rem;

    /* make Abstract and Manuscript same color */
    color: inherit;
    background: rgba(128,128,128,.08);
  }
  .pill:hover{border-color:rgba(128,128,128,.75)}
  .pill:visited{color: inherit;}

  details.paper-details{display:inline-block;margin:0;}
  details.paper-details > summary::-webkit-details-marker{display:none}

  .paper-abstract{
    flex:0 0 100%;
    box-sizing:border-box;
    font-size: 0.85rem;
    line-height: 1.3;
    padding:.65rem .5rem;
    border-left:3px solid rgba(128,128,128,.4);
    background:rgba(128,128,128,.08);
    border-radius:10px;
    font-style: normal;
    display:none;
  }
  .paper-details[open] ~ .paper-abstract{display:block}

  /* icons */
  .icon-link + .icon-link{display:inline-flex;align-items:center;gap:.4rem;margin-left:1.1rem;}
  .icon{width:1em;height:1em;vertical-align:-.12em}

  /* Small screens */
  @media (max-width:600px){
    .paper-card{padding:.8rem}
    /* keep the three section buttons on one line */
    .research-nav{flex-wrap:nowrap;gap:.3rem;margin-top:.75rem}
    .research-nav a{margin:0;padding:.35rem .4rem;white-space:nowrap;font-size:min(.75rem,2.6vw)}
  }
</style>

<div class="research-page">

<p class="research-tagline"><strong>Reproducing Kernel Hilbert Spaces, Non-parametric Statistics, Dynamic Risk Prediction, Statistical Learning, Reinforcement Learning<br>Machine Learning and Statistics in Quantitative Cell Biology and Biomedical Applications</strong></p>

<a class="icon-link" href="https://github.com/mehrdadmhmdi" target="_blank" rel="noopener">
  <svg class="icon" aria-hidden="true">
    <use href="{{ '/assets/fontawesome/icons.svg#github' | relative_url }}"></use>
  </svg>
  GitHub
</a>

<a class="icon-link"
   href="https://scholar.google.com/citations?user=ALnHM1oAAAAJ&hl=en"
   target="_blank" rel="noopener">
    <svg class="icon" aria-hidden="true">
      <use href="{{  '/assets/fontawesome/icons.svg#google-scholar'   | relative_url }}"></use>
    </svg>
  Google Scholar
</a>

<nav class="research-nav">
  <a href="#work-in-progress">Under Review</a>
  <a href="#theory-and-methods">Theory and Methods</a>
  <a href="#interdisciplinary-research">Interdisciplinary Research</a>
</nav>


<section id="work-in-progress" class="research-section">
  <h1>Under Review</h1>
  {% bibliography -f publications -q @*[status=under-review] -T pub_card %}
</section>

<hr class="research-divider" />

<section id="publications" class="research-section">
  <h1>Publications</h1>

  <h3 id="theory-and-methods">Theory and Methods</h3>
  {% bibliography -f publications -q @*[topic=theory-and-methods && status!=under-review] -T pub_card %}

  <h3 id="interdisciplinary-research">Interdisciplinary Research</h3>

  <h4 id="medical-sciences">Biomedical Sciences</h4>
  {% bibliography -f publications -q @*[topic=medical-sciences && status!=under-review] -T pub_card %}

  <h4 id="computational-biophysics">Computational Biophysics and Biochemistry</h4>
  {% bibliography -f publications -q @*[topic=computational-biophysics && status!=under-review] -T pub_card %}
  
</section>
</div>
